# Week 13 – CloudFormation and Infrastructure as Code

## HarborTech Ticket Summary
Ticket TKT-2026-0013 involved a failed CloudFormation deployment for Bright Path Services caused by an invalid AMI ID.

## Client Impact
The failed deployment prevented the client from successfully creating the required infrastructure.

## AWS Services Involved
- AWS CloudFormation
- Amazon EC2
- Amazon VPC

## Virtualization Connection
CloudFormation allows virtual infrastructure and networking resources to be created automatically using templates.

## Evidence Reviewed
I deployed the lab stack in us-east-1. All eight resources were created successfully, and the stack reached CREATE_COMPLETE.

## Operational Analysis
I introduced an invalid CIDR block of 10.0.0.0/33 into the practice template. The lab-error stack failed because the LabVPC resource could not use the invalid CIDR block.

## Correction and Verification
I restored the CidrBlock property to reference LabVpcCidr and corrected the YAML formatting. The lab-fixed stack reached CREATE_COMPLETE at 22:37:44 on December 2, 2026.

## Recommendation
Use validated CloudFormation templates, approved parameters, consistent naming, and resource tags to reduce deployment errors.

## Cleanup
The practice stacks should be deleted through CloudFormation. Final deletion status has not yet been documented.

## Escalation Notes
As a Cloud Operations Intern, I must escalate permission issues and obtain approval before changing production infrastructure.

## Lessons Learned
Infrastructure as Code makes deployments more consistent and repeatable. Correcting the source template prevents the same error from happening again.

## Professional Vocabulary
- Infrastructure as Code: Managing infrastructure using configuration files.
- Stack: A collection of resources managed together.
- Rollback: Reversing changes after a failed deployment.
- CIDR: A method for defining IP address ranges.
