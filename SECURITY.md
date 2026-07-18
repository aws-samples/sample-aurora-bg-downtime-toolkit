# Security Policy

## Reporting a Vulnerability

If you discover a potential security issue in this project, we ask that you notify AWS/Amazon Security via our [vulnerability reporting page](http://aws.amazon.com/security/vulnerability-reporting/) or directly via email to aws-security@amazon.com.

Please do **not** create a public GitHub issue for security concerns.

## Scope Notes for This Sample

- This is **sample code** for benchmarking Aurora MySQL downtime. It is not intended for production use without review.
- The included live status server (`scripts/live-status-server.py`) binds to `localhost` only and exposes no public endpoint. Do not expose it to a public network.
- Running this toolkit provisions real AWS resources that incur cost. Verify that `cdk destroy` completed to avoid residual charges.
- No credentials, tokens, or secrets are hardcoded. The toolkit reads the database secret ARN from CloudFormation outputs at runtime.
