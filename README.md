# Final AWS Cloud Deployment Project — Serverless Cloud Task Manager
**Intern:** Swathilakshmi V (`CDS/INTERN/263930`)  
**Track:** AWS Cloud & DevOps Internship — Codomax Digital Solutions

## Architecture Overview
This real-world cloud application integrates **5 core AWS services**:
1. **Amazon S3:** Hosts the static HTML/CSS/JS frontend with configured bucket policies.
2. **Amazon API Gateway:** Exposes secure RESTful HTTPS endpoints (`GET` / `POST`).
3. **AWS Lambda:** Executes serverless Python business logic without managing servers.
4. **Amazon RDS (MySQL):** Stores persistent application records inside an isolated private VPC subnet.
5. **AWS IAM & Amazon CloudWatch:** Enforces least-privilege access control and monitors execution logs.

## Security & Permissions
- IAM Execution Role attached to AWS Lambda granting only `AWSLambdaBasicExecutionRole` and RDS access.
- Security Groups restrict RDS inbound traffic (Port 3306) strictly to the Lambda/VPC security group.
