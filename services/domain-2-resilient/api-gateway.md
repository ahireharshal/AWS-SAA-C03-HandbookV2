# Amazon API Gateway — Application Integration/Security (Domain(s): 1, 2)

| Field | Detail |
|---|---|
| **Purpose** | Fully managed service to create, publish, secure, and manage REST, HTTP, and WebSocket APIs fronting Lambda, HTTP backends, or other AWS services |
| **Serverless?** | Fully serverless |
| **Security** | Authentication via IAM Roles (internal apps), Cognito (external/mobile users), or Custom (Lambda) Authorizer; custom domain HTTPS via ACM (cert must be in **us-east-1** for Edge-Optimized, in the API's own region for Regional); Private endpoint type restricts access to a VPC via interface VPC endpoint + resource policy |
| **Resiliency / HA** | Edge-Optimized endpoints route through CloudFront edge locations for global clients (API Gateway itself still lives in one region); Regional endpoints serve clients in the same region |
| **Performance** | Supports response caching to reduce backend load/latency; request throttling and API keys to control traffic; supports WebSocket protocol for bidirectional/real-time APIs |
| **Cost model** | Pay per API call plus caching/data transfer; cost-optimization angle: enable caching to cut backend invocations, use usage plans/API keys and throttling to control cost from abusive clients |
| **Integrates with** | AWS Lambda (proxy integration), HTTP endpoints (on-prem, ALB), AWS Service integrations (Step Functions, SQS, Kinesis Data Streams), Cognito, ACM, Route 53 |

## When to use

| Scenario keyword in question | Why this service fits |
|---|---|
| "expose a serverless REST API in front of Lambda" | API Gateway + Lambda = no infrastructure to manage, classic serverless API pattern |
| "need API versioning and multiple environments (dev/test/prod)" | API Gateway stages handle versioning and environment separation |
| "real-time bidirectional communication over the web" | API Gateway WebSocket API support |
| "authenticate mobile/external users on the API" | Cognito integration (User Pools) as the authorizer |
| "internal-only API restricted to a VPC" | Private endpoint type with interface VPC endpoint + resource policy |
| "add rate limiting/caching/API keys in front of an on-prem HTTP service or ALB" | HTTP integration type lets API Gateway front any HTTP endpoint and add throttling, caching, auth |
| "expose an AWS service (Step Functions, SQS) directly as an API without a Lambda" | AWS Service integration type calls the AWS API directly from API Gateway |
| "reduce latency for global API clients via edge caching" | Edge-Optimized endpoint type routes through CloudFront edge locations |

## When NOT to use (distractor table)

| Looks tempting because... | Why it's actually wrong | Correct service instead |
|---|---|---|
| "need full control over caching strategy and a custom CDN in front of a regional API" | Edge-Optimized already uses CloudFront but with less control; combine Regional endpoint + your own CloudFront distribution instead | API Gateway Regional endpoint + CloudFront |
| "internal service-to-service call, no external exposure or auth needed" | Adding API Gateway is unnecessary overhead for pure internal calls | Direct service invocation / ALB / internal NLB |
| "need hundreds of users with SAML federation and AWS credential vending" | API Gateway handles the API layer, not identity federation/credential vending itself | Amazon Cognito (Identity Pools) |

## Key numbers

| Metric | Value | Notes |
|---|---|---|
| Endpoint types | Edge-Optimized, Regional, Private | Edge-Optimized is the default |
| Edge-Optimized cert region requirement | **us-east-1** | Regional endpoint cert must be in the API's own region |

## Exam key points

- Edge-Optimized still runs the API in one region — it only routes client requests through CloudFront edge locations; it is not a multi-region deployment.
- Regional + your own CloudFront distribution gives more control over caching/behaviors than Edge-Optimized, which is why it's the answer when a question wants custom CDN control in front of a regional API.
- Private endpoint type requires an interface VPC endpoint plus a resource policy — it is the only type not reachable from the public internet.
- Auth choice signals: IAM roles → internal/AWS-to-AWS callers; Cognito User Pools → external/mobile end users; Lambda (custom) authorizer → custom token/header schemes (e.g. OAuth from a 3rd party).
- API Gateway is the API layer only — it doesn't vend AWS credentials or do identity federation itself; that's Cognito Identity Pools.
- Usage Plans + API Keys throttle/meter per customer; method-level throttling and account-level limits protect the backend regardless of caller.

## Real-world use case

A mobile app startup builds its backend as a set of Lambda functions and fronts them with API Gateway using a Regional endpoint, Cognito User Pools for user sign-in/sign-up, and response caching enabled to cut down on repeated Lambda invocations for frequently-read data — a classic serverless mobile-backend pattern with no servers to manage.
