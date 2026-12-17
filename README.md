# AWS S3 Website Hosting
## Project Overview
This project demonstrates how to host a static website using Amazon S3
## Technologies Used
- Amazon Web Services (AWS)
- Amazon S3
- HTML
- GitHub
## What I Did
1. Created an S3 bucket
2. Uploaded an HTML Website
3. Enabled static website hosting
4. Configured a bucket policy to allow public read access
5. Tested the website using its S3 website endpoint
## Live Website
[View my
Website](http:/sirius122-first-website-2026.s3-website.eu-north-1.amazonaws.com)
## AWS Region
Europe (stockholm) - 'eu-north-1'
## Author 
Sirius122
## Security Notes
- The bucket policy gives public read access only (s3:GetObject), so visitors can view the site but cannot upload, edit or delete files.
- Public read access is needed because this is a public website.
- The S3 website endpoint uses HTTP, not HTTPS.

## Bucket Policy
This policy allows anyone to read (download) files from the bucket, and nothing else:
```json
{
"Version": "2012-10-17",
"Statement": [
{
"Sid": "PublicReadGetObject",
"Effect": "Allow",
"Principal": "*",
"Action": "s3:GetObject",
"Resource":"arn:aws:s3:::sirius122-first-website-2026/*"
}
]
}
```
## Lessons Learned
- An IAM policy says what a user or role can do. A bucket policy is attached to the bucket and says who can access it.
-  Public read access should be limited to s3:GetObject only (least privilege).
-  The S3 website endpoint only supports HTTP. HTTPS would need Cloudfront, which I plan to learn next.
