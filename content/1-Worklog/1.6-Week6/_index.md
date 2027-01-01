---
title: "Week 6 Worklog"
date: 2026-11-02
weight: 6
chapter: false
pre: " <b> 1.6. </b> "
---

### Week 6 Objectives:

* Serve S3 content through CloudFront and restrict access to the origin.
* Decide when to invalidate cached content after a file update.

### Tasks to be carried out this week:
| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 2 | - Prepare HTML, CSS and asset paths in S3. | 11/02/2026 | 11/02/2026 | <https://000057.awsfcaj.com/> |
| 3 | - Create a CloudFront distribution. <br> - Set the S3 origin and default root object. | 11/03/2026 | 11/03/2026 | <https://000094.awsfcaj.com/><br>[AWS diagram](https://aws.amazon.com/blogs/networking-and-content-delivery/host-single-page-applications-spa-with-tiered-ttls-on-cloudfront-and-s3/) |
| 4 | - Grant CloudFront access to S3 using Origin Access Control and a bucket policy. | 11/04/2026 | 11/04/2026 | <https://000094.awsfcaj.com/><br><https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/private-content-restricting-access-to-s3.html> |
| 5 | - Review ACLs and S3 Block Public Access settings. | 11/05/2026 | 11/05/2026 | <https://000069.awsfcaj.com/> |
| 6 | - Compare S3 Versioning with CloudFront cache lifetime and invalidation. | 11/06/2026 | 11/06/2026 | <https://000094.awsfcaj.com/><br><https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/Invalidation.html> |

### Week 6 Achievements:

* I learned to restrict S3 access to CloudFront and refresh individual files when their contents change.
* **CloudFront cache** – CloudFront serves a fresh cached copy from an edge location. On a cache miss, CloudFront retrieves the content from the origin.
* **Origin Access Control (OAC)** – CloudFront can sign requests to S3. A bucket policy grants the distribution read access to private objects. OAC works with an S3 bucket endpoint. Website endpoints do not support it.
* **Versioning and invalidation** – S3 Versioning retains older object versions for recovery. A CloudFront invalidation removes cached copies of a path before they expire.
* **Example – Updating a logo** <br> When a new logo replaces the old one at the same S3 key, invalidate just the logo’s path. CloudFront can then fetch the updated image on the next request.

![The browser and CloudFront edge location cache files retrieved from an S3 bucket.](../../images/1-Worklog/cloudfront-s3.png)
