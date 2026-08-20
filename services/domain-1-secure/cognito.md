# Amazon Cognito — Security/Identity (Domain(s): 1)

| Field | Detail |
|---|---|
| **Purpose** | Identity for your customer-facing web/mobile apps: sign-up/sign-in (User Pools) and AWS resource access for app users (Identity Pools) *(gk — not in this slide range, but explicitly named in exam guide Task 1.2)* |
| **Serverless?** | Fully serverless / Managed |
| **Security** | User Pools support MFA, password policies, hosted UI, social/SAML/OIDC federation; Identity Pools grant temporary AWS credentials via STS *(gk)* |
| **Resiliency / HA** | Regional service, managed and highly available *(gk)* |
| **Performance** | Scales to millions of users automatically *(gk)* |
| **Cost model** | Pay per Monthly Active User (MAU) beyond a free tier *(gk)* |
| **Integrates with** | API Gateway (Cognito authorizer), ALB authentication, AppSync, WAF (Web ACL on Cognito User Pool), S3/DynamoDB (via Identity Pool temp credentials) |

## When to use

| Scenario keyword in question | Why this service fits |
|---|---|
| "app users sign up/sign in to a mobile or web app" | Cognito User Pools — managed user directory with hosted UI, MFA, social login *(gk)* |
| "let authenticated app users access S3/DynamoDB directly with temporary AWS creds" | Cognito Identity Pools (Federated Identities) hand out temporary IAM credentials via STS *(gk)* |
| "authenticate users at the Application Load Balancer or API Gateway" | Cognito User Pool integrates directly as an authorizer with ALB/API Gateway *(gk)* |
| "let users log in with Google/Facebook/SAML and access AWS resources" | Cognito Identity Pool federates external IdPs to temporary AWS credentials *(gk)* |

## When NOT to use (distractor table)

| Looks tempting because... | Why it's actually wrong | Correct service instead |
|---|---|---|
| "Employees need SSO to the AWS console/multiple AWS accounts" | Cognito is for customer/app-facing identity, not workforce access to AWS accounts | AWS IAM Identity Center |
| "Need to grant a Lambda function or EC2 instance access to AWS APIs" | Cognito is for end-user identity, not compute-resource identity | IAM Role |
| "Manage an actual on-prem-style Active Directory" | Cognito isn't a directory service | AWS Directory Service |

## Key numbers

| Metric | Value | Notes |
|---|---|---|
| Cognito components | **User Pools** (authentication/directory) vs **Identity Pools** (authorization/temp AWS creds) | *(gk)* |
