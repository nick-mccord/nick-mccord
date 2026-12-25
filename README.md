# Nick McCord

Senior Startup Solutions Architect working with thousands of startups at AWS since 2022. Additional specialization, as part of the Edge Services Technical Field Community (TFC), in AWS WAF, CloudFront, Shield Advanced, and Global Accelerator.

## Work

| Project | What it is | Write-up | Published |
|---|---|---|---|
| **[sample-traffic-shaping-for-amazon-bedrock](https://github.com/aws-samples/sample-traffic-shaping-for-amazon-bedrock)** | A distributed rate limiter that puts one admission gate in front of Amazon Bedrock. Bursts past a model's quota wait in a FIFO queue and drain at the model's RPM/TPM pace, so async GenAI workloads get steady backpressure instead of retry storms. `Step Functions · Lambda · DynamoDB · SQS` | [AWS Builder Center, Part 2](https://builder.aws.com/content/3DgcVkGOGQWumJouGwVKKdP9yyW/building-a-resilient-inference-engine-is-essential-for-genai-workloads) | Aug 2026 |
| **[Web Almanac 2025: CDN chapter](https://almanac.httparchive.org/en/2025/cdn)** | Co-author and analyst on the CDN chapter of HTTP Archive's annual State of the Web report, which measures how content delivery networks serve the web. | [DOI 10.5281/zenodo.18258991](https://doi.org/10.5281/zenodo.18258991) | Jan 2026 |
| **[cloudfront-chargeback-logging](https://github.com/aws-samples/cloudfront-chargeback-logging)** | Splits the cost of one shared CloudFront distribution by origin or behavior, so multi-tenant SaaS teams can answer "what does this customer actually cost us?" Logs are queried in Athena and charted in QuickSight. `AWS CDK · CloudFront · Athena` | [AWS Networking & Content Delivery blog](https://aws.amazon.com/blogs/networking-and-content-delivery/implementing-granular-cost-analysis-for-multi-tenant-cloudfront-distributions/) | Sep 2024 |
| **[amazon-cloudfront-pixel-tracking](https://github.com/aws-samples/amazon-cloudfront-pixel-tracking)** | First-party, tag-free web analytics collected at the edge. A 1x1 pixel request is captured by CloudFront real-time logs and streamed through Kinesis to S3 for analysis. `AWS CDK · CloudFront · Kinesis` | [Part 1](https://aws.amazon.com/blogs/networking-and-content-delivery/tracking-pixel-driven-web-analytics-with-aws-edge-services-part-1/) · [Part 2](https://aws.amazon.com/blogs/networking-and-content-delivery/tracking-pixel-driven-web-analytics-with-aws-edge-services-part-2/) | Sep 2023 |

## Side projects

| Project | What it is | Published |
|---|---|---|
| **[wow-forever-ah](https://github.com/nick-mccord/wow-forever-ah)** | Auction-house tracker for WoW: Forever. Hourly full-AH snapshots from the Blizzard API feed a farm ranking (gold/hour by mob and dungeon), price-anomaly callouts, a guild scouting page with Warcraft Logs parses, and an in-game price addon kept fresh by a signed Windows updater. `Bun · TypeScript · SQLite · Lua` | Dec 2026 |

**Personal site:** [nickmccord.com](https://nickmccord.com)

**Social:** [LinkedIn](https://www.linkedin.com/in/npmccord)

<sub>Views here are my own.</sub>
