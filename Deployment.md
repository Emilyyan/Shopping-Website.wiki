### Overview
We used AWS EC2 as the back-end server to provide public access and AWS elastic beanstalk to deploy and manage web applications in the AWS cloud. AWS Elastic Beanstalk is a cloud deployment and provisioning service that automates the process of getting applications set up on AWS.

### Configuration and Deployment Process

1. Create an AWS account for all three team members
1. Create an EC2 instance on region US West (Oregon)
1. Set a security group for SSH and HTTP access
1. Create a key pair for ssh connection
1. Create a security credential for Elastic Beanstalk 
1. Set up a virtual environment using Python Virtualen to avoid configuration conflicts (dependence or versioning issues) between various projects
1. Install Elastic Beanstalk CLI (Node version)

### Command Lines

```eb init```

Initialize the current directory as an eb environment

```eb create```

Launch a new instance on EC2

```eb deploy```

Deploy the local project to remote instance

```eb open```

Open the web app 

```eb ssh```

Connect to the remote instance 

### Notices

Elastic Beanstalk uses git for version management. Commit all changes before deployment. The project will be developed under the virtual env, and hence can only work under the virtual env locally.