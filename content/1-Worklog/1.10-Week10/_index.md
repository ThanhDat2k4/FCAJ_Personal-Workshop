---
title: "Week 10 Worklog"
date: 2024-01-01
weight: 2
chapter: false
pre: " <b> 1.10. </b> "
---

### Week 10 Objectives:

* **[Proposed — to confirm]** I wanted to understand how an application can let a browser upload one file to a private bucket.

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Session 1 | **[Proposed — to confirm]** Sketch the flow from the application that signs a URL to the browser that uploads the file. Identify why the bucket can stay private. | To confirm | To confirm | Suggested sources — [Cloud Journey: S3 security](https://000069.awsfcaj.com/) · [Amazon S3 presigned URLs](https://docs.aws.amazon.com/AmazonS3/latest/userguide/using-presigned-url.html) |
| Session 2 | **[Proposed — to confirm]** Read an upload example and identify the bucket, object key, HTTP method, and expiration. Predict which settings the client must match. | To confirm | To confirm | Suggested sources — [Uploading with a presigned URL](https://docs.aws.amazon.com/AmazonS3/latest/userguide/PresignedUrlUploadObject.html) |
| Session 3 | **[Proposed — to confirm]** Choose a sample object key and plan how to verify the upload using its prefix and object size. | To confirm | To confirm | Suggested sources — [Uploading with a presigned URL](https://docs.aws.amazon.com/AmazonS3/latest/userguide/PresignedUrlUploadObject.html) · [Cloud Journey: Amazon S3](https://000057.awsfcaj.com/) |
| Session 4 | **[Proposed — to confirm]** Compare a valid upload with one sent after expiry or with a mismatched signed header. List the inputs to check for each case. | To confirm | To confirm | Suggested sources — [Amazon S3 presigned URLs](https://docs.aws.amazon.com/AmazonS3/latest/userguide/using-presigned-url.html) · [Uploading with a presigned URL](https://docs.aws.amazon.com/AmazonS3/latest/userguide/PresignedUrlUploadObject.html) |
| Session 5 | **[Proposed — to confirm]** Review the browser CORS settings and identify what to check if a direct request works but a browser upload fails. | To confirm | To confirm | Suggested sources — [Configuring S3 CORS](https://docs.aws.amazon.com/AmazonS3/latest/userguide/ManageCorsUsing.html) · [Uploading with a presigned URL](https://docs.aws.amazon.com/AmazonS3/latest/userguide/PresignedUrlUploadObject.html) |

### Week 10 Achievements:

* **[Proposed — to confirm]** I can describe how a presigned URL is tied to an S3 operation, an object key, and an expiration time.
* **[Proposed — to confirm]** When an upload fails, I know to check the HTTP method, signed headers, expiry, and browser CORS behavior before looking for the object.
