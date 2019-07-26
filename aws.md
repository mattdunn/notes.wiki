# Intro

## General

- [Overview](https://d1.awsstatic.com/whitepapers/aws-overview.pdf)
- [Advantages of cloud computing](https://docs.aws.amazon.com/whitepapers/latest/aws-overview/six-advantages-of-cloud-computing.html)
- [Well architected framework](https://d1.awsstatic.com/whitepapers/architecture/AWS_Well-Architected_Framework.pdf)

## Other AWS Certs

- AWS Certified Security

## High Level

- Global Services
  - Regions
    - A geographic area
    - Has two or more AZs
  - Availability Zones
    - One or more data centres with redundant power, networking and connectivity in different facilities
  - Edge locations
    - For caching content e.g CloudFront (Amazons CDN)
    - Many more than regions
- Compute
- Storage
- Databases  
- Network & content delivery
  - [Virtual Private Clouds (VPC)](https://aws.amazon.com/vpc/)
- Security, Identity and Compliance

## Account Creation

- Plans
  - Basic
  - Developer
  - Business

# IAM

## Overview

- Centralised account control
- Shared access to account
- Granular permissions
- Identity federation (AD, Facebook)
- Multi-factor authentication
- Provide temporary access for users devices/services where necessary
- Password rotation policy
- Integrates with many AWS services
- Supports PCI DSS Compliance

## Concepts

- Users
- Groups
- Policies
- Roles

### Account Configuration

- Users can be given access via account-based url
  - can create alias
- Configuration is global, not region-specific
- Can require MFA on root account
- Can set password policy
- [Best practices](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html)

### Users

- Can be given only programmatic access (e.g. cli, api, sdk) via access key id and secret access key and/or console access
- Have no permissions when first created
- Can only view their credentials once at creation time, or download via spreadsheet

### Groups

- Have a type e.g. Job Function 

# Tips from others

- [My Path to Solutions Architect Associate](https://acloud.guru/forums/aws-certified-solutions-architect-associate/discussion/-KKr5HCv2bzH3EOBSUAt/my_path_to_solutions_architect)

  - https://www.qwiklabs.com/#quests

- [My take on the aws solution architect associate exam](https://ryan-yuanqing-jiang.github.io/My-take-on-the-AWS-Solution-Architect-Associate-Exam/)

- [Passed the exam (again). My thoughts](https://acloud.guru/forums/aws-certified-solutions-architect-associate/discussion/-JymxnlNfs5fzy796kEd/passed_the_exam_(again)._my_th)