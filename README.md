# Hi, I'm Balraj Dahiya 👋

I build secure, production-style cloud systems on AWS. Every project below was deployed and verified on AWS, with cost kept low: billed features are off by default and stacks are torn down when idle. Each uses least-privilege IAM and ships through CI/CD with **no long-lived AWS credentials** (GitHub Actions OIDC).

## Projects

| Project | Stack | Highlights |
|---|---|---|
| [secure-containerized-microservices-app-aws](https://github.com/bdahiya2007/secure-containerized-microservices-app-aws) ⭐ *start here* | Terraform, ECS Fargate, ALB, RDS | Blue/green deploys, threat model, DR runbook, load tests |
| [secure-event-driven-orders-aws](https://github.com/bdahiya2007/secure-event-driven-orders-aws) | Terraform, API Gateway, SQS, Lambda, EventBridge | Dead-letter queues, idempotent processing, threat model |
| [secure-serverless-api-aws](https://github.com/bdahiya2007/secure-serverless-api-aws) | Terraform, API Gateway, Cognito, Lambda, DynamoDB | Authenticated API, optional DAX, WAF, multi-region |
| [three-tier-web-app-aws](https://github.com/bdahiya2007/three-tier-web-app-aws) | CloudFormation, CloudFront, WAF, ALB, RDS | Auto scaling, read replica, backups, security review |
| [secure-static-website-aws](https://github.com/bdahiya2007/secure-static-website-aws) | CloudFormation, S3, CloudFront, WAF | Private origin with OAC, TLS, DR variant |

## How I work

- **Secure by default:** private subnets, least-privilege IAM, no secrets in code or state
- **Tested, not assumed:** results are written up, including what went wrong
- **Cost-aware:** expensive features are off by default and stacks are torn down after testing
- **Documented:** architecture diagrams and a `SECURITY.md` in every repo, plus runbooks and FAQs where relevant

## Skills

- **Cloud:** AWS (VPC, ECS/Fargate, Lambda, API Gateway, RDS, DynamoDB, S3, CloudFront, WAF, Cognito, EventBridge, SQS/SNS, CloudWatch)
- **IaC & CI/CD:** Terraform, CloudFormation, GitHub Actions (OIDC), CodeDeploy
- **Security:** Threat modelling, secret scanning, Checkov, CodeQL, Dependabot
- **Languages:** Python, Node.js, HCL, Bash

## Contact

- GitHub: [@bdahiya2007](https://github.com/bdahiya2007)
- LinkedIn: [balrajdahiya](https://www.linkedin.com/in/balrajdahiya/)
