# PhotoShare — AWS Cloud Engineering Portfolio

**Murad Huruy | Project 01 | Technical implementation: December 8, 2026**

## Overview

PhotoShare is a photo-sharing application deployed in a personal AWS environment as a hands-on cloud engineering project. The focus was infrastructure deployment, networking, access control, event-driven integration, observability, troubleshooting and elastic compute—not authorship of the original application.

The deployment uses the existing `kodekloud/photosharing-app` Docker image. I rebuilt the infrastructure outside the temporary training lab, configured the application and its dependencies, and extended the deployment with CPU-based Auto Scaling and monitoring. The original application and its copyright remain with their respective owners.

## Architecture

![PhotoShare AWS architecture](docs/architecture.svg)

The diagram shows the logical deployment and service relationships. It is not an infrastructure-as-code template or a complete inventory of every AWS resource.

| Component | Role |
| --- | --- |
| Amazon VPC | Custom network in us-east-1, with two public and two private subnets across two Availability Zones |
| IAM and security groups | Service roles and network access controls |
| Amazon EC2 and Docker | Amazon Linux 2023 web servers; host port 80 maps to container port 8000 |
| Application Load Balancer | Public HTTP endpoint, routing to healthy EC2 targets |
| Amazon RDS for MySQL | Application records and photo metadata; private database subnet group |
| AWS Secrets Manager | Database credential storage and retrieval |
| Amazon S3 | Photo object storage with encryption configured during deployment |
| AWS Lambda | S3-triggered metadata extraction and webhook delivery to the application |
| EC2 Auto Scaling | Launch template and automated provisioning; min 1, initial/idle desired 1, max 2, 50% CPU target |
| Amazon CloudWatch | Logs, metrics, dashboard and alarms; Lambda log retention set to seven days |
| Amazon SNS | Email notifications from CloudWatch alarms |

## How it works

1. A browser accesses the application through the internet-facing load balancer. The target group forwards HTTP requests to a healthy EC2 instance running the container.
2. The application uses RDS for persistent records, S3 for photo objects and Secrets Manager for database credentials.
3. An S3 object-created event invokes Lambda. The function extracts object metadata and posts it to the application's `/api/webhook` endpoint via the load balancer. The application handles the metadata record.
4. CloudWatch monitors compute and application components. Target tracking adjusts EC2 capacity; custom alarms send notifications through SNS.

## Deployment approach

The environment was configured through the AWS Management Console and AWS CLI. The following is a high-level reconstruction, not a tested one-command deployment recipe.

1. Create the VPC, subnets, internet gateway and route tables.
2. Configure application-specific security groups and IAM roles for EC2 and Lambda.
3. Provision RDS MySQL with the private DB subnet group; configure Secrets Manager.
4. Create an S3 bucket and configure encryption and application access.
5. Launch an Amazon Linux EC2 instance, install Docker, configure the application environment and deploy the container. Verify HTTP on port 80.
6. Configure an HTTP target group and internet-facing ALB across two public subnets; verify a healthy target.
7. Configure Lambda, its environment and S3 event trigger; test upload and metadata processing.
8. Configure CloudWatch alarms, dashboard and SNS subscription.
9. Create a launch template with a Docker bootstrap script and an Auto Scaling Group. Enable detailed monitoring and target tracking; verify automated launches and scaling.
10. Confirm gallery continuity, stop the original standalone server, and test alarm notifications.

The exact environment-variable schema, original bootstrap script, Lambda source, IAM policy JSON and image license have not been included in this starter. Recover and sanitize those before publishing executable deployment instructions. Do not place credentials, secret values, live endpoints or account identifiers in the repository.

## Validation results

| Test | Observed result |
| --- | --- |
| Local HTTP test | HTTP 200 for the application and posts endpoint |
| ALB access | Application rendered in the browser; target health verified |
| Photo upload and gallery | Two test photos rendered; gallery data remained accessible after instance replacement |
| Lambda integration | Metadata extraction logged; webhook returned HTTP 200 |
| Manual scale-out | Desired capacity increased from one to two; two ASG instances became InService |
| Automatic scale-in | CloudWatch target tracking reduced capacity from two to one |
| CPU-triggered scale-out | AlarmHigh triggered policy; desired capacity increased from one to two |
| Post-test state | One healthy registered ALB target; original standalone instance stopped |
| Monitoring dashboard | Group CPU metric showed a near-100% peak during stress test and a return to low utilization; healthy target count reached two |
| SNS delivery | Direct SNS test email received |
| CloudWatch notification | Simulated high-CPU alarm triggered SNS email delivery |

The notification test simulated an alarm state; it was not evidence of a real 80% notification threshold breach. The automatic scaling test used real generated CPU load. Tests were carried out on December 8, 2026; results describe that session, not an ongoing availability guarantee.

## Troubleshooting case study

**Issue:** The first Auto Scaling instance failed ALB health checks. `cloud-init` reported an execution-format error, Docker was not installed, and port 80 was unavailable.

**Diagnosis:** Inspection of the user-data script revealed a blank line before the `#!/bin/bash` interpreter directive. Bash syntax checking alone did not reveal this execution problem.

**Resolution:** Corrected user data, created launch template Version 2, updated the ASG and replaced the failed instance. Verified `cloud-init` completion, running Docker container, HTTP 200, healthy target status and retrieval of existing gallery records. Version 3 subsequently enabled detailed monitoring for future instances.

**Lesson:** Validate instance bootstrap execution, application health and service integration separately. A running EC2 instance is not necessarily a healthy application target.

## Observability and scaling evidence

![Scaling activity history](evidence/automatic-scaling.png)

*Activity history showing policy-triggered scale-out and prior scale-in.*

![CloudWatch dashboard](evidence/monitoring-dashboard.png)

*Observed CPU peak, healthy target counts and application request metrics.*

![Alarm notification](evidence/alarm-notification.png)

*Email confirming the controlled CloudWatch-to-SNS notification test.*

## Security, cost and limitations

This is a temporary learning deployment, not a production-ready service. HTTP was used for demonstration. HTTPS, webhook authentication verification, comprehensive access-policy review, backup and recovery testing, and repeatable infrastructure-as-code deployment are future improvements. Two Availability Zones are configured for the web tier, but an idle capacity of one instance does not provide continuous redundant compute; database Multi-AZ failover has not been demonstrated.

The deployment avoided NAT gateways and used a small scaling range. Detailed monitoring, EC2, ALB, RDS, storage, secrets and other resources may consume credits or incur charges depending on the AWS account plan. Stopped instance storage may continue consuming credits. Review billing and preserve evidence before resource cleanup. Do not stop an ASG instance directly to suspend the project; adjust the group configuration intentionally and consider the dependencies first.

The CPU alarm description was observed to contain an outdated ten-minute wording; the actual condition shown in the final test email was two of two 60-second periods at or above 80%. Update the description and verify the alarm has returned to OK before closing the testing session.

## Next steps

- Recover and sanitize actual user data and Lambda code; document the original image license and attribution.
- Add HTTPS and verify webhook authentication and least-privilege IAM configuration.
- Reproduce the infrastructure using Terraform or CloudFormation.
- Review billing, decide whether to keep the demonstration online, and document cleanup.

## Attribution

Original PhotoShare application: KodeKloud training image (`kodekloud/photosharing-app`). This portfolio documents my AWS infrastructure deployment and testing, with AI-assisted guidance and troubleshooting. No claim is made to authorship or redistribution rights for the original application or test photographs.
