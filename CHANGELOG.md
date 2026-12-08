# Changelog
All notable changes to this project will be documented in this file.
Dates are ISO8601 / YYYY-MM-DD
Version equals the version of the equivalent 3decision helm chart release
Add a `-0` with incrementing numbers in case of a terraform / cloudformation change without equivalent helm changes 
## [3.9.1] - 2026-12-07
### Cloudformation
#### Added
- `EnableMcp` parameter (default `false`), written to `enable_mcp` in vars.tfvars @aphilippejolivel

#### Changed
- NA

#### Removed
- NA

### Terraform
#### Added
- `enable_mcp` variable (default `false`): sets the chart's `Images.mcp.enabled` (3decision MCP server, chart >= 3.9.0). The chart only routes MCP through an HTTPRoute, which is disabled on AWS, so a second Ingress `<release>-mcp` (`kubectl_manifest.mcp_ingress`) joins the same ALB group and sends `/mcp` of the api host to the `mcp` service. It is ordered before the chart's Ingress (`group.order` 5 against 10, set through `ingress.annotations`), otherwise the api `/` Prefix rule would take `/mcp`. Nothing is rendered when it is off @aphilippejolivel

#### Changed
- Updated default 3decision chart version to 3.9.1 (3decision 2.5.3). The test banner of the chart stays off: no value is set for it @aphilippejolivel

#### Removed
- NA

## [3.8.1-0] - 2026-12-03
### Cloudformation
#### Added
- `EnableNanome` parameter (default `false`), written to `enable_nanome` in vars.tfvars @aphilippejolivel

#### Changed
- NA

#### Removed
- NA

### Terraform
#### Added
- `enable_nanome` variable (default `false`): sets the chart's `enableNanome` (NANOME_ENABLE in nest, VITE_NANOME_ENABLE in react). The key is only rendered when true, so stacks that keep it off see no values change; turning it on changes the values and so deletes and recreates the 3decision deployments like any values change @aphilippejolivel

#### Changed
- NA

#### Removed
- NA

## [3.8.1] - 2026-10-29
### Cloudformation
#### Added
- NA

#### Changed
- NA

#### Removed
- NA

### Terraform
#### Added
- `internal-api-secrets` secret in the 3decision namespace, carrying one generated `random_uuid` under `INTERNAL_API_TOKEN`, `INTERNAL_API_KEY`, `JOB_RESULT_REGISTRATION_SERVICE_APIKEY` and `VITE_DNG_INTERNAL_API_KEY`: chart >= 3.8.0 no longer ships these keys in `backend-commons-secrets` and nest and every async worker now mount this secret, so the pods could not start without it @aphilippejolivel

#### Changed
- Updated default 3decision chart version to 3.8.1 (3decision 2.5.1) @aphilippejolivel
- `GOOGLE_CLIENT_ID` is rendered empty instead of `none` when Google is not configured: nest 2.5.1 builds the login buttons from its active auth modules and activates Google on any truthy client id, so `none` showed a broken "Sign in with Google" button @aphilippejolivel

#### Removed
- NA

## [3.7.1-0] - 2026-10-15
### Cloudformation
#### Added
- NA

#### Changed
- NA

#### Removed
- NA

### Terraform
#### Added
- NA

#### Changed
- RDS `allocated_storage` is now raised to the restored snapshot's size when `db_allocated_storage` is smaller. The AWS provider resizes the instance with a `ModifyDBInstance` right after the snapshot restore, and RDS refuses to shrink storage, so a snapshot larger than `db_allocated_storage` (default 650 GB) failed the apply with `InvalidParameterCombination: Invalid storage size for engine name oracle-se2-cdb and storage type gp2` @JonathanManass

#### Removed
- NA

## [3.7.1] - 2026-08-31
### Cloudformation
#### Added
- NA 

#### Changed
- `run_python_takeovers` set to true @aphilippejolivel
- Updated default 3decision chart version to 3.7.1 @aphilippejolivel

#### Removed
- NA

### Terraform
#### Added
- NA

#### Changed
- NA

#### Removed
- NA
## [3.6.1] - 2026-08-28

### Cloudformation
#### Added
- NA

#### Changed
- NA

#### Removed
- NA

### Terraform
#### Added
- `run_python_takeovers` variable (default `false`) to gate the chart's python takeover Job out of the release; helm blocks on the hook Job, so every apply would otherwise wait out the full takeover. Set to `true` when deploying a chart whose takeovers have not been run against the target database yet @aphilippejolivel
- Explicit `cloud_provider: aws` in the chart values so the ALB Ingress is rendered instead of the Gateway API / HTTPRoute path @aphilippejolivel
- Explicit `keda.enabled: false` and fixed `replicaCount` (3) for the `moe-batch`, `backend-batch`, `moe-process` and `backend-process` workers, sized for the t3.2xlarge node group @aphilippejolivel
- `httproute.ui/api/react` host values mirroring the ingress hosts: the chart builds the URLs it hands to the browser (config.json api.url/frontendv2, `WEB_REDIRECT_URL`, react `VITE_*`) from these keys even when the routes are disabled @aphilippejolivel
- `AZURE_AUTHORITY_URL` in the nest authentication secret, built from the configured Azure tenant @aphilippejolivel
- `rbac.cluster.logCollection.namespaces` pinned to the 3decision namespace, replacing the chart default that still referenced the removed `redis-cluster` namespace @aphilippejolivel
- `registration_subdomain` in `example.tfvars`, with a note that `certificate_arn` must cover all three subdomains @aphilippejolivel

#### Changed
- Moved the nest values from the top-level `nest:` key to `Images.nest`, following the chart >= 3.6.0 consolidation of every service into the generic `Images`-driven deployment; values left at the top level are silently ignored, which emptied `AZURE_REDIRECT_URI` and crashed the backend on boot @aphilippejolivel
- Documented on `api_subdomain` and `registration_subdomain` that both must be covered by `certificate_arn` @aphilippejolivel

#### Removed
- Standalone redis sentinel helm release, its `redis-cluster` namespace, its values block and the `redis_sentinel_chart` variable; redis is now deployed by the 3decision chart in the release namespace @aphilippejolivel
- `terraform_data.delete_sentinel_statefulsets` statefulset/PVC cleanup resource used on redis upgrades @aphilippejolivel
- `nest.ReprocessingEnv` reprocessing timestamps, the `time_static.tdecision_version_timestamp` resource and the per-version reprocessing trigger lists; the backend no longer reads the `*_REPROCESSING_TIMESTAMP` variables @aphilippejolivel

## [3.5.13] - 2026-05-12

### Cloudformation
#### Added
- NA

#### Changed
- NA

#### Removed
- NA

### Terraform
#### Added
- `moved` block migrating `aws_db_option_group.oracle_s3[0]` to `aws_db_option_group.oracle_s3` so existing states are not forced to recreate the option group @JonathanManass

#### Changed
- Updated default 3decision chart version to 3.5.13 @aphilippejolivel
- Removed the `count` on the Oracle S3 integration option group and referenced it without the index, fixing the option group reference when `enable_s3_integration` is set @JonathanManass

#### Removed
- NA

## [3.5.12] - 2025-03-31

### Cloudformation
#### Added
- NA

#### Changed
- NA

#### Removed
- Cloudformation linting job from CI configuration @JonathanManass

### Terraform
#### Added
- Oracle Data Pump data migration module with S3 integration for importing database backups @aphilippejolivel
- Data migration validation gate to ensure migration completes before Helm chart deployment @aphilippejolivel
- IAM role and policy for RDS S3 integration (Oracle Data Pump) @aphilippejolivel
- RDS allocated storage variable for configurable database storage @aphilippejolivel
- RDS storage increase script with CloudWatch metrics and usability checks @aphilippejolivel
- Gateway API support (HTTPRoute) for AWS Load Balancer Controller with ALBGatewayAPI feature gate @aphilippejolivel
- CRD updates for AWS Load Balancer Controller and Gateway API @aphilippejolivel
- Load balancer access logging and deletion protection on ingress @aphilippejolivel
- Destroy-time kubeconfig setup via `null_resource` to replace hardcoded EKS cluster names in destroy provisioners @aphilippejolivel

#### Changed
- Updated default 3decision chart version to 3.5.12 @aphilippejolivel
- Updated AWS Load Balancer Controller Helm chart to v3.0.0 with expanded IAM permissions @aphilippejolivel
- Increased Helm release timeout from 7200 to 72000 seconds @JonathanManass
- Enhanced destroy provisioners for `tdecision_chart` with Gateway API resource cleanup and finalizer removal @aphilippejolivel
- Refactored destroy provisioners to use dynamic cluster name instead of hardcoded `EKS-tdecision` @JonathanManass
- Updated postgres chart init script @JonathanManass
- Variabilized ALB alarm evaluation periods and metric period; default changed from 2 minutes to 10 minutes before triggering @JonathanManass

#### Removed
- NA

## [3.5.1] - 2025-11-06

### Cloudformation
#### Added
- MonitoringEmail parameter for ALB health notifications in both main and existing VPC templates @JonathanManass

#### Changed
- Updated default tdecision chart version to 3.5.1 @JonathanManass
- Updated Kubernetes default Version to 1.34 @JonathanManass
#### Removed
- NA

### Terraform
#### Added
- Added ALB health monitoring @JonathanManass
- Lambda-based recurring notification system for persistent alarm states @JonathanManass
- SNS topic and subscription management for monitoring alerts @JonathanManass
- Database maintenance window configuration variable @JonathanManass
- IAM policies for Lambda and EventBridge with appropriate permissions @JonathanManass

#### Changed
- Updated EKS cluster version to 1.34 with Amazon Linux 2023 AMI compatibility @JonathanManass
- Migrated from AL2 bootstrap.sh to AL2023 nodeadm configuration system @JonathanManass
- Implemented cloudinit_config for EKS node configuration with maxPods=110 @JonathanManass
- Updated SSM parameter references for EKS AMI release versions @JonathanManass
- Refactored user data handling for better custom AMI support @JonathanManass
- Set default for username_is_email variable to true @JonathanManass
- Updated EBS snapshot ID @JonathanManass

#### Removed
- Legacy AL2 user data configuration methods @JonathanManass

## [3.4.5] - 2025-07-10
### Cloudformation
#### Added
- NA

#### Changed
- NA

#### Removed
- NA

### Terraform
#### Added
- NA

#### Changed
- Updated default 3decision version to 3.4.5. @JonathanManass

#### Removed
- NA

## [3.4.4] - 2025-06-18
### Cloudformation
#### Added
- Added VolumeAvailabilityZone parameter to control where block volumes are created. @JonathanManass
- Added Templates upload to specific directory on release. @JonathanManass

#### Changed
- NA

#### Removed
- NA

### Terraform
#### Added
- Added pod identity association for license download. @JonathanManass

#### Changed
- Updated default 3decision version to 3.4.4. @JonathanManass

#### Removed
- NA

## [3.4.3] - 2025-06-18
### Cloudformation
#### Added
- Enforced IMDSv2 (Instance Metadata Service v2) for BootNode EC2 instance using MetadataOptions. @JonathanManass
- Added S3 bucket policy to StateBucket to enforce SSL-only access. @JonathanManass

#### Changed
- NA

#### Removed
- NA

### Terraform
#### Added
- S3 bucket policy resource to enforce SSL-only access in storage module. @JonathanManass
- README for Lambda function packaging instructions. @JonathanManass
- Exposed admin_username and db_instance_identifier outputs in database module and passed to secrets module. @JonathanManass
- Added app bucket to store loadbalancer access logs. @JonathanManass
- Enabled logging of recommended types for the EKS cluster. @JonathanManass

#### Changed
- Enabled KMS key rotation by default in main and eks modules. @JonathanManass
- Set k8s_public_access default to false. @JonathanManass
- Updated outputs and variables for secrets and kubernetes modules to support new features. @JonathanManass
- Updated allowed_service_accounts logic in storage module. @JonathanManass
- Set terraform providers to fixed versions. @JonathanManass
- Updated some helm charts / images registries to our own. @JonathanManass 

#### Removed
- NA

## [3.4.2] - 2025-06-17
### Cloudformation
#### Added
- Support for EKS Kubernetes versions 1.30–1.32 (default is now 1.32). @JonathanManass

#### Changed
- NA

#### Removed
- NA

### Terraform
#### Added
- Added postgres helm_release with bingo cartridge. @JonathanManass
- Optional KMS key creation and related variables for encryption in main and database modules. @JonathanManass
- Optional snapshot copy logic and variables in the database module. @JonathanManass
- Made resource creation for EKS, node groups, and OIDC provider conditional to create in an existing cluster. @JonathanManass
- Helm release and PVC deletion logic for cert-manager and Redis upgrades. @JonathanManass
- Additional variables for flexibility in EKS and database modules. @JonathanManass
- Added possibility to control external secrets via the pod identity association addon. @JonathanManass
- Added possibility to disable secret rotation. @JonathanManass

#### Changed
- Lowered externalSecrets update interval to minimize the chance of user locks. @JonathanManass
- Updated Oracle rotation lambda to unlock user after a minute if not accessible to avoid the application locking it during the update. @JonathanManass
- Refactored EKS, database, and secrets modules to use conditional resource creation and locals for cluster references. @JonathanManass
- Updated outputs to use local cluster references and conditional logic. @JonathanManass
- Updated storage class handling and made it conditional on encryption. @JonathanManass
- Updated secret and OIDC handling for PingID authentication. @JonathanManass
- Update redis chart version. @JonathanManass

#### Removed
- Removed choral & chemaxon release and related resources (database secrets, kubernetes resources) @JonathanManass

---
## [3.1.5] - 2025-01-10
### Cloudformation
#### Added
- NA

#### Changed
- NA

#### Removed
- NA

### Terraform
#### Added
- Added priority classes used by helm charts to prioritize pods @JonathanManass
- Updated helm chart default versions @JonathanManass

#### Changed
- Updated registry for all images to new prod registry @JonathanManass

#### Removed
- Nothing
---
## [3.1.4] - 2024-10-15
### Cloudformation
#### Added
- Added a codebuild project to run the terraform code @JonathanManass
- Added a parameter to make the creation of a seperate ec2 instance optional @JonathanManass
- Added a parameter to add tags to all terraform created resources @JonathanManass

#### Changed
- Updated EKS default version to 1.29 @JonathanManass
- Updated default role to run on codebuild and to allow tagging all resources @JonathanManass

#### Removed
- Removed the SSM Association to run terraform on an ec2 instance @JonathanManass

### Terraform
#### Added
- Added default tags to add tags to all resources @JonathanManass

#### Changed
- Updated 3decision helm chart default value to 3.1.4 @JonathanManass
- Updated sqlcl images tags @JonathanManass
- Updated hoststring to match new helm chart nomenclature @JonathanManass

#### Removed
- Nothing
---
## [3.0.7] - 2024-07-12
### Cloudformation
#### Added
- Added a permission to the user to update the description of IAM roles @JonathanManass

#### Changed
- Nothing

#### Removed
- Nothing

### Terraform
#### Added
- Added the reloader annotation to the sqlcl container @JonathanManass
- Added a reprocessing timestamp for the transfer from redis to oracle @aphilippejolivel

#### Changed
- Updated 3decision helm chart default value to 3.0.7 @aphilippejolivel
- Updated the time at which secrets update from every 30 days to every first sunday of the month at 2 AM @JonathanManass

#### Removed
- Removed the Redis bucket and its references @JonathanManass
---

## [3.0.5] - 2024-05-02
### Cloudformation
#### Added
- Added InboundCidrs parameter to specify ingress cidr blocks for the loadbalancer security group @JonathanManass

#### Changed
- Nothing

#### Removed
- Nothing

### Terraform
#### Added
- Added inbound_cidrs parameter passed to the helm chart @JonathanManass

#### Changed
- Updated 3decision helm chart default value to 3.0.5 @JonathanManass

#### Removed
- Nothing
---
