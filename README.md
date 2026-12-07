### Hi, I'm Afonso

**Cloud engineer working towards Solutions Architect.** I design AWS systems around a business requirement, deploy them on real AWS, break them on purpose, and publish what I measured and what it cost, including what went wrong.

Background in backend development (Node.js, Django). Currently studying for AWS Solutions Architect – Associate.

**How I work**

- **Measured, not claimed.** Every failover time, latency and cost figure in these repos is dated and reproducible.
- **Failure paths first.** I inject the faults: stopping tasks, forcing database failovers, cutting VPN tunnels, failing payments.
- **Cost is a design input.** Each project records its list-price estimate and the spend AWS actually billed.
- **Decisions are written down.** Each repo has architecture decision records (ADRs), including the ones I later reversed.

---

#### [aws-ha-web-platform](https://github.com/pimentafonso/aws-ha-web-platform): keep a web API up through the loss of a server, a cache or a database

ECS Fargate across two Availability Zones, RDS PostgreSQL Multi-AZ, ElastiCache for Valkey, and CloudFront with WAF, all in CloudFormation. It deploys from GitHub Actions through OIDC, using roles fenced by a permissions boundary.

- Stopping a container and failing over the cache: **0 client errors**.
- A forced database failover finished in **29 s** on AWS's side, yet the app saw errors for **6 to 14 minutes**. I traced the cause to IAM database authentication on the new primary and changed how the app signs in, which cut the errors to **22–23 s** ([ADR](https://github.com/pimentafonso/aws-ha-web-platform/blob/main/docs/adr/0003-database-sign-in-options.md)).
- **$2.49** billed for five deploy-test-teardown sessions, about 8½ hours of dev and prod.

#### [aws-hub-spoke-network-lab](https://github.com/pimentafonso/aws-hub-spoke-network-lab): connect isolated workloads, shared services and an on-premises site

Transit Gateway segmentation, centralised egress, a site-to-site VPN with BGP, PrivateLink across overlapping IP ranges, and hybrid DNS with Route 53 Resolver endpoints, all in Terraform. Every session runs a 26-path connectivity test and uses VPC Flow Logs to confirm each block happened where the design says it should.

- **15 measured VPN failovers.** I traced a 47 s failback to a BGP retry timer, and one setting cut it to **1–5 s**.
- **Least privilege that still works.** The cleanup Lambda reported a Resolver endpoint as deleted while it kept billing. CloudTrail showed that Route 53 Resolver deletes the endpoint's network interfaces using the caller's own permissions. I fixed it with a permission that applies only when an AWS service makes the call on the Lambda's behalf.
- **A tested safety net.** A Lambda reaper cleared a forgotten lab (all 29 billable resources) in one scheduled run, **15.8 min** after it expired.
- **$1.03** billed for the whole of November.

#### [aws-event-driven-orders](https://github.com/pimentafonso/aws-event-driven-orders): take orders without double-charging or losing one, at a known cost per order

An HTTP API with idempotency keys, DynamoDB Streams as an outbox, an EventBridge Pipe, a Step Functions saga with compensation, and SQS dead-letter queues, all in Terraform.

- A k6 load test up to 20 orders a second found a race: **106** orders were wrongly rejected as out of stock. After the fix, **4,201 of 4,201** orders were confirmed with no errors and a p99 API latency of 251 ms.
- At 50% injected payment and notification failures: **0** failed sagas, and every dead-lettered message was redriven.
- **$127 per million orders**, calculated from measured usage. 79% of that is Step Functions, and an ADR covers the cheaper alternative and what it would give up.

---

**Next:** a multi-account landing zone (AWS Organizations, SCP guardrails, centralised logging and security).

**Tools:** AWS · Terraform · CloudFormation · GitHub Actions · Python · Node.js · PostgreSQL · DynamoDB · Docker · k6

[LinkedIn](https://www.linkedin.com/in/silvafonso)
