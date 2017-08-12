# AWS Deployment

## Purpose
Amazon Web Services (AWS) allows for off-site deployment of KoBo Toolbox. For the purposes of the discussion to follow, off-site means that the hardware associated with deployment is not physically co-located at the authority controlling the instance. Access to the KoBo Toolbox server for configuration and maintenance is via remote connection with applications like [PuTTY](http://www.putty.org/).

## AWS EC2 Description
Amazon Elastic Compute Cloud (Amazon EC2) is a web service that provides secure, resizable compute capacity in the cloud. It is designed to make web-scale cloud computing easier for developers.

Amazon EC2’s simple web service interface allows you to obtain and configure capacity with minimal friction. It provides you with complete control of your computing resources and lets you run on Amazon’s proven computing environment. Amazon EC2 reduces the time required to obtain and boot new server instances to minutes, allowing you to quickly scale capacity, both up and down, as your computing requirements change. Amazon EC2 changes the economics of computing by allowing you to pay only for capacity that you actually use. Amazon EC2 provides developers the tools to build failure resilient applications and isolate them from common failure scenarios. 

[Click here](https://www.youtube.com/watch?v=N89AffsxS-g) for a nice AWS overview video.

## Getting Started
[**Click here**](https://github.com/jpstaub/kobo-docker-ripcord/wiki/AWS-KoBo-Toolbox-Deployment) to get started on deploying KoBo Toolbox to AWS.

## FAQ
**FAQ1**: Does AWS cost money?

  **A1**: Yes. AWS costs money. 

**FAQ2**: Why use AWS if it costs money?

  **A2:** AWS helps to abstract away many of the network and hardware related difficulties that hold back agencies
          that wish to deploy KoBo Toolbox. 

**FAQ3**: What are some of the network and hardware related difficulties that AWS helps to abstract away?

  **A3**: Network related difficulties include things like: loop back prevention, dynamic public IP address, etc.
          Hardware related difficulties include dedicated server equipment, hypervisor choice in virtualized
          infrastructures, etc.

**FAQ4**: What is the difference in time to deploy between an on-site instance and an off-site instance with a service
          like AWS?

  **A4**: For dedicated and knowledgeable IT professionals with all required resources and permissions at their
          disposal there is no difference in time to deploy. In fact, AWS would probably take longer assuming the IT
          professional is not already familiar with AWS. For everyone else, deploying to AWS will save days, weeks,
          and even months for novices in the categories of networking and virtualization. 

**FAQ5**: Why is time to deploy KoBo to AWS much shorter for non-IT professionals?

  **A5**: AWS abstracts away the network and hardware related difficulties that must be overcome before a successful
          deployment of KoBo Toolbox is made. **It also makes it easier for others to support the deployment because
          the hardware and network layers follow AWS standards**. This leads to consistency and predictability.