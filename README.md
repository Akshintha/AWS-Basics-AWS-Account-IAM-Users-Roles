# AWS Basics: AWS Account, IAM, Users & Roles

 1. AWS Account
An AWS Account is your personal workspace in AWS. It allows you to access and use AWS services like EC2, S3, Lambda, and Redshift.

### Steps to Create an AWS Account
1. Go to https://aws.amazon.com
2. Click **Create an AWS Account**.
3. Enter your email address and password.
4. Add your contact information.
5. Enter your payment details.
6. Verify your phone number.
7. Choose the **Free Tier** plan.
8. Sign in to the AWS Management Console.

---

# 2. IAM (Identity and Access Management)
IAM is an AWS service used to control who can access AWS resources and what actions they are allowed to perform.

### Example
- Create users for your team.
- Give developers access to EC2.
- Give analysts access to Redshift.
- Restrict access to sensitive resources.

---

# 3. IAM User
An IAM User is an individual person who has permission to use an AWS account.

Each user has:
- Username
- Password (for Console login)
- Access Keys (for CLI or SDK)

---

# 4. IAM Role
An IAM Role is a set of permissions that can be temporarily assumed by users, applications, or AWS services.
---

rmanent login credentials and assigned permissions.

**IAM Role:** A temporary set of permissions that can be assumed by AWS services, applications, or users.
