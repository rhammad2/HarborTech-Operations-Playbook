# Week 14 – Final Support Desk

## HarborTech Ticket Summary
- Ticket: TKT-2026-1405
- Client: Brookfield Cafe Group
- Region: us-east-1
- Stack: ht-hammadr-final

## Client Impact
The online ordering website was unavailable across all nine locations, causing delays and lost revenue.

## AWS Services Involved
- AWS CloudFormation
- Amazon EC2
- Amazon S3
- Amazon VPC
- AWS Systems Manager

## Virtualization Connection
The website runs on an EC2 virtual server. Although the instance was running, the Apache web service was inactive.

## Evidence Reviewed
- CloudFormation status: CREATE_COMPLETE
- EC2 instance: i-05744beb0ec2b05ec
- Security group allowed HTTP traffic on port 80.
- The route table had an active internet gateway route.
- Apache status: inactive (dead).
- The HTTP connection failed immediately.

## Operational Analysis
The defect was located in the WebServer UserData property. The template enabled Apache but did not start the service.

## Correction and Recommendation
I started Apache using `sudo systemctl start httpd` through Session Manager. The website returned HTTP/1.1 200 OK, and the S3 catalog file was still available.

The template should replace `systemctl enable httpd` with `systemctl enable --now httpd` to prevent the same problem in future deployments.

## Escalation Notes
In a production environment, changes to the server and deployment template should be approved by the senior cloud engineer or authorized change manager.

## Lessons Learned
A successful CloudFormation deployment does not guarantee that an application is working. Testing the website and checking service status are important before confirming success.

## Professional Vocabulary
- **UserData:** Instructions executed when an EC2 instance launches.
- **HTTP 200 OK:** A successful HTTP response.
- **Infrastructure as Code:** Managing infrastructure through configuration templates.
- **Session Manager:** A service used to securely access managed instances.
