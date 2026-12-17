---
title: "Week 5 Worklog"
date: 2024-01-01
weight: 1
chapter: false
pre: " <b> 1.5. </b> "
---

### Week 5 Objectives:

* **[Proposed — to confirm]** Read a file path as an S3 object key.
* Distinguish private object access from public website access.
* Account for older versions during cleanup.

### Tasks to be carried out this week:

**[Proposed — to confirm]** These tasks and sources are suggestions for checking against my schedule.

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Monday | Inspect the sample site files. Compare the root key index.html with images/logo.png and identify the prefix shared by image files. | 27/07/2026 | 27/07/2026 | [S3 upload](https://000057.awsfcaj.com/vi/2-prerequiste/2.2-uploaddata/) |
| Tuesday | Review Block Public Access. Compare requests for the same image from an authorized identity and an anonymous visitor. | 28/07/2026 | 28/07/2026 | [Block Public Access](https://000057.awsfcaj.com/vi/4-blockpublicaccess/) |
| Wednesday | Follow the index document setup for the website endpoint. Check file names and case if the root URL fails to return the expected page. | 29/07/2026 | 29/07/2026 | [Website hosting](https://000057.awsfcaj.com/vi/3-staticwebsite/) · [Website endpoint](https://000057.awsfcaj.com/vi/6-testwebsite/) |
| Thursday | Consider two uploads to the same logo key with versioning enabled. Compare restoring a previous version with managing older versions through Lifecycle rules. | 30/07/2026 | 30/07/2026 | [Versioning](https://000057.awsfcaj.com/vi/8-versioning/) · [S3 Lifecycle](https://docs.aws.amazon.com/AmazonS3/latest/userguide/object-lifecycle-mgmt.html) |
| Friday | Review the sample bucket cleanup sequence. Account for older versions, delete markers and any optional resources used in the exercise. | 31/07/2026 | 31/07/2026 | [S3 cleanup](https://000057.awsfcaj.com/vi/11-cleanup/) · [Versioning](https://000057.awsfcaj.com/vi/8-versioning/) |

### Week 5 Achievements:

* **[Proposed — to confirm]** I can list images by the images/ prefix and use the full images/logo.png key to retrieve one object.
* If the page loads without its logo, I’d check the HTML path against the S3 key and the image’s read permissions. I’d keep private files separate from the public demo.
* I know a normal delete can leave a delete marker while earlier versions continue to use storage.
