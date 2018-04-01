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

# Components
## Compute
### EC2: 
1. Elastic Compute Cloud (Cloud Compute) - Virtual Machines

### EC2 Container Service: 
1. Where you run, manage/scale Docker containers

### Elastic Beanstalk: 
1. Kind of a Content store, one with NO AWS Knowledge can upload code, EC2 Instances, Load Balancers etc.
1. DevOps protocols

### Lambda: 
1. Piece of code that you upload and control its execution
1. No OS or Machines
1. Ex: Create a Lambda function to upload Image which allows to put some text and provide notifications





# Exam prep Tips
1. Core IaaS AWS Components
	1. IAM, VPC, EC2. EBS. S3. ELB. ASG
	1. RDS and DDB uses
	1. Know how to deeply implement API Gateway, Lambda, ECS, SWF, SQS, SNS, etc,
VPC, VPN, IAM, SWF, AWS Lambda to automate it, Linux Academy, Cloud Guru, FAQs, Balancing works, cloud front works, API Gateway works, Bootstrap instances, RDS, dynamoDB, EC2, Labs
