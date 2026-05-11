# s3-cloudfront-static-hosting

# AWS Static Website Hosting using S3 + CloudFront + Custom Domain + SSL

Deployed a production-style static website on AWS using:

- Amazon S3
- Amazon CloudFront
- AWS Certificate Manager (ACM)
- Custom Domain
- Hostinger DNS

Final Result:

```bash
https://gaurangraorane.space
```

---

# Architecture

```text
User
  ↓
Custom Domain (gaurangraorane.space)
  ↓
CloudFront CDN (HTTPS)
  ↓
S3 Static Website Hosting
```

---

# Technologies Used

| Service | Purpose |
|---|---|
| Amazon S3 | Static website hosting |
| CloudFront | CDN + HTTPS |
| ACM | SSL/TLS certificate |
| Hostinger DNS | Domain management |
| HTML/CSS | Frontend website |

---

# Step-by-Step Deployment Process

# 1. Purchased Custom Domain

Purchased domain:

```bash
gaurangraorane.space
```

---

# 2. Created S3 Bucket

Opened:

```text
AWS Console → S3 → Create Bucket
```

Bucket name:

```bash
gaurangraorane.space
```

Important:
- Bucket name should match domain name.

---

# 3. Disabled Block Public Access

Inside bucket creation settings:

Unchecked:

```text
Block all public access
```

Reason:
- Static website files must be publicly accessible.

---

# 4. Uploaded Website Files

Uploaded:
- index.html
- CSS files
- assets/images

---

# 5. Enabled Static Website Hosting

Opened:

```text
S3 → Bucket → Properties → Static Website Hosting
```

Enabled:
- Static Website Hosting

Index document:

```bash
index.html
```

AWS generated endpoint:

```bash
http://gaurangraorane.space.s3-website-**-*******.amazonaws.com
```

---

# 6. Added Bucket Policy

Added public read access policy:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "PublicReadGetObject",
      "Effect": "Allow",
      "Principal": "*",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::gaurangraorane.space/*"
    }
  ]
}
```

---

# 7. Created SSL Certificate using ACM

Opened:

```text
AWS Certificate Manager (ACM)
```

Important:
- Certificate created in:

```bash
us-east-1
```

because CloudFront only supports ACM certificates from us-east-1.

Requested certificate for:

```bash
gaurangraorane.space
*.gaurangraorane.space
```

Validation method:
- DNS Validation

---

# 8. Added ACM Validation CNAME Records

Since domain DNS was managed through Hostinger (not Route53), ACM could not automatically create records.

Manually added ACM validation CNAME records inside Hostinger DNS panel.

Waited until certificate status changed from:

```text
Pending Validation
```

to:

```text
Issued
```

---

# 9. Created CloudFront Distribution

Opened:

```text
CloudFront → Create Distribution
```

Configured:

## Origin Domain

Used S3 static website endpoint:

```bash
gaurangraorane.space.s3-website-**-*******.amazonaws.com
```

Important:
- Do NOT use:
  - https://
  - bucket ARN
  - normal S3 REST endpoint

---

## Viewer Protocol Policy

```text
Redirect HTTP to HTTPS
```

---

## Alternate Domain Names (CNAMEs)

Added:

```bash
gaurangraorane.space
www.gaurangraorane.space
```

---

## SSL Certificate

Attached ACM wildcard certificate.

---

## Default Root Object

```bash
index.html
```

---

# 10. Fixed CloudFront 504 Error

Initially received:

```text
504 ERROR
The request could not be satisfied.
```

Reason:
- CloudFront origin protocol was set to HTTPS.
- S3 static website endpoints support only HTTP.

Fix:
- Changed Origin Protocol Policy to:

```text
HTTP Only
```

After this:
- CloudFront distribution worked successfully.

---

# 11. Configured Hostinger DNS

Removed old Hostinger CDN records:

```text
gaurangraorane.space.cdn.hstgr.net
```

Added new DNS records pointing to CloudFront.

Example:

| Type | Name | Target |
|---|---|---|
| CNAME | www | d**********.cloudfront.net |
| ALIAS/CNAME | @ | d*********.cloudfront.net |

---

# 12. Final Working Deployment

Successfully deployed website with:
- HTTPS
- CDN
- Custom Domain
- SSL/TLS
- Global Content Delivery

Final URL:

```bash
https://gaurangraorane.space
```

---

# Key Learnings

This project helped understand:

- Static Website Hosting
- CDN Architecture
- DNS Routing
- SSL/TLS Certificates
- AWS ACM Validation
- CloudFront Origins
- S3 Bucket Policies
- Public vs Private Access
- HTTP vs HTTPS Origin Behavior
- Custom Domain Mapping

---

# Problems Faced & Solutions

| Problem | Solution |
|---|---|
| ACM validation pending | Added DNS CNAME manually |
| CloudFront 504 error | Changed origin protocol to HTTP only |
| Domain still showing Hostinger page | Updated DNS records to CloudFront |
| SSL issue on www | Added wildcard certificate |
| Site unreachable | Added missing root domain DNS record |

---

# Future Improvements

Possible production-grade enhancements:

- Use private S3 bucket
- Configure CloudFront Origin Access Control (OAC)
- Add AWS WAF
- Add CI/CD pipeline
- Automate deployment using Terraform
- Add monitoring using CloudWatch
- Add GitHub Actions deployment workflow

---

# Author

Gaurang Raorane

```bash
https://gaurangraorane.space
```
