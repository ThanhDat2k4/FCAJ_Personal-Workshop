---
title: "Blog 2"
date: 2024-01-01
weight: 1
chapter: false
pre: " <b> 3.2. </b> "
---

# Deploying multi-Region serverless applications with AWS Lambda Web Functions

[Read the original Facebook post](https://www.facebook.com/groups/awsstudygroupfcj/permalink/2370528420378783)

On one product page, “View size guide” and “Buy now” make very different demands on a backend. I would move the size guide closer to shoppers first. A Japan-based shopper can benefit from an app in Tokyo if the data needed for the response is available there.

## Functions, revisions and endpoints

AWS announced Lambda Web Functions on 12 October 2026. A Web Function runs an HTTP application, a revision fixes its code and configuration, and an endpoint serves requests to one or more revisions. Lambda replicates the relevant runtime artifacts from the home Region. The application’s database needs its own replication design.

![Figure 1. Routing and replication for Lambda Web Functions](../../images/3-BlogsPosted/blog-2/01-Multi-Region.png)

*Routing and replication for Lambda Web Functions. [Amazon Web Services](https://docs.aws.amazon.com/lambda/latest/dg/web-functions-endpoint-replication.html) · [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)*

HomeRegion serves in the home Region. MultiRegion has a shared hostname with latency-based routing. PerRegion gives callers separate Regional hostnames. MultiRegion routing does not use Regional health to select the destination.

![Figure 2. Production splits traffic 90/10 while staging uses one revision](../../images/3-BlogsPosted/blog-2/02-Revision.png)

*Production splits traffic 90/10 while staging uses one revision. [Amazon Web Services](https://docs.aws.amazon.com/lambda/latest/dg/web-functions-how-it-works.html) · [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)*

Revision weights select an application version. I would verify the version in each Region after deployment before rolling out a frontend that requires a new response field.

## Reads and writes

Web Functions egress network connectors are supported with HomeRegion. I would keep order writes behind an authenticated business API that can reach the private database. That API should check and reserve stock in one safe operation when two people try to buy the last item.

![Figure 3. Aurora Global Database with a primary writer and a secondary read cluster](../../images/3-BlogsPosted/blog-2/03-Aurora-Global.png)

*Aurora Global Database with a primary writer and a secondary read cluster. [Amazon Web Services](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/aurora-global-database.html) · [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)*

A nearby read replica can help with catalog queries. Aurora Global Database handles writes in the primary Region even when write forwarding is used. For a latency test I would compare the full request path, including cross-Region calls, and keep illustrative timings separate from real measurements. A shorter trip to the HTTP endpoint achieves little if every request still waits for the database across the Pacific.

## References

- [AWS Lambda announces Lambda Web Functions - AWS](https://aws.amazon.com/about-aws/whats-new/2026/10/aws-lambda-web-functions/)
- [Core concepts - AWS Lambda](https://docs.aws.amazon.com/lambda/latest/dg/web-functions-how-it-works.html)
- [Multi-Region deployment - AWS Lambda](https://docs.aws.amazon.com/lambda/latest/dg/web-functions-endpoint-replication.html)
- [Scaling behavior for Lambda Web Functions - AWS Lambda](https://docs.aws.amazon.com/lambda/latest/dg/web-functions-scaling.html)
- [How DynamoDB global tables work - Amazon DynamoDB](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/V2globaltables_HowItWorks.html)
- [Using Amazon Aurora Global Database - Amazon Aurora](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/aurora-global-database.html)
- [Configuring networking for AWS Lambda Web Functions - AWS Lambda](https://docs.aws.amazon.com/lambda/latest/dg/web-functions-networking.html)
- [AWS Lambda Pricing](https://aws.amazon.com/lambda/pricing/)
- [Exploring AWS Lambda Web Functions for building web applications | AWS Compute Blog](https://aws.amazon.com/blogs/compute/exploring-aws-lambda-web-functions-for-building-web-applications/)
