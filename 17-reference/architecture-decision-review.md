# Rapid Architecture Decision Review

Use these cues as a starting point; exact requirements override any shortcut.

| Requirement | First technology/pattern to evaluate | Common wrong assumption |
|---|---|---|
| Buffer bursts and independently scale workers | SQS | SNS alone provides a consumer backlog |
| Strict ordering within business key | SQS FIFO or Kinesis partition strategy | Global ordering is automatically guaranteed |
| Multiple independent event consumers | SNS→SQS fan-out or EventBridge | One shared queue copies every event to every consumer |
| Cross-account event matching | EventBridge bus forwarding | VPC peering provides event authorization |
| Multi-step durable process | Step Functions / durable Lambda | Normal Lambda should wait indefinitely |
| HTTP path routing | ALB | NLB is an HTTP rule engine |
| Static global IPs for TCP/UDP | Global Accelerator | CloudFront caches arbitrary TCP |
| Private one-service access across overlapping CIDRs | PrivateLink | Peering can route overlapping CIDRs |
| Application-network service connectivity | VPC Lattice | TGW supplies app-aware service authorization |
| Cross-account wide routed network | Transit Gateway / Cloud WAN | Every VPC peer is transitive |
| Hybrid private DNS | Route 53 inbound/outbound Resolver | VPC default resolver can be queried directly from anywhere |
| IPv6 outbound only | Egress-only internet gateway | Standard IPv4 NAT automatically translates every IPv6 flow |
| S3 private in-VPC path | Gateway endpoint | Interface endpoint always minimizes cost |
| Web request threat protection | WAF | Network Firewall is equivalent to WAF |
| Central workforce SSO | IAM Identity Center | Cognito user pool is the standard AWS workforce account portal |
| Consumer login tokens | Cognito user pool | Identity pool itself is a user directory |
| External server temporary identity | IAM Roles Anywhere | Create permanently shared key |
| Restrict organization principals | SCP | SCP grants IAM access |
| Limit supported resources in organization | RCP | RCP replaces bucket policy |
| Dedicated cryptographic module | CloudHSM | Every KMS key requires customer-dedicated hardware |
| Post-quantum signing | ML-DSA | ML-KEM is a signature scheme |
| Post-quantum key establishment | ML-KEM | ML-DSA is bulk encryption |
| Managed genAI inference | Bedrock | Model fine-tuning required for RAG |
| Retrieve current approved documents | RAG / Knowledge Bases | Upload to prompt without authorization |
| Agent tool execution | AgentCore + least-privilege tool gateway | Tool permission derived from model's choice |
| High-impact AI actions | Deterministic human approval | Prompt warning alone enforces permission |
| Low-latency relational read scale | Aurora/RDS read replicas | Traditional Multi-AZ standby handles app reads |
| High-scale key-based access | DynamoDB | Scan is a substitute for access-pattern design |
| Durable shared Linux files | EFS | S3 object API is a POSIX filesystem |
| HPC parallel file processing | FSx for Lustre | General object storage supplies same filesystem semantics |
| Governed analytics on S3 | Glue + Lake Formation + Athena | Catalog stores actual data |
| Partner analysis without raw sharing | Clean Rooms | Share unrestricted raw datasets |
| Predictable spend | Suitable Savings Plans/reservations | Commitments guarantee EC2 capacity |
| Required reserved EC2 capacity | Capacity Reservation | Spot ensures availability |
| Unpredictable low-use DB workload | Assess eligible serverless/on-demand | Serverless always cheapest |
| Ransomware-resistant backup | Locked separate vault and restore testing | Replication = immutable backup |
| Identify resilience weaknesses | Resilience Hub | It injects every failure |
| Test controlled failures | FIS with stop conditions | Chaos means unbounded production disruption |
| DNS traffic failover | Route 53 health/failover | Clients ignore cached DNS |
| Controlled routing recovery | ARC | ARC replicates databases |
| Low-downtime database migration | DMS full-load + CDC | DMS automatically converts every stored procedure |
| Rehosting many servers | Transform MGN | Rehosting = complete refactor |
| Multi-account infrastructure baseline | StackSets / Control Tower | Deploy roles manually per account |
| Secure application releases | DevSecOps pipeline, scan/sign/gates | Signature proves absence of vulnerabilities |
| Root cause across microservices | OpenTelemetry/X-Ray + logs + metrics | CloudTrail gives app-level distributed traces |
| Real browser experience | RUM | Synthetics observes actual users |
| Check scheduled user journey | Synthetics | CPU metrics reveal all errors |
| Repair configuration safely | Config/EventBridge/SSM Automation | Uncontrolled remediation is desirable |
