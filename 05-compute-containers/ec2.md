# Amazon EC2

[Home](../README.md) · [Section contents](README.md) · [Exam skill map](../17-reference/skill-coverage-map.md)

**Official in-scope service** · **SAP-C03 skills:** 3.1.1, 3.1.2, 4.1.2

## Key facts

- Instance families optimize CPU, memory, storage, GPU or network; benchmark actual demand and software compatibility.
- AMIs/launch templates standardize fleets; IAM instance profile supplies temporary credentials.
- EBS persists independently according to delete settings; instance store is ephemeral local storage.
- Spread stateless instances across AZs in Auto Scaling group behind ELB; lifecycle hooks support initialization/drain.
- Placement groups: cluster for tight low-latency/high-throughput, spread for isolated failure domains, partition for distributed workloads.
- Use On-Demand for uncertainty, commitments for steady demand, Spot for interruptible workloads, Capacity Reservations for eligible required capacity.

## Exam decision / common trap

> EC2 gives OS-level control; managed containers/Lambda reduce host maintenance where constraints permit.

## AWS references

- [Official SAP-C03 domain 3](https://docs.aws.amazon.com/aws-certification/latest/solutions-architect-professional-03/solutions-architect-professional-03-domain3.html)
- [Official SAP-C03 domain 4](https://docs.aws.amazon.com/aws-certification/latest/solutions-architect-professional-03/solutions-architect-professional-03-domain4.html)
- [AWS documentation directory](https://docs.aws.amazon.com/)
