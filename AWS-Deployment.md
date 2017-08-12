Amazon Web Services (AWS) allows for off-site deployment of KoBo Toolbox. For the purposes of the discussion to follow, off-site means that the hardware associated with deployment is not physically co-located at the authority controlling the instance. Access to the deployment is via remote connection with applications like [PuTTY](http://www.putty.org/). 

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
          deployment of KoBo Toolbox is made. 

[**Click here**]() to get started on deploying KoBo Toolbox to AWS.

[**Click here**](https://github.com/jpstaub/kobo-docker-ripcord) to get started on deploying KoBo Toolbox to on-site hardware.  