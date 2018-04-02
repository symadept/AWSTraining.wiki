# Resources
1. Well-Architected Framework Whitepapaer: http://bit.ly/1VH5DNs 
1. AWS Best Cloud Practices: http://bit.ly/2ziWJWp
1. Guru of the Week on FB Page /acloudguru

# Concepts & Components 
## Introduction:
![AWS Platform Services](https://github.com/symadept/AWSTraining/blob/develop/Resources/images/Concepts%26Components_AWS_Platfrom.png)

![AWS Platform Services - Subcomponents](https://github.com/symadept/AWSTraining/blob/develop/Resources/images/Concepts%26Components_AWS_ServicePortal.png)

## Region, Availability Zone (AZ) and Edge Locations
### Region vs AZ
![Region & AZ](https://github.com/symadept/AWSTraining/blob/develop/Resources/images/Region_AZ.png)
1. Region is the Physical Geographical area whereas AZ is a Data Center.
1. Region may contain 2/more AZs.
1. AZ One/More DC with Redundant Power, Networking and Connectivity, Housed in separate facilities.

### Edge Location
1. Endpoint for AWS used for Caching content
1. Consists of Cloudfront, Amazon's CDN
1. The very first user would see latency and successive users from there would start seeing MINIMAL latency
1. 96 Edge locations currently

### Doubts
1. Can Edge Location be an AZ or Region?

# AWS Components
## Compute
### EC2: 
1. Elastic Compute Cloud (Cloud Computing) - Virtual Machines

### EC2 Container Service: 
1. Where you run, manage/scale Docker containers

### Elastic Beanstalk: 
1. Kind of a Content store, one with NO AWS Knowledge can upload code, EC2 Instances, Load Balancers etc.
1. DevOps protocols

### Lambda: 
1. Piece of code that you upload and control its execution
1. No OS or Machines
1. Ex: Create a Lambda function to upload Image which allows to put some text and provide notifications

### Lightsail (No Knowledge of AWS required)
1. Amazon VPS (Virtual Private Service)
1. Management console allowing RDP to Windows/Linux Machines to manage the EC2 Instances

### Batch (Not important for Exam)
1. Batch computing in cloud

## Storage
### S3 (Simple Storage Service) :
1. Buckets of the code

### EFS (Elastic File Storage)
1. Cloud based Network storage of the Files onto Multiple VMs

### Glacier 
1. Cheapest Amazon Archive that can be used to archive trivial data for years

### Snowball
1. Terabytes of data stored onto the Disk physically instead of transferring via Broadband
1. This data is then transferred to various DCs for access

### Storage Gateway
1. VMs that you install at Headoffice
1. 4 different types of Storage

## Databases
### RDS (Relational Database Service)
1. MySQL, Oracle any RDBMS
1. Amazon has Aurora

### DynamoDB 
1. Non RDBs

### ElasticCache
1. Just caching service, like top 10 items are cached for warmup

### Red Shift
1. Built with Datawarehousing

## Migration
### AWS Migration Hub
1. Tracking service, tracks other services 

### Application Discovery Service
1. Tracking applications and its dependencies

### Database Migration Service
1. Migrate onpremise Database into AWS cloud
1. Helps to visualize the migrations as we do them

### Server Migration Service
1. Migrating Physical service into AWS Cloud

### Snowball
1. Migrating Terabytes of data manually moving to AWS

## Networking & Content Delivery
### VPC - Amazon Virtual Private Cloud (Virtual Data Centers)
1. Configure File Vaults, AZs, Network side of things like ACOs, Routing tables
1. Very important for the Exam

### CloudFront - Amazon Content Delivery Network (CDN)
1. Media files are accessed from Edge Locations

### Route53 - Amazon DNS Service

### API Gateway
1. Creating own services

### Direct Connect
1. Direct connection from Head office to Amazon VPC

## Developer Tools

### CodeStar - Code colloboration like Confluence with CI & CD

### CodeCommit - Source Control

### CodeBuild - Build system and produces Software packages ready to be deployed

### CodeDeploy - Deployment service - Apps deployment via EC2, Lambda

### CodePipeline - CD service with automated scripts to Deploy apps

### X-Ray - Debug/Inspect the application and troubleshoot performance bottlenecks

### Cloud9 - IDE









# Exam prep Tips
1. Core IaaS AWS Components
	1. IAM, VPC, EC2. EBS. S3. ELB. ASG
	1. RDS and DDB uses
	1. Know how to deeply implement API Gateway, Lambda, ECS, SWF, SQS, SNS, etc,
VPC, VPN, IAM, SWF, AWS Lambda to automate it, Linux Academy, Cloud Guru, FAQs, Balancing works, cloud front works, API Gateway works, Bootstrap instances, RDS, dynamoDB, EC2, Labs
1. http://mistwire.com/2016/05/aws-certified-solutions-architect-associate-study-notes/
1. [7 Tips to Pass AWS-CSA](https://www.cloudassessments.com/blog/7-tips-to-pass-aws-certification-exam-the-weeks-before/)
1. [Jayendra's Blog](http://jayendrapatil.com/)
1. http://jimhough.com/writing/aws-certification-preparation/

