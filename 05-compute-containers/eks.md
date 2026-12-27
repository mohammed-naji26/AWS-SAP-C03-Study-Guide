# Amazon EKS

[Home](../README.md) · [Section contents](README.md) · [Exam skill map](../17-reference/skill-coverage-map.md)

**Official in-scope service** · **SAP-C03 skills:** 1.1.6, 1.1.9, 2.1.3, 4.2.6, 5.3.2, 5.4.4

## Key facts

- Managed Kubernetes control plane; select managed node groups, Fargate or other supported provisioned node choices.
- Pod/Deployment manages workload replicas; Service stable endpoint; AWS Load Balancer Controller integrates supported ALB/NLB.
- HPA scales pods; Cluster Autoscaler/Karpenter or supported managed mechanisms scale nodes; pending pods may indicate insufficient node capacity.
- EKS Pod Identity or IRSA provides scoped AWS access to workloads; avoid giving every pod broad node role privileges.
- Separate namespaces, RBAC, network policies, pod security, and tenant constraints; Kubernetes RBAC differs from IAM.
- Cross-Region DR requires separately deployed clusters, manifests/config, images, secrets and replicated persistent data.

## Exam decision / common trap

> Kubernetes ecosystem or portability mandate → EKS; simpler AWS-native containers → ECS.

## AWS references

- [Official SAP-C03 domain 1](https://docs.aws.amazon.com/aws-certification/latest/solutions-architect-professional-03/solutions-architect-professional-03-domain1.html)
- [Official SAP-C03 domain 2](https://docs.aws.amazon.com/aws-certification/latest/solutions-architect-professional-03/solutions-architect-professional-03-domain2.html)
- [Official SAP-C03 domain 4](https://docs.aws.amazon.com/aws-certification/latest/solutions-architect-professional-03/solutions-architect-professional-03-domain4.html)
- [Official SAP-C03 domain 5](https://docs.aws.amazon.com/aws-certification/latest/solutions-architect-professional-03/solutions-architect-professional-03-domain5.html)
- [AWS documentation directory](https://docs.aws.amazon.com/)
