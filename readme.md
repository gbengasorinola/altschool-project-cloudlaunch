# CloudLaunch

CloudLaunch is a lightweight AWS-based environment designed to showcase a simple static company website and securely store internal private documents.  
This project demonstrates AWS fundamentals, including **S3**, **IAM**, and **VPC** configuration.

The web page was built using basic HTML and vanilla CSS, focusing on simplicity and clarity. S3 buckets creation, IAM user permissions, and VPC design were implemented directly through the AWS Management Console.

---

## Project Overview

The project consists of two main parts:

1. **Static Website Hosting Using S3 + IAM User with Limited Permissions**  
   - Public site bucket for static content.  
   - Private bucket for internal documents.  
   - Visible-only bucket for controlled access.  
   - IAM user with strictly limited permissions.  
   - CloudFront distribution for HTTPS and caching.  

2. **VPC Design for CloudLaunch Environment**  
   - A secure, logically separated VPC for future workloads.  
   - Includes subnets, route tables, internet gateway, and security groups.  
   - Private application and database layers with no internet access.  

---

## Prerequisites
- An AWS account
- Basic knowledge of AWS services (S3, IAM, VPC)
- AWS Management Console access
- A code editor (e.g., Visual Studio Code)

---

## TABLE OF CONTENTS
- [CloudLaunch](#cloudlaunch)
  - [Project Overview](#project-overview)
  - [Prerequisites](#prerequisites)
  - [TABLE OF CONTENTS](#table-of-contents)
  - [S3 Buckets Setup](#s3-buckets-setup)
    - [`cloudlaunch-site-bucket`](#cloudlaunch-site-bucket)
    - [`cloudlaunch-private-bucket`](#cloudlaunch-private-bucket)
    - [`cloudlaunch-visible-only-bucket`](#cloudlaunch-visible-only-bucket)
  - [IAM User \& Policies](#iam-user--policies)
    - [Creating the IAM User](#creating-the-iam-user)
  - [VPC Design](#vpc-design)
    - [Subnets](#subnets)
    - [Internet Gateway](#internet-gateway)
    - [Route Tables](#route-tables)
    - [Security Groups](#security-groups)
    - [Permission Policy for VPC Read-Only Access](#permission-policy-for-vpc-read-only-access)
  - [IAM Policy Summary](#iam-policy-summary)
    - [`cloudlaunch-s3-bucket-access-policy`](#cloudlaunch-s3-bucket-access-policy)
    - [`cloudlaunch-vpc-readonly-policy`](#cloudlaunch-vpc-readonly-policy)
  - [Key Security Principles Applied](#key-security-principles-applied)

---

## S3 Buckets Setup
After logging to the [AWS console](https://console.aws.amazon.com), I navigated to S3 under Services and created the following buckets under the AWS region eu-west-2:

### `cloudlaunch-site-bucket`
Here are the configuration details for this Bucket:
  - Name: `cloudlaunch-site-bucket`
  - Object Ownership: ACL disabled
  - Block Public Access settings: All public access blocked (unchecked)
  - Bucket Versioning: Disabled
  - Default encryption: Server-side encryption with Amazon S3-managed keys (SSE-S3)
  - Bucket key: Enable 

**Static Website Hosting**

After creating the bucket, I navigated to the Properties tab, scrolled and took the following actions under Static website hosting:
  - Enabled static website hosting
  - Hosting type: Host a static website
  - Index document: index.html

**Upload Web Files**

Having created a website using `HTML` and `CSS`, I uploaded the files to the bucket under the `Objects` tab.

**Make Bucket Publicly Accessible**

To make the website publicly accessible, I navigated to the Permissions tab and edited the Bucket Policy to include the following policy:

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {   
            "Sid": "PublicReadForWebsite",
            "Effect": "Allow",
            "Principal": "*",
            "Action": "s3:GetObject",
            "Resource": "arn:aws:s3:::cloudlaunch-site-bucket/*"
        }
    ]
}
```

**CloudFront Distribution**

To ensure secure access to the website and global caching, I created a `CloudFront` distribution for the S3 bucket. Under AWS services, I navigated to CloudFront and created a new distribution with the following settings:
  - Distribution name: `cloudlaunch-site-bucket-distribution`
  - Distribution type: Single website or app
  - Origin type: Amazon S3
  - Origin Domain: `cloudlaunch-site-bucket.s3-website.eu-west-2.amazonaws.com`
  - Website Application Firewall (WAF): Do not enable security protections

Having created the distribution, I made changes to its Settings and set Default root object to `index.html`. I then copied the Domain name of the distribution to access the website.
- Distribution Domain: `d3uf9r6wisoqi3.cloudfront.net`

### `cloudlaunch-private-bucket` 
Here are the configuration details for this Bucket:
  - Name: `cloudlaunch-private-bucket`
  - Object Ownership: ACL disabled
  - Block Public Access settings: All public access blocked (checked)
  - Bucket Versioning: Disabled
  - Default encryption: Server-side encryption with Amazon S3-managed keys (SSE-S3)
  - Bucket key: Enable

### `cloudlaunch-visible-only-bucket`
Here are the configuration details for this Bucket:
  - Name: `cloudlaunch-visible-only-bucket`
  - Object Ownership: ACL disabled
  - Block Public Access settings: All public access blocked (checked)
  - Bucket Versioning: Disabled
  - Default encryption: Server-side encryption with Amazon S3-managed keys (SSE-S3)
  - Bucket key: Enable

---

## IAM User & Policies
Under AWS services, I navigated to the IAM dashboard. I clicked on Policies on the left sidebar and created a policy to manage access to the CloudLaunch S3 buckets.
The policy is set up to:
- Provide public read on site bucket.  
- Read/write on private bucket.  
- List-only on visible-only bucket.  
- Prevent the IAM user from making any deletion.

Here is the JSON for the policy:

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "AllowListingAllBuckets",
            "Effect": "Allow",
            "Action": "s3:ListAllMyBuckets",
            "Resource": "*"
        },
        {
            "Sid": "ListSpecificBuckets",
            "Effect": "Allow",
            "Action": "s3:ListBucket",
            "Resource": [
                "arn:aws:s3:::cloudlaunch-private-bucket",
                "arn:aws:s3:::cloudlaunch-visible-only-bucket",
                "arn:aws:s3:::cloudlaunch-site-bucket"
            ]
        },
        {
            "Sid": "ReadSiteBucketObjects",
            "Effect": "Allow",
            "Action": "s3:GetObject",
            "Resource": "arn:aws:s3:::cloudlaunch-site-bucket/*"
        },
        {
            "Sid": "ReadWritePrivateBucketObjects",
            "Effect": "Allow",
            "Action": [
                "s3:GetObject",
                "s3:PutObject"
            ],
            "Resource": "arn:aws:s3:::cloudlaunch-private-bucket/*"
        },
        {
            "Sid": "DenyDeleteObjects",
            "Effect": "Deny",
            "Action": "s3:DeleteObject",
            "Resource": [
                "arn:aws:s3:::cloudlaunch-private-bucket/*",
                "arn:aws:s3:::cloudlaunch-visible-only-bucket/*",
                "arn:aws:s3:::cloudlaunch-site-bucket/*"
            ]
        }
    ]
}
```
I named the policy `cloudlaunch-s3-bucket-access-policy` and provided a description, and then created it.

### Creating the IAM User

Next, I navigated to Users on the left sidebar and created a new user with the following settings:
- User name: `cloudlaunch-user`
- Provide user access to AWS Management Console: checked
- Permission options: Attach policies directly
- Attached the previously created policy `cloudlaunch-s3-bucket-access-policy`

---

## VPC Design
I navigated to AWS services and opened the VPC dashboard to create a new VPC for the CloudLaunch environment. Here are the VPC settings:
- Name: `cloudlaunch-vpc`
- IPv4 CIDR block: IPv4 manual input
- IPv4 CIDR: `10.0.0.0/16`

### Subnets

I created three subnets within the VPC:

**1. Public Subnet** `(Intended for load balancers or future public-facing services)`

Here are the configuration details for this Subnet:
  - VPC ID: `cloudlaunch-vpc`
  - Name: `cloudlaunch-public-subnet`
  - Availability Zone: No preference
  - IPv4 VPC CIDR block: `10.0.0.0/16`
  - IPv4 Subnet CIDR block: `10.0.1.0/24`

**2. App Subnet:** `(Intended for app servers (private))`

Here are the configuration details for this Subnet:
  - VPC ID: `cloudlaunch-vpc`
  - Name: `cloudlaunch-app-subnet`
  - Availability Zone: No preference
  - IPv4 VPC CIDR block: `10.0.0.0/16`
  - IPv4 Subnet CIDR block: `10.0.2.0/24`

**3. DB Subnet:** `(Intended for RDS-like services (private))`  

Here are the configuration details for this Subnet:
  - VPC ID: `cloudlaunch-vpc`
  - Name: `cloudlaunch-db-subnet`
  - Availability Zone: No preference
  - IPv4 VPC CIDR block: `10.0.0.0/16`
  - IPv4 Subnet CIDR block: `10.0.3.0/28`

### Internet Gateway

I created an Internet Gateway within the VPC to allow internet access for the public subnet:
- Name: `cloudlaunch-igw`
- Attached to VPC: `cloudlaunch-vpc`

### Route Tables
I created three route tables for the VPC:

**1. Public Route Table:**  
Here are the configuration details for this Route Table:
  - Name: `cloudlaunch-public-rt`
  - VPC: `cloudlaunch-vpc`

Having created the route table, I added a route to allow internet access:
  - Destination: `0.0.0.0/0`
  - Target: Internet Gateway (`cloudlaunch-igw`)

Under the Subnet Associations tab for the Public Route Table, I clicked Edit subnet associations for Explicit subnet associations and selected the Public Subnet (`cloudlaunch-public-subnet`).

**2. App Route Table:**  
Here are the configuration details for this Route Table:
  - Name: `cloudlaunch-app-rt`
  - VPC: `cloudlaunch-vpc`
  - No routes to internet, fully private.

Under the Subnet Associations tab for the App Route Table, I clicked Edit subnet associations for Explicit subnet associations and selected the App Subnet (`cloudlaunch-app-subnet`).

**3. DB Route Table:**  
Here are the configuration details for this Route Table:
  - Name: `cloudlaunch-db-rt`
  - VPC: `cloudlaunch-vpc`
  - No routes to internet, fully private.

Under the Subnet Associations tab for the DB Route Table, I clicked Edit subnet associations for Explicit subnet associations and selected the DB Subnet (`cloudlaunch-db-subnet`).

### Security Groups
Under Security Groups section of the VPC dashboard, I created two security groups for the VPC:

**1. App Security Group:**
Here are the configuration details for this Security Group:
  - Security group name: `cloudlaunch-app-sg`
  - Description: Allows HTTP (port 80) access within cloudlaunch-vpc only
  - VPC: `cloudlaunch-vpc`

I set the Inbound rules as follows:
  - Type: HTTP
  - Protocol: TCP
  - Port Range: 80
  - Source: Custom `10.0.0.0./16`
  - Description: This allows load balancers or other resources in the VPC to talk to the app servers.
  
**2. DB Security Group:**
Here are the configuration details for this Security Group:
  - Security group name: `cloudlaunch-db-sg`
  - Description: Allows MySQL (port 3306) access from app subnet only.
  - VPC: `cloudlaunch-vpc`

I set the Inbound rules as follows:
  - Type: MySQL/Aurora
  - Protocol: TCP
  - Port Range: 3306
  - Source: Custom `10.0.2.0/24`
  - Description: This allows app servers in the app subnet to talk to the database servers.

### Permission Policy for VPC Read-Only Access
To allow the IAM user to view the VPC resources without making any changes, I created another IAM policy with the following JSON:
```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "ReadOnlyVPC",
            "Effect": "Allow",
            "Action": [
                "ec2:DescribeVpcs",
                "ec2:DescribeSubnets",
                "ec2:DescribeRouteTables",
                "ec2:DescribeInternetGateways",
                "ec2:DescribeSecurityGroups"
            ],
            "Resource": "*"
        }
    ]
}
```
I named the policy `cloudlaunch-vpc-readonly-policy` and provided a description, and then created it. I then attached this policy to the previously created IAM user `cloudlaunch-user`.

---

## IAM Policy Summary

### `cloudlaunch-s3-bucket-access-policy`
Grants controlled access to CloudLaunch S3 buckets:
- Public read on site bucket.  
- Read/write (no delete) on private bucket.  
- List-only on visible-only bucket.  

### `cloudlaunch-vpc-readonly-policy`
Provides read-only access to VPC resources:
- View VPC, subnets, route tables, IGW, and security groups.  

---

## Key Security Principles Applied
- Principle of least privilege (IAM user restricted).  
- Separation of concerns (different subnets for app and DB).  
- Private subnets have no internet access.  
- CloudFront provides HTTPS for site delivery.  