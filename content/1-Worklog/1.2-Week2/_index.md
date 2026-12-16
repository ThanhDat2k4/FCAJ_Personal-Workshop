---
title: "Week 2 Worklog"
date: 2024-01-01
weight: 1
chapter: false
pre: " <b> 1.2. </b> "
---

### Week 2 Objectives:

* **[Proposed — to confirm]** Amazon S3 and object access. I wanted to understand how S3 stores files and what changes when I serve a static website from a bucket.
* My initial draft mentions the S3 static website exercise. I included it here so I can match it to the session where I worked on it.

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Session 1 | **[Proposed — to confirm]** Create a practice bucket and upload files under two prefixes. Check the object keys and Region in the console. | To confirm | To confirm | Suggested sources — [Cloud Journey: Amazon S3](https://000057.awsfcaj.com/) |
| Session 2 | **[Proposed — to confirm]** Try listing and downloading one object through the AWS CLI. Compare its path and content with the file shown in the console. | To confirm | To confirm | Suggested sources — [Cloud Journey: AWS CLI](https://000011.awsfcaj.com/) · [Cloud Journey: Amazon S3](https://000057.awsfcaj.com/) |
| Session 3 | **[Proposed — to confirm]** Review Block Public Access on a private bucket. Compare a request from the authorized identity with an anonymous request for the same sample file. | To confirm | To confirm | Suggested sources — [Cloud Journey: S3 security](https://000069.awsfcaj.com/) |
| Session 4 | **[Proposed — to confirm]** Use a separate demo bucket to explore static website hosting with an `index.html` file. Check which URL serves the page and which settings the lab requires. | To confirm | To confirm | Suggested sources — [Cloud Journey: Amazon S3](https://000057.awsfcaj.com/) |
| Session 5 | **[Proposed — to confirm]** Review the objects and settings left by the website lab. Look for a final resource check after removing the demo files and bucket. | To confirm | To confirm | Suggested sources — [Cloud Journey: Amazon S3](https://000057.awsfcaj.com/) · [Emptying an S3 bucket](https://docs.aws.amazon.com/AmazonS3/latest/userguide/empty-bucket.html) |

### Week 2 Achievements:

* **[Proposed — to confirm]** I can read an S3 object key such as `images/logo.png`, identify the `images/` prefix, and use that prefix to find related files in a listing.
* **[Proposed — to confirm]** I can explain which permissions I’d check for a private object and which settings I’d check when an S3 static website endpoint serves an `index.html` page to anonymous visitors.
* **[Proposed — to confirm]** I know what to check when wrapping up the lab. I’d verify that the demo objects are gone, then check whether the lab bucket still appears in the bucket list.
