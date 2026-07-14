# AWS Portfolio — Pawan

Three hands-on AWS builds covering the core patterns tested on the AWS Certified Solutions Architect – Associate exam and used in real production systems: highly-available compute, serverless application design, and data engineering.

Every resource below was built manually in the AWS Console (no templates copy-pasted), tested end-to-end, and torn down afterward to avoid ongoing cost — with real troubleshooting along the way, documented in each write-up rather than smoothed over.

## Projects

| Project | What it demonstrates | Core services |
|---|---|---|
| [Highly-Available Web Tier](./project-1-highly-available-web-tier.md) | VPC network design, public/private subnet isolation, load balancing, auto scaling | VPC, EC2, Application Load Balancer, Auto Scaling |
| [Serverless CRUD API](./project-2-serverless-crud-api.md) | Event-driven serverless architecture, NoSQL data modeling, API design | Lambda, API Gateway, DynamoDB |
| [Data Lake Pipeline](./project-3-data-lake-pipeline.md) | Schema-on-read data cataloging, SQL analytics without servers, ETL/format conversion | S3, Glue, Athena |

## Skills demonstrated across all three

Network security design (public vs. private subnets, security groups scoped to least privilege), IAM role-based access for services (no long-lived credentials on any compute resource), infrastructure troubleshooting (diagnosed and fixed a misconfigured Auto Scaling subnet, a launch template network override, and cross-region Data Catalog constraints), and cost-conscious engineering (identified which AWS services carry real charges vs. free tier, and cleaned up billable resources immediately after testing).

## Tech stack

AWS (VPC, EC2, Application Load Balancer, Auto Scaling Groups, IAM, S3, Glue, Athena, Lambda, API Gateway, DynamoDB, Systems Manager Session Manager, RDS), Python, SQL, Linux (Amazon Linux 2023).
