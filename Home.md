*Hey peeps, let me know if these ideas work for you, they are my first go at it...*
* Good stuff @g-sal 

# Vision

The rapid development of secure and high-availability software by turning the delivery process into an automated utility.

# Goal

To provide a short and frequent feedback loop to GCPedia developers, which will enable the detection and remediation of problems while they are smaller, cheaper, and easier to fix.

To achieve this goal we will automate the delivery pipeline, which will:
* create and disband environments on demand;
* continuously build, integrate and deploy new code;
* automatically test for security and other compliance standards;

As a result, value will be delivered to clients in more frequent, smaller batches of work.

# Objectives

To achieve shorter development feedback loops though automated delivery, we will utilize the following technologies:
* Docker to create containers of the GCPedia application and its components
* Docker-Compose to declaratively define high-availability environments for GCPedia
* Docker-Swarm to manage a cluster of GCPedia containers
* Jenkins to automate the integration and deployment of code changes to any environment 
* /PRODUCT/ to automatically test for security standards and other compliance requirements 

# Rationale

* The only way you can be certain that application changes work and are secure is to run them in a production like environment. 
* Deploying new code is labour intensive and error prone due to the complexity of setting up environments.
* This is why most software changes are done in large batches and released in infrequent intervals (ex. twice a year)
* To achieve quality software however, developers need frequent feedback so they can correct their code before they take on new work
* These short feedback loops can be achieved if a developer can integrate, deploy and test small batches of code on demand
* This requires the automation of the delivery pipeline, one that will spin up new environments, integrate, build, test and deploy

# Additional Benefits

Automating the delivery pipeline enables a wide range of benefits that reduces waste and increases reliability:
* By using containers, Developers can be assured that all environments are consistent and up-to-date
* Environments can be hosted by any cloud service, and automatically scale when more resources are required
* Environments can be configured by developers like code
* Environments can be version controlled like code
* High-availability environments can be automatically assembled through scripts utilizing containers
* Rather than repairing servers or environments, they can be destroyed and a new ones spawned automatically
* Security reviews occur before code goes to production, are systematic, more comprehensive and more reliable
* The quality of the software improves over its life as more automated tests are added to the delivery pipeline as bugs are discovered
* The captured history of the code builds, test results, and deployments help fulfill audit requirements. 
