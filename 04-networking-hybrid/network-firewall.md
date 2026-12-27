# AWS Network Firewall

[Home](../README.md) · [Section contents](README.md) · [Exam skill map](../17-reference/skill-coverage-map.md)

**Official in-scope service** · **SAP-C03 skills:** 1.4.3

## Key facts

- Managed stateful/stateless VPC network filtering and inspection with endpoints in configured AZs.
- Stateless rule actions apply independent packet matching; stateful rules examine flow context and supported protocol information.
- Design routes through firewall endpoints both directions for stateful inspection; AZ affinity and route symmetry matter.
- Central inspection VPC with TGW or distributed endpoints: trade cost/operations vs isolation/failure domains.
- Use logging and alarms; DNS filtering may use Resolver DNS Firewall, HTTP request protection use WAF.

## Exam decision / common trap

> Network Firewall inspects network traffic; WAF filters supported application-layer web requests; Security Groups limit ENI access.

## AWS references

- [Service or feature documentation](https://docs.aws.amazon.com/network-firewall/)
- [Official SAP-C03 domain 1](https://docs.aws.amazon.com/aws-certification/latest/solutions-architect-professional-03/solutions-architect-professional-03-domain1.html)
- [AWS documentation directory](https://docs.aws.amazon.com/)
