---
title: "Blog 3"
date: 2024-01-01
weight: 1
chapter: false
pre: " <b> 3.3. </b> "
---

# Database branching on Amazon Aurora PostgreSQL

[Read the original Facebook post](https://www.facebook.com/groups/awsstudygroupfcj/permalink/2372224346875857)

An renames the `discount` column to `discount_amount` in the shared test database. Minutes later, Bình opens an Excel report and gets “column discount does not exist.” They work on separate Git branches but still share a schema. This hypothetical example is where I would try database branching.

## What a branch gives the team

AWS announced Aurora PostgreSQL database branching in preview on 2 December 2026. A branch starts from the source data at creation and gives each developer a separate read/write endpoint. The creation dialog shows compute capacity and a time to live (TTL).

![Figure 1. Creating a branch and setting its capacity and TTL](../../images/3-BlogsPosted/blog-3/01-Create-Branch.png)

*Creating a branch and setting its capacity and TTL. [Amazon Web Services](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/aurora-branching-getting-started.html) · [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)*

## Copy-on-write

Each branch has its own Serverless compute. Unchanged storage pages can be shared. The following diagrams come from the Aurora Cloning documentation and illustrate the underlying copy-on-write concept.

![Figure 2. A and B initially reference the same data pages](../../images/3-BlogsPosted/blog-3/02-Chia-se-trang.png)

*A and B initially reference the same data pages. [Amazon Web Services](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/Aurora.Managing.Clone.html) · [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)*
![Figure 3. A writes its own version of page 1 while B retains the original](../../images/3-BlogsPosted/blog-3/03-A-ghi.png)

*A writes its own version of page 1 while B retains the original. [Amazon Web Services](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/Aurora.Managing.Clone.html) · [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)*
![Figure 4. B writes its own version of page 4 while pages 2 and 3 remain shared](../../images/3-BlogsPosted/blog-3/04-B-ghi.png)

*B writes its own version of page 4 while pages 2 and 3 remain shared. [Amazon Web Services](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/Aurora.Managing.Clone.html) · [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)*

A snapshot preserves a point in time for restore. A clone creates a separate cluster with shared unchanged pages and its own lifecycle. A temporary branch suits a pull request. When a Git merge completes, data edits made by hand on a database branch remain there. If An corrected 17 malformed discount values manually, the team needs a repeatable migration that handles those values.

## Testing the change in CI/CD

On each pull request I would create a branch from sanitized test data, check that the endpoint is present and differs from the source, then run the migration and the report. I would compare order counts, daily totals and individual discounts. An unknown discount and a discount of zero can share a total while meaning different things. A joint test on the merged changes is still essential because each pull request could pass independently and fail in combination. Save the results and delete the branch even if testing fails. The TTL covers interrupted cleanup.

## Limits and costs

At the announcement, the preview supported Aurora PostgreSQL 17 and later in Ohio, Frankfurt and Mumbai. A branch has a single instance and lacks Multi-AZ failover. Check the preview documentation before using it. Branching itself carries no separate fee in the announcement, though Serverless compute and changed storage can incur charges. Since branches inherit users, roles and masking policies, I would use synthetic names, addresses and phone numbers and inspect the exported spreadsheet with the test user’s permissions.

## References

- [Announcing database branching for Amazon Aurora PostgreSQL (Preview) - AWS](https://aws.amazon.com/about-aws/whats-new/2026/12/aurora-postgresql-branching-preview/)
- [How database branches work - Amazon Aurora](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/aurora-branching-how-it-works.html)
- [Branch capabilities, limitations, and quotas - Amazon Aurora](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/aurora-branching-limitations.html)
- [Cloning a volume for an Amazon Aurora DB cluster - Amazon Aurora](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/Aurora.Managing.Clone.html)
- [Getting started with database branches - Amazon Aurora](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/aurora-branching-getting-started.html)
- [Restoring from a DB cluster snapshot - Amazon Aurora](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/aurora-restore-snapshot.html)
- [Amazon Aurora Pricing](https://aws.amazon.com/rds/aurora/pricing/)
- [AWS helps agents do more with your data | AWS News Blog](https://aws.amazon.com/blogs/aws/aws-helps-agents-do-more-with-your-data/)
