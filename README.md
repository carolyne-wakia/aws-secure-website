
# Secure Static Website on AWS — Project 1

**Live site:** https://d1gu0bay6wb6h.cloudfront.net

A secure static portfolio website built on AWS as Project 1 of a guided, hands-on AWS training plan. Built Dec 19, 2026 by Carolyne Wakia.

## Architecture

- **Amazon S3** (US East, Ohio — us-east-2): bucket `carol-wakia-portfolio` holds `index.html`. Block Public Access stays **on** — the bucket is private.
- **Amazon CloudFront**: distribution `carol-portfolio` serves the site over HTTPS. CloudFront is granted access to the private bucket; the public cannot read the bucket directly.
- **Default root object:** `index.html`, so the bare domain loads the homepage.

## Security & cost decisions

- Root/Builder ID protected with MFA (authenticator app).
- Separate IAM user (`carol-admin`) created for everyday work; no access keys created.
- **$5/month cost budget** with 85% and 100% alerts, created before building anything.
- Declined AWS WAF (~$14/month) for this learning project — HTTPS and a private bucket give the right protection at this scale without the cost.
- Stayed in the Free plan's assigned Region (us-east-2) instead of upgrading the plan to change Regions — cost safety first.

## What I learned

- Why a private bucket + CloudFront is safer than a public S3 website endpoint.
- How Default root object makes a bare domain serve `index.html`.
- How to read AWS pricing prompts and decline paid add-ons that don't fit the project.
- Creating and uploading `index.html` from a local editor when file transfer isn't available.

## Resume bullet (earned — site is live)
Built a secure static website on AWS S3 + CloudFront with HTTPS, a private bucket with CloudFront-only access, an IAM user, Root MFA, and a cost budget alert.

## Next

Project 2 of the training plan, or documenting this project on GitHub with screenshots and an architecture diagram.
