# Secure Static Website on AWS

**Completed:** December 2026 | **Author:** Emmanuel Nicolas

A hands-on cloud portfolio project demonstrating how to deliver a static website publicly over HTTPS while keeping its Amazon S3 storage private.

[View the deployed website](https://d3b49ngeqvz5i0.cloudfront.net/index.html)

## Architecture

```mermaid
flowchart LR
    U["Browser"] -->|HTTPS request| C["Amazon CloudFront"]
    C -->|OAC-signed origin request on cache miss| S["Private Amazon S3 bucket"]
    S -->|HTML object| C
    C -->|Website response| U
    U -. Direct S3 request denied .-> S
```

CloudFront is the public entry point. On a cache miss, it retrieves the HTML object from the private S3 origin using Origin Access Control (OAC). Visitors do not need direct permission to access the bucket.

## AWS services and configuration

| Component | Configuration |
| --- | --- |
| Amazon S3 | Private bucket in US East (N. Virginia), us-east-1 |
| S3 public access | All four Block Public Access settings enabled |
| Object ownership | Bucket owner enforced; ACLs disabled |
| Encryption at rest | Amazon S3-managed keys (SSE-S3) |
| Amazon CloudFront | Distribution with S3 origin and OAC |
| Default root object | index.html |
| Website endpoint | CloudFront-provided HTTPS domain; no public S3 website endpoint |

## How I built the website

1. Created a simple HTML home page (`index.html`) with a title, heading, and description of my AWS portfolio.
2. Created an S3 bucket with public access blocked and uploaded the HTML file.
3. Configured a CloudFront distribution using the S3 bucket as its origin.
4. Attached OAC and configured the bucket policy to authorize CloudFront rather than anonymous public access.
5. Set the default root object to `index.html` so the distribution can serve the home page without an explicit file path.
6. Tested the CloudFront URL and the direct S3 object URL to verify the access boundary.

## Validation and evidence

Tests performed on December 22, 2026:

| Test | Observed result |
| --- | --- |
| CloudFront URL ending in /index.html | Website displayed successfully |
| CloudFront root URL after setting the default root object | Website displayed successfully |
| Direct S3 object URL in a browser | Access Denied, as intended |

**CloudFront delivery**

![Website served successfully through CloudFront](S3_CloudFront_Working.png)

**Private S3 origin**

![Direct S3 object URL returns Access Denied](S3_AccessDenied.png)

## Troubleshooting lesson

An Access Denied response from a direct S3 request is expected in this design. If CloudFront cannot serve the website, I would check the origin configuration, the OAC association, the bucket policy, the object key and default root object before changing permissions. I would also check whether CloudFront has cached an earlier response. Making the bucket public would defeat the security goal.

## Repository contents

- [index.html](index.html): Static website source.
- [S3_CloudFront_Working.png](S3_CloudFront_Working.png): Successful delivery evidence.
- [S3_AccessDenied.png](S3_AccessDenied.png): Private origin verification.

## Skills demonstrated

Static content deployment, AWS console navigation, S3 access controls, encryption at rest, CloudFront origin configuration, least-privilege access, HTTPS delivery, and functional validation.

Future enhancements could include a custom domain, monitoring and cost alerts; those are not part of the completed configuration documented here.
