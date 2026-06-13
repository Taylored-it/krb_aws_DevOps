# 05 - AWS CodeArtifact

## 1. Overview

AWS CodeArtifact is a **fully managed artifact repository service** that allows teams to securely store, publish, and share software packages used in the development process. It supports popular package managers and integrates with public repositories like npm, PyPI, Maven Central, and NuGet.

**Where it fits in the DevOps lifecycle:**
```
[Public Repos: npm, PyPI, Maven Central]
        |
        | (upstream proxy)
        v
  [CodeArtifact Repository]  <-- Caches public packages + stores private packages
        |
        | (build pulls from CodeArtifact)
        v
  [CodeBuild / Developer Workstations]
        |
        v
  [Applications]
```

**Key facts:**
- Supports: npm, PyPI, Maven, Gradle, NuGet, generic packages, Swift
- Acts as a proxy to public repositories (caching upstream packages)
- Private packages can be published internally
- Eliminates dependency on internet availability during builds
- Pay per storage GB and per API request

---

## 2. Deep Dive

### Core Concepts

**Domain:**
- Top-level organizational unit (like an org-level namespace)
- All repositories in a domain share the same KMS encryption key
- Asset deduplication across repositories in a domain
- One KMS key per domain

**Repository:**
- Container for packages (like a specific team's or project's packages)
- Can have upstream connections to other repositories or public registries
- Multiple repositories per domain
- Access controlled via resource-based policies

**Package:**
- Versioned bundle of code (npm package, Python wheel, Maven JAR, etc.)
- Each package has a name, namespace, and one or more versions

**Package Version:**
- Immutable once published (by default)
- Contains package assets (the actual files)
- Has metadata (dependencies, description, etc.)

### Repository Architecture

```
Domain: my-company
├── Repository: shared-libs (internal packages)
│   └── Upstream: pypi-proxy
├── Repository: pypi-proxy
│   └── Upstream: PyPI public (https://pypi.org)
├── Repository: npm-internal
│   └── Upstream: npm-proxy
└── Repository: npm-proxy
    └── Upstream: npm public (https://registry.npmjs.org)
```

**Upstream repositories:**
- When a package is not found locally, CodeArtifact fetches from the upstream
- Fetched packages are **cached** in the local repository
- Reduces dependency on public internet during builds
- Supports up to 10 upstream repositories per repository
- Supports chains: repo → upstream1 → upstream2 → public

### Authentication

CodeArtifact uses **temporary tokens** for package manager authentication:
- Token duration: 12 hours (default), configurable up to 12 hours
- Generated via: `aws codeartifact get-authorization-token`
- The token is used in package manager config (npm, pip, Maven settings.xml)

```bash
# Get token for npm
CODEARTIFACT_TOKEN=$(aws codeartifact get-authorization-token \
  --domain my-company \
  --domain-owner 123456789012 \
  --query authorizationToken \
  --output text)

# Configure npm
npm config set registry https://my-company-123456789012.d.codeartifact.us-east-1.amazonaws.com/npm/npm-internal/
npm config set //my-company-123456789012.d.codeartifact.us-east-1.amazonaws.com/npm/npm-internal/:_authToken $CODEARTIFACT_TOKEN
```

### Package Manager Integration

**npm/yarn:**
```bash
aws codeartifact login --tool npm --repository npm-internal --domain my-company --domain-owner 123456789012
# This command configures ~/.npmrc automatically
```

**pip:**
```bash
aws codeartifact login --tool pip --repository pypi-internal --domain my-company --domain-owner 123456789012
# Configures pip.conf with the CodeArtifact endpoint and token
```

**Maven/Gradle:**
```bash
aws codeartifact login --tool maven --repository maven-internal --domain my-company --domain-owner 123456789012
# Outputs settings.xml configuration to add to pom.xml/settings.xml
```

### Cross-Account Access

```
Development Account (has CodeArtifact domain/repo)
  └── Repository Policy: grants access to Production Account role

Production Account
  └── CodeBuild service role assumes role with permission to
      call codeartifact:GetAuthorizationToken, ReadFromRepository
```

**Resource policy on repository:**
```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "AWS": "arn:aws:iam::PROD_ACCOUNT_ID:role/CodeBuildRole"
      },
      "Action": [
        "codeartifact:GetAuthorizationToken",
        "codeartifact:ReadFromRepository",
        "codeartifact:DescribePackageVersion",
        "codeartifact:GetPackageVersionReadme",
        "codeartifact:ListPackageVersionAssets",
        "codeartifact:ListPackageVersionDependencies",
        "codeartifact:ListPackageVersions",
        "codeartifact:ListPackages"
      ],
      "Resource": "*"
    }
  ]
}
```

### Event Notifications

CodeArtifact emits EventBridge events for:
- Package version state change (published, unlisted, disposed)
- Domain created/deleted
- Repository created/deleted

```json
{
  "source": ["aws.codeartifact"],
  "detail-type": ["CodeArtifact Package Version State Change"],
  "detail": {
    "domainName": ["my-company"],
    "repositoryName": ["shared-libs"],
    "packageNamespace": ["com.mycompany"],
    "packageName": ["my-shared-lib"],
    "packageVersion": ["1.2.3"],
    "packageVersionState": ["Published"]
  }
}
```

This enables: auto-trigger builds when new package versions are published.

### Package Retention and Lifecycle

- **Package version states:** Published → Unlisted → Disposed
  - **Published:** Active, available for download
  - **Unlisted:** Not returned in search/list but still downloadable
  - **Disposed:** Cannot be downloaded; assets deleted (but metadata retained)
- Packages cannot be re-published with the same version (immutable by default)
- Exception: `--allow-republish` flag exists but use carefully

---

## 3. Configuration & Code Examples

### CloudFormation: CodeArtifact Domain and Repository

```yaml
AWSTemplateFormatVersion: '2010-09-09'
Resources:
  CodeArtifactDomain:
    Type: AWS::CodeArtifact::Domain
    Properties:
      DomainName: my-company
      EncryptionKey: !Ref DomainKMSKey
      Tags:
        - Key: Environment
          Value: Production

  PublicNpmProxy:
    Type: AWS::CodeArtifact::Repository
    Properties:
      DomainName: !GetAtt CodeArtifactDomain.Name
      RepositoryName: npm-proxy
      ExternalConnections:
        - public:npmjs
      Description: "Proxy for public npm registry"

  InternalNpmRepo:
    Type: AWS::CodeArtifact::Repository
    DependsOn: PublicNpmProxy
    Properties:
      DomainName: !GetAtt CodeArtifactDomain.Name
      RepositoryName: npm-internal
      Upstreams:
        - npm-proxy
      Description: "Internal npm packages + proxy to public npm"
      PermissionsPolicyDocument:
        Version: '2012-10-17'
        Statement:
          - Effect: Allow
            Principal:
              AWS: !Sub 'arn:aws:iam::${AWS::AccountId}:root'
            Action:
              - codeartifact:ReadFromRepository
              - codeartifact:DescribePackageVersion
              - codeartifact:GetPackageVersionReadme
              - codeartifact:ListPackageVersions
              - codeartifact:ListPackages
              - codeartifact:GetAuthorizationToken
            Resource: '*'
```

### buildspec.yml Integration

```yaml
version: 0.2

phases:
  pre_build:
    commands:
      - echo Logging into CodeArtifact...
      - aws codeartifact login
          --tool npm
          --repository npm-internal
          --domain my-company
          --domain-owner $AWS_ACCOUNT_ID
          --region $AWS_DEFAULT_REGION
      - aws codeartifact login
          --tool pip
          --repository pypi-internal
          --domain my-company
          --domain-owner $AWS_ACCOUNT_ID

  build:
    commands:
      - npm install     # Pulls from CodeArtifact (npm-internal)
      - pip install -r requirements.txt  # Pulls from CodeArtifact (pypi-internal)
      - npm run build
      - npm run test

  post_build:
    commands:
      # Publish new package version to CodeArtifact
      - npm publish
```

**IAM permissions required for CodeBuild:**
```json
{
  "Effect": "Allow",
  "Action": [
    "codeartifact:GetAuthorizationToken",
    "codeartifact:GetRepositoryEndpoint",
    "codeartifact:ReadFromRepository",
    "codeartifact:PublishPackageVersion",
    "codeartifact:PutPackageMetadata"
  ],
  "Resource": "*"
}
```

Also needs `sts:GetServiceBearerToken` permission:
```json
{
  "Effect": "Allow",
  "Action": "sts:GetServiceBearerToken",
  "Resource": "*",
  "Condition": {
    "StringEquals": {
      "sts:AWSServiceName": "codeartifact.amazonaws.com"
    }
  }
}
```

### Trigger Pipeline on New Package Version

```yaml
# EventBridge rule: trigger pipeline when new shared-lib is published
PackagePublishedRule:
  Type: AWS::Events::Rule
  Properties:
    EventPattern:
      source:
        - aws.codeartifact
      detail-type:
        - CodeArtifact Package Version State Change
      detail:
        packageName:
          - my-shared-lib
        packageVersionState:
          - Published
    Targets:
      - Arn: !Sub 'arn:aws:codepipeline:${AWS::Region}:${AWS::AccountId}:DependentAppPipeline'
        Id: TriggerDependentPipeline
        RoleArn: !GetAtt EventBridgeRole.Arn
```

---

## 4. DevOps Use Cases

### Use Case 1: Eliminate Public Internet Dependency in Builds
```
Problem: CodeBuild fails when npm registry is down / slow
Solution:
  1. Create CodeArtifact npm-proxy with upstream: public:npmjs
  2. Configure CodeBuild to use CodeArtifact endpoint
  3. CodeArtifact caches all downloaded packages
  4. Future builds use cached versions even if npm is down
```

### Use Case 2: Internal Package Distribution
```
Team A publishes shared library to CodeArtifact
  |
  | EventBridge: PackageVersion Published
  |
  v
EventBridge triggers Pipeline for Team B's application
  |
  | Pipeline: npm install (gets new shared library)
  | CodeBuild: builds and tests with new dependency
  | Deploy: if tests pass, auto-deploy Team B's app
```

### Use Case 3: Security-Controlled Package Versions
```
Security team:
  1. Review all package versions published to CodeArtifact
  2. "Unlist" any package versions with known CVEs
  3. Developers can't accidentally install unlistted vulnerable versions
  4. CodeArtifact acts as "package firewall"
```

### Use Case 4: Multi-Account Package Sharing
```
Shared Services Account: Publishes company-wide internal libraries to CodeArtifact
Dev/Staging/Prod Accounts: Read-only access to shared libraries via cross-account repository policies
```

---

## 5. Integration Points

| Service | Integration |
|---------|-------------|
| **CodeBuild** | Primary consumer; login during pre_build phase |
| **CodePipeline** | Triggered by package publish events |
| **EventBridge** | Package version state change events |
| **IAM** | Repository policies + principal-based access |
| **KMS** | Domain-level encryption key |
| **CloudTrail** | Audit all package operations |
| **Lambda** | Custom package validation/scanning on publish |
| **CloudWatch** | Metrics for package downloads, uploads |

---

## 6. Exam Traps & Tips

### Trap 1: Domain vs Repository Scope
- KMS key is at the **domain** level (not repository level)
- Repositories are inside domains
- A package can only be in one domain/repository combination at a time

### Trap 2: External Connection = One Per Repo Per Package Type
- Each repository can have external connections to **one** upstream of each type
- E.g., can't have two npm public upstreams in one repository
- Solution: Create a dedicated proxy repository per public registry

### Trap 3: Token Expiry in Long Builds
- CodeArtifact auth tokens last **12 hours maximum**
- If a build takes longer than 12 hours (rare but possible for large artifact processing), the token expires
- Solution: Refresh token during build or use shorter builds

### Trap 4: sts:GetServiceBearerToken Permission
- The `aws codeartifact get-authorization-token` command requires `sts:GetServiceBearerToken` action
- This is often forgotten when setting up CodeBuild IAM roles
- Without it: `AuthorizationTokenFailed` error

### Trap 5: Package Version Immutability
- Published package versions are immutable by default
- You cannot overwrite version 1.2.3 once published
- Use version numbers correctly in CI/CD pipelines
- Use `--allow-republish` flag only in development workflows

### Trap 6: Upstream Search Order
- When a package isn't found locally, CodeArtifact searches upstreams in order
- If the same package exists in multiple upstreams, the **first match** is returned
- Configure upstream ordering carefully

### Tip: VPC Endpoint for Private Builds
- If CodeBuild runs in a VPC without internet access, use VPC endpoints for CodeArtifact
- Two VPC endpoint types: `codeartifact.api` and `codeartifact.repositories`
- This allows fully private artifact management

---

## 7. Practice Questions

**Q1.** A development team uses CodeBuild to build Node.js applications. They want to ensure builds still succeed even when the public npm registry is unavailable. What is the MOST appropriate solution using CodeArtifact?

A) Cache node_modules in an S3 bucket and download during each build  
B) Create a CodeArtifact repository with an external connection to npm, and configure builds to use CodeArtifact as the npm registry  
C) Run `npm install` with the `--offline` flag to use cached local packages  
D) Mirror the entire npm registry to an EC2 instance

**Answer: B**  
*Explanation:* CodeArtifact with an external connection to `public:npmjs` caches packages on first download. Subsequent builds use the cached packages from CodeArtifact, even if the public npm registry is unavailable. This is the purpose of CodeArtifact's upstream proxy feature.

---

**Q2.** A shared library team in Account A publishes packages to CodeArtifact. Application teams in Account B need to consume these packages during builds. What must be configured to enable cross-account access?

A) Replicate the CodeArtifact repository to Account B  
B) Add a resource-based repository policy granting Account B's role the necessary CodeArtifact read permissions  
C) Create IAM users in Account A for each developer in Account B  
D) Make the CodeArtifact repository public

**Answer: B**  
*Explanation:* CodeArtifact supports cross-account access through resource-based policies on the repository. The policy grants Account B's CodeBuild role permissions like `codeartifact:ReadFromRepository` and `codeartifact:GetAuthorizationToken`. Account B's role must also have `sts:GetServiceBearerToken` permission.

---

**Q3.** A CodeBuild project fails with the error "User: arn:aws:iam::123456789012:role/CodeBuildRole is not authorized to perform: sts:GetServiceBearerToken." What is the cause?

A) The CodeBuild project doesn't have VPC access configured  
B) The CodeBuild service role is missing the `sts:GetServiceBearerToken` permission needed to get CodeArtifact tokens  
C) The CodeArtifact domain KMS key doesn't allow CodeBuild access  
D) The CodeArtifact repository doesn't have an external connection configured

**Answer: B**  
*Explanation:* `aws codeartifact get-authorization-token` internally calls `sts:GetServiceBearerToken`. The CodeBuild service role must have this IAM permission (with condition `sts:AWSServiceName: codeartifact.amazonaws.com`). Without it, all CodeArtifact token requests fail.

---

**Q4.** A security team wants to be notified whenever a new version of an internal package named `payment-lib` is published to CodeArtifact. Which solution achieves this?

A) Enable CloudTrail and filter for CodeArtifact `PublishPackageVersion` API calls, then send to SNS  
B) Create an EventBridge rule matching `CodeArtifact Package Version State Change` events for the specific package  
C) Configure a CodeArtifact repository trigger to invoke a Lambda function on publish  
D) Poll the CodeArtifact API every minute using a scheduled Lambda

**Answer: B**  
*Explanation:* CodeArtifact emits EventBridge events when package version states change (including when published). An EventBridge rule can filter on the specific `packageName: payment-lib` and `packageVersionState: Published`, then route to SNS, Lambda, or trigger a pipeline.

---

**Q5.** Which of the following accurately describes the relationship between CodeArtifact domains and repositories?

A) A domain contains one repository; repositories can have multiple packages  
B) A domain contains multiple repositories; all repositories in a domain share the same KMS encryption key  
C) A repository belongs to multiple domains; domains control access policies  
D) A domain and repository are the same concept with different naming conventions

**Answer: B**  
*Explanation:* A CodeArtifact domain is the top-level container that holds multiple repositories. All repositories within a domain share the same KMS encryption key for asset storage. The domain also enables asset deduplication across repositories (identical assets are stored once). Access control can be at both the domain level and individual repository level.

---

## 8. Summary / Key Operational Rules

### Must-Remember Facts
- CodeArtifact hierarchy: Domain → Repository → Package → Package Version
- **Domain** = shared KMS key, asset deduplication across repositories
- External connections proxy to public registries (npm, PyPI, Maven Central, NuGet)
- Auth tokens last **maximum 12 hours**
- Must have `sts:GetServiceBearerToken` permission to call `get-authorization-token`
- Package versions are **immutable** (cannot overwrite once published)
- Cross-account: use repository resource-based policies

### Decision Rules

| Scenario | Decision |
|----------|----------|
| Builds fail when npm/PyPI is unavailable | CodeArtifact with external connection + upstream proxy |
| Share internal packages across teams | Publish to CodeArtifact; grant read via repo policy |
| Cross-account package consumption | Repository resource policy + `sts:GetServiceBearerToken` |
| Notify on new package publish | EventBridge rule on Package Version State Change |
| Trigger downstream build on new library version | EventBridge → CodePipeline trigger |
| Prevent builds from using vulnerable packages | Unlist vulnerable versions in CodeArtifact |

### Supported Package Formats
| Format | External Connection |
|--------|-------------------|
| npm | `public:npmjs` |
| PyPI | `public:pypi` |
| Maven | `public:maven-central`, `public:maven-googleandroid`, `public:maven-commonsware`, `public:maven-gradleplugins` |
| NuGet | `public:nuget-org` |
| Generic | No external connection (internal only) |
| Swift | `public:swift-packages` |
