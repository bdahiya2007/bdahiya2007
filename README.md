# Hi, I'm Balraj Dahiya 👋

I build secure, production-style cloud systems on AWS. Every project below is deployed and tested for real, uses least-privilege IAM, and ships through CI/CD with **no long-lived AWS credentials** (GitHub Actions OIDC).

## Projects

| Project | Stack | What it shows |
|---|---|---|
| [secure-containerized-microservices-app-aws](https://github.com/bdahiya2007/secure-containerized-microservices-app-aws) ⭐ *start here* | Terraform, ECS Fargate, ALB, RDS, CodeDeploy | Blue/green deploys, private database, Secrets Manager, threat model, DR runbook, load and rollback tests |
| [secure-event-driven-orders-aws](https://github.com/bdahiya2007/secure-event-driven-orders-aws) | Terraform, API Gateway, SQS, Lambda, EventBridge, SNS, DynamoDB | Dead-letter queues, alarms, idempotent processing, threat model |
| [secure-serverless-api-aws](https://github.com/bdahiya2007/secure-serverless-api-aws) | Terraform, API Gateway, Cognito, Lambda, DynamoDB | Authenticated API, direct DynamoDB integration, optional DAX, caching, WAF and multi-region |
| [three-tier-web-app-aws](https://github.com/bdahiya2007/three-tier-web-app-aws) | CloudFormation, CloudFront, WAF, ALB, RDS, EFS | Three-tier WordPress with auto scaling, read replica, backups and a security review |
| [secure-static-website-aws](https://github.com/bdahiya2007/secure-static-website-aws) | CloudFormation, S3, CloudFront, ACM, WAF | Private origin with OAC, TLS, edge defence in depth, DR variant |

## How I work

- **Secure by default:** private subnets, least-privilege IAM, no secrets in code or state
- **Tested, not assumed:** each repo documents what was verified, what wasn't, and what went wrong
- **Cost-aware:** expensive features are off by default and stacks are torn down after testing
- **Documented:** architecture diagrams, runbooks, FAQs and `SECURITY.md` in every repo

## Skills

**Cloud:** AWS (VPC, ECS/Fargate, Lambda, API Gateway, RDS, DynamoDB, S3, CloudFront, WAF, Cognito, EventBridge, SQS/SNS, CloudWatch)
**IaC & CI/CD:** Terraform, CloudFormation, GitHub Actions (OIDC), CodeDeploy
**Security:** Threat modelling, secret scanning, Checkov, CodeQL, Dependabot
**Languages:** Python, Node.js, HCL, Bash

## Contact

- GitHub: [@bdahiya2007](https://github.com/bdahiya2007)
- LinkedIn: [balrajdahiya](https://www.linkedin.com/in/balrajdahiya/)
