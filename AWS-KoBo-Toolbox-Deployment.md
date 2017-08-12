# Background
Getting up and running on AWS is a well-documented and relatively straight forward process. The general sequence follows:

1. Set up with Amazon EC2,
2. Establish an Elastic IP Address on AWS,
3. Decide on instance configuration,
4. Launch an AWS Linux instance,
5. Deploy KoBo Toolbox using kobo-docker-ripcord.

## Setting Up With Amazon EC2 
[Setting Up With Amazon EC2](http://docs.aws.amazon.com/AWSEC2/latest/UserGuide/get-set-up-for-amazon-ec2.html)

## Establish an Elastic IP Address
[Elastic IP Addresses](http://docs.aws.amazon.com/AmazonVPC/latest/UserGuide/vpc-eips.html)

## Decide on Instance Configuration
Resource estimates are provided for two cases:

For a `production system` with tens (and hundreds) of users, minimum recommended allocations are provided **in bold**. For a `demonstration system` that will provide the full KoBo functionality to a very limited number of users, _italics figures_ indicate the smallest configuration known to have run the system in the past. 
* Virtualized server:
  * **Full CPU** or more (_2 CPU cores_)
  * **4 GB RAM** or more (_2 GB RAM_)
  * **200 GB storage** space (_20 GB storage_)
  * **50 GB backup** storage (_0 GB backup_)
  * Internet connectivity
* OS: Ubuntu Xenial, v16.04 LTS
* Domain Name

[Click here](https://calculator.s3.amazonaws.com/index.html) to estimate the monthly cost of a KoBo instance. A KoBo instance needs the following at a minimum:
* An Amazon EC2 Instance
* An Amazon EBS Volume 
* An Elastic IP 

## Launch an AWS Linux Instance
[Getting Started with Amazon EC2 Linux Instances](http://docs.aws.amazon.com/AWSEC2/latest/UserGuide/EC2_GetStarted.html)

## Deploy KoBo Toolbox using kobo-docker-ripcord
[kobo-docker-ripcord](https://github.com/jpstaub/kobo-docker-ripcord)