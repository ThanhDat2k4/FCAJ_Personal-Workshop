---
title: "Week 6 Worklog"
date: 2024-01-01
weight: 1
chapter: false
pre: " <b> 1.6. </b> "
---

### Week 6 Objectives:

* Check the account and Region before working with S3.
* Learn how to organize files, serve a static website and clean up old versions.

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Monday | I reviewed CLI installation and profile selection, identified the account and ARN in sample aws sts get-caller-identity output and checked the configured Region separately. | 03/08/2026 | 03/08/2026 | [AWS CLI](https://000011.awsfcaj.com/vi/3-installcli/) · [Profiles](https://docs.aws.amazon.com/cli/latest/userguide/cli-configure-files.html) · [GetCallerIdentity](https://docs.aws.amazon.com/cli/latest/reference/sts/get-caller-identity.html) |
| Tuesday | I inspected the sample site files. I compared the root key index.html with images/logo.png and identify the prefix shared by image files. | 04/08/2026 | 04/08/2026 | [S3 upload](https://000057.awsfcaj.com/vi/2-prerequiste/2.2-uploaddata/) · [S3 object keys](https://docs.aws.amazon.com/AmazonS3/latest/userguide/object-keys.html) |
| Wednesday | I reviewed Block Public Access. I compared requests for the same image from an authorized identity and an anonymous visitor. | 05/08/2026 | 05/08/2026 | [Block Public Access](https://000057.awsfcaj.com/vi/4-blockpublicaccess/) |
| Thursday | I followed the index document setup for the website endpoint. I checked file names and case if the root URL fails to return the expected page. | 06/08/2026 | 06/08/2026 | [Website hosting](https://000057.awsfcaj.com/vi/3-staticwebsite/) · [Website endpoint](https://000057.awsfcaj.com/vi/6-testwebsite/) |
| Friday | I worked through two logo replacements followed by a deletion and checked which versions and delete markers would remain before emptying the bucket. | 07/08/2026 | 07/08/2026 | [Versioning](https://000057.awsfcaj.com/vi/8-versioning/) · [Clean up](https://000057.awsfcaj.com/vi/11-cleanup/) |

### Achievements in Week 6:

* I can verify the CLI identity before a task and use a prefix to find related images in a bucket.
* If the page loads without its logo, I check the object key and read permissions. For a versioned bucket, I also check for older versions after deletion.
