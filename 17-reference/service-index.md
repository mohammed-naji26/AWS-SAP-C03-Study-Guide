# Official in-scope service index

[Home](../README.md)

All 105 services and features from the published in-scope list represented here have a dedicated cheat sheet. AWS identifies its service list as non-exhaustive and subject to change.


## Analytics

| Official service / feature | Architecture use | Cheat sheet |
|---|---|---|
| Amazon AppFlow | Managed SaaS data integration | [Open notes](../09-analytics-data-lakes/appflow.md) |
| Amazon Athena | Ad hoc SQL on object storage | [Open notes](../09-analytics-data-lakes/athena.md) |
| Amazon EMR | Managed big-data processing ecosystem | [Open notes](../09-analytics-data-lakes/emr.md) |
| Amazon Kinesis Data Streams | Replayable partitioned streaming events | [Open notes](../09-analytics-data-lakes/kinesis-data-streams.md) |
| Amazon MSK | Managed Kafka-compatible streaming | [Open notes](../09-analytics-data-lakes/msk.md) |
| Amazon OpenSearch Service | Search, analytics, supported vector workloads | [Open notes](../09-analytics-data-lakes/opensearch.md) |
| Amazon QuickSight | Analytics dashboards and reporting | [Open notes](../09-analytics-data-lakes/quicksight.md) |
| Amazon Redshift | Analytical data warehousing | [Open notes](../09-analytics-data-lakes/redshift.md) |
| AWS Clean Rooms | Restricted collaborative analytics | [Open notes](../09-analytics-data-lakes/clean-rooms.md) |
| AWS Glue | Catalog and managed data transformation | [Open notes](../09-analytics-data-lakes/glue.md) |
| AWS Lake Formation | Governed data lake access | [Open notes](../09-analytics-data-lakes/lake-formation.md) |

## Application integration

| Official service / feature | Architecture use | Cheat sheet |
|---|---|---|
| Amazon EventBridge | Event matching and forwarding | [Open notes](../08-application-integration/eventbridge.md) |
| Amazon MQ | Managed traditional messaging brokers | [Open notes](../08-application-integration/mq.md) |
| Amazon SNS | Publish/subscribe and notifications | [Open notes](../08-application-integration/sns.md) |
| Amazon SQS | Durable work queues and buffering | [Open notes](../08-application-integration/sqs.md) |
| AWS Step Functions | Durable orchestration and approval | [Open notes](../08-application-integration/step-functions.md) |

## Cloud financial management

| Official service / feature | Architecture use | Cheat sheet |
|---|---|---|
| AWS Budgets | Spend and forecast thresholds | [Open notes](../13-finops/budgets.md) |
| AWS Cost and Usage Report | Detailed billing records | [Open notes](../13-finops/cost-usage-report.md) |
| AWS Cost Categories | Business allocation categories | [Open notes](../13-finops/cost-categories.md) |
| AWS Cost Explorer | Cost analysis and forecast | [Open notes](../13-finops/cost-explorer.md) |
| Reserved Instances | Eligible steady usage commitments | [Open notes](../13-finops/reserved-instances.md) |
| Savings Plans | Spend commitments for eligible usage | [Open notes](../13-finops/savings-plans.md) |

## Compute

| Official service / feature | Architecture use | Cheat sheet |
|---|---|---|
| Amazon EC2 | Virtual servers and elastic fleets | [Open notes](../05-compute-containers/ec2.md) |
| AWS Application Auto Scaling | Scale supported resource capacities | [Open notes](../05-compute-containers/application-autoscaling.md) |
| AWS Elastic Beanstalk | Managed application environment | [Open notes](../05-compute-containers/elastic-beanstalk.md) |
| AWS Fargate | Managed container capacity | [Open notes](../05-compute-containers/fargate.md) |
| AWS Lambda | Event-driven functions | [Open notes](../05-compute-containers/lambda.md) |
| AWS Local Zones | Metro-area compute placement | [Open notes](../04-networking-hybrid/local-zones.md) |
| AWS Outposts | AWS infrastructure on premises | [Open notes](../04-networking-hybrid/outposts.md) |

## Containers

| Official service / feature | Architecture use | Cheat sheet |
|---|---|---|
| Amazon ECR | Container image registry with security workflows | [Open notes](../05-compute-containers/ecr.md) |
| Amazon ECS | AWS-native container orchestration | [Open notes](../05-compute-containers/ecs.md) |
| Amazon EKS | Managed Kubernetes | [Open notes](../05-compute-containers/eks.md) |

## Database

| Official service / feature | Architecture use | Cheat sheet |
|---|---|---|
| Amazon Aurora | Managed distributed relational clusters | [Open notes](../07-databases-cache/aurora.md) |
| Amazon DocumentDB | Document data with MongoDB compatibility | [Open notes](../07-databases-cache/documentdb.md) |
| Amazon DynamoDB | Key-value and document access | [Open notes](../07-databases-cache/dynamodb.md) |
| Amazon ElastiCache | In-memory caching | [Open notes](../07-databases-cache/elasticache.md) |
| Amazon Keyspaces | Cassandra-compatible database | [Open notes](../07-databases-cache/keyspaces.md) |
| Amazon MemoryDB | Durable in-memory database | [Open notes](../07-databases-cache/memorydb.md) |
| Amazon Neptune | Graph queries | [Open notes](../07-databases-cache/neptune.md) |
| Amazon RDS | Managed relational DB engines | [Open notes](../07-databases-cache/rds.md) |
| Amazon Timestream | Time series; assess supported offerings | [Open notes](../07-databases-cache/timestream.md) |

## Developer tools

| Official service / feature | Architecture use | Cheat sheet |
|---|---|---|
| AWS CDK | Programmatic constructs synthesized as IaC | [Open notes](../16-iac-devsecops/cdk.md) |
| AWS CloudFormation | Declarative infrastructure and stacks | [Open notes](../16-iac-devsecops/cloudformation.md) |
| AWS CodeBuild | Managed build/test execution | [Open notes](../16-iac-devsecops/codebuild.md) |
| AWS CodeCommit | Managed source control | [Open notes](../16-iac-devsecops/codecommit.md) |
| AWS CodeDeploy | Application deployment and rollout | [Open notes](../16-iac-devsecops/codedeploy.md) |
| AWS CodePipeline | Pipeline orchestration | [Open notes](../16-iac-devsecops/codepipeline.md) |
| AWS Distro for OpenTelemetry | Standardized telemetry instrumentation | [Open notes](../12-monitoring-operations/adot.md) |
| AWS X-Ray | Distributed tracing | [Open notes](../12-monitoring-operations/xray.md) |

## AI and ML

| Official service / feature | Architecture use | Cheat sheet |
|---|---|---|
| Amazon Bedrock | Managed GenAI model, RAG and agent integration | [Open notes](../10-ai-ml/bedrock.md) |
| Amazon SageMaker AI | Managed ML inference architecture | [Open notes](../10-ai-ml/sagemaker-ai.md) |

## Management and governance

| Official service / feature | Architecture use | Cheat sheet |
|---|---|---|
| Amazon CloudWatch | Operational metrics, logs and alarms | [Open notes](../12-monitoring-operations/cloudwatch.md) |
| AWS CloudTrail | API activity and audit trail | [Open notes](../12-monitoring-operations/cloudtrail.md) |
| AWS Compute Optimizer | Rightsizing recommendations | [Open notes](../13-finops/compute-optimizer.md) |
| AWS Config | Configuration compliance and remediation | [Open notes](../12-monitoring-operations/config.md) |
| AWS Control Tower | Governed landing zones | [Open notes](../02-accounts-governance/control-tower.md) |
| AWS Organizations | Organizational account policies and billing | [Open notes](../02-accounts-governance/organizations.md) |
| AWS Resilience Hub | Application resilience assessment | [Open notes](../15-resilience-dr/resilience-hub.md) |
| AWS RAM | Share supported AWS resources | [Open notes](../02-accounts-governance/ram.md) |
| Service Quotas | Track and manage applicable limits | [Open notes](../02-accounts-governance/service-quotas.md) |
| AWS Systems Manager | Operational management and runbooks | [Open notes](../12-monitoring-operations/systems-manager.md) |

## Migration and transfer

| Official service / feature | Architecture use | Cheat sheet |
|---|---|---|
| AWS Transform MGN | Server rehosting, formerly Application Migration Service | [Open notes](../14-migration-hybrid/transform-mgn.md) |
| AWS Data Transfer Terminal | High-bandwidth physical data transfer facility | [Open notes](../14-migration-hybrid/data-transfer-terminal.md) |
| AWS DMS | Database migration and change replication | [Open notes](../14-migration-hybrid/dms.md) |
| AWS DataSync | Managed file/object transfers | [Open notes](../14-migration-hybrid/datasync.md) |
| AWS SCT | Schema conversion assistance | [Open notes](../14-migration-hybrid/sct.md) |
| AWS Storage Gateway | Hybrid storage protocols | [Open notes](../14-migration-hybrid/storage-gateway.md) |
| AWS Transfer Family | Managed file exchange | [Open notes](../14-migration-hybrid/transfer-family.md) |
| AWS Transform | Supported migration and modernization capabilities | [Open notes](../14-migration-hybrid/transform.md) |

## Networking and content delivery

| Official service / feature | Architecture use | Cheat sheet |
|---|---|---|
| Amazon API Gateway | Managed API front door | [Open notes](../08-application-integration/api-gateway.md) |
| Amazon CloudFront | Edge HTTP content delivery | [Open notes](../04-networking-hybrid/cloudfront.md) |
| Amazon Route 53 | DNS routing and hybrid resolution | [Open notes](../04-networking-hybrid/route53.md) |
| Amazon VPC | Regional virtual networks | [Open notes](../04-networking-hybrid/vpc.md) |
| Amazon VPC Lattice | Application-level service networks | [Open notes](../04-networking-hybrid/vpc-lattice.md) |
| AWS Cloud WAN | Global policy-managed WAN | [Open notes](../04-networking-hybrid/cloud-wan.md) |
| AWS Direct Connect | Private dedicated/hosted connectivity | [Open notes](../04-networking-hybrid/direct-connect.md) |
| AWS Global Accelerator | Anycast global ingress/traffic routing | [Open notes](../04-networking-hybrid/global-accelerator.md) |
| AWS Network Firewall | Managed VPC network filtering | [Open notes](../04-networking-hybrid/network-firewall.md) |
| AWS PrivateLink | Private service access | [Open notes](../04-networking-hybrid/privatelink.md) |
| AWS Transit Gateway | Routed network hub | [Open notes](../04-networking-hybrid/transit-gateway.md) |
| AWS VPN | Encrypted hybrid connectivity | [Open notes](../04-networking-hybrid/vpn.md) |
| Elastic Load Balancing | ALB/NLB/GWLB traffic distribution | [Open notes](../04-networking-hybrid/elastic-load-balancing.md) |

## Security, identity and compliance

| Official service / feature | Architecture use | Cheat sheet |
|---|---|---|
| Amazon Cognito | Application customer identity | [Open notes](../03-identity-access/cognito.md) |
| Amazon GuardDuty | Managed threat detection | [Open notes](../11-security-compliance/guardduty.md) |
| Amazon Inspector | Vulnerability assessment | [Open notes](../11-security-compliance/inspector.md) |
| Amazon Security Lake | Central security data lake | [Open notes](../11-security-compliance/security-lake.md) |
| Amazon Verified Permissions | Fine-grained app authorization | [Open notes](../03-identity-access/verified-permissions.md) |
| AWS Certificate Manager | Certificate management | [Open notes](../11-security-compliance/acm.md) |
| AWS CloudHSM | Dedicated hardware cryptography | [Open notes](../11-security-compliance/cloudhsm.md) |
| AWS Directory Service | Directory integration | [Open notes](../03-identity-access/directory-service.md) |
| IAM | Identity, roles and policy controls | [Open notes](../03-identity-access/iam.md) |
| AWS KMS | Managed cryptographic keys including PQ keys | [Open notes](../11-security-compliance/kms.md) |
| AWS Secrets Manager | Managed secrets and rotation | [Open notes](../11-security-compliance/secrets-manager.md) |
| AWS Security Hub | Security posture and findings | [Open notes](../11-security-compliance/security-hub.md) |
| AWS Shield | DDoS protection | [Open notes](../11-security-compliance/shield.md) |
| AWS Verified Access | Application access based on trust | [Open notes](../03-identity-access/verified-access.md) |
| AWS WAF | Application request filtering | [Open notes](../11-security-compliance/waf.md) |

## Storage

| Official service / feature | Architecture use | Cheat sheet |
|---|---|---|
| Amazon Data Lifecycle Manager | Automated EBS snapshot/AMI lifecycle | [Open notes](../06-storage/data-lifecycle-manager.md) |
| Amazon EBS | Block volumes and snapshots | [Open notes](../06-storage/ebs.md) |
| Amazon EFS | Managed NFS file storage | [Open notes](../06-storage/efs.md) |
| Amazon FSx | Managed specialized filesystems | [Open notes](../06-storage/fsx.md) |
| Amazon S3 | Object storage, data lakes, retention | [Open notes](../06-storage/s3.md) |
| AWS Backup | Central backup policy and protection | [Open notes](../06-storage/backup.md) |
| AWS Elastic Disaster Recovery | Continuous server recovery replication | [Open notes](../15-resilience-dr/elastic-disaster-recovery.md) |

## Testing and resilience

| Official service / feature | Architecture use | Cheat sheet |
|---|---|---|
| AWS Fault Injection Service | Controlled chaos experiments | [Open notes](../15-resilience-dr/fault-injection-service.md) |

- [Official in-scope and out-of-scope list](https://docs.aws.amazon.com/aws-certification/latest/solutions-architect-professional-03/sap-03-in-scope-services.html)
