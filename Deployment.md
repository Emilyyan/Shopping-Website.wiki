We used AWS EC2 as the back-end server to provide public access and AWS elastic beanstalk to deploy and manage web applications in the AWS cloud. AWS Elastic Beanstalk is a cloud deployment and provisioning service that automates the process of getting applications set up on AWS.

The configuration and deployment include:
* Create an AWS account for all three team members
* Create an EC2 instance on region US West (Oregon)
* Set a security group for SSH and HTTP access
* Create a key pair for ssh connection
* Create a security credential for Elastic Beanstalk 
* Set up a virtual environment using Python Virtualen to avoid configuration conflicts (dependence or versioning issues) between various projects
* Install Elastic Beanstalk CLI (Node version)

Command lines:
```eb init```
- initialize the current directory as an eb environment

```eb create```
- launch a new instance on EC2

```eb deploy```
- deploy the local project to remote instance

```eb open```
open the web app in browser

Elastic Beanstalk uses git for version management. Git commit before deployment. The project will be developed under the virtual env, and hence can only work under the virtual env locally.