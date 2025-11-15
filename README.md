# Classic Load Balancer Setup and Configuration on AWS

## Introduction

This project shows how to set up and use a Classic Load Balancer (CLB) in AWS.
A CLB helps share incoming traffic across multiple EC2 instances, which improves availability, fault tolerance, and scalability of applications.
It works at both the transport layer (Layer 4) and the application layer (Layer 7), allowing it to balance traffic based on network connections or application requests.
The CLB also performs regular health checks and sends traffic only to healthy instances to ensure smooth and reliable performance.


## Requirements

Before setting up the Classic Load Balancer, ensure the following requirements are met:

AWS Account – with access to EC2 and Load Balancer services

Running EC2 Instances – at least two instances in the same VPC and region

Security Groups configured to allow:

Inbound HTTP (port 80) and/or HTTPS (port 443) traffic

Inbound SSH (port 22) access for administration (optional)

Web Server Installed (e.g., Apache or Nginx) on each EC2 instance, serving a sample page

## Steps to Setup Classic Load Balancer

### Step 1: Launch 3 EC2 Instances with User Data Script

1. Launch 3 Instance. 

![c1](./images/c1.png)

2. Write user script while launching instance. 

![c2](./images/c2.png)


3. Rename the 3 instance with different names(server-1, server-2, server-3)

![c3](./images/c3.png)

### Step 2: Create a Classic Load Balancer


1. Go to Load Balancer

![c4](./images/c4.png)

2. Choose Classic Load Balancer. 

![c5](./images/c5.png)


3. Name the Load Balancer

![c6](./images/c6.png)

4. Select all Availability Zones. 

![c7](./images/c7.png)

5. Manage Security Group 

![c8](./images/c8.png)


6. Add instances to Load Balancer

![c9](./images/c9.png)

![c10](./images/c10.png)

![c11](./images/c11.png)

7. Copy DNS command and paste it in any browser

![c12](./images/c12.png)

### Step 3: Testing the Deployment.


1. Output for Server-1 

![c13](./images/c13.png)

2. Output for Server-2 

![c14](./images/c14.png)


3. Output for Server-3 

![c15](./images/c15.png)


# Summary

This project shows how to set up a Classic Load Balancer (CLB) in AWS to share incoming traffic across multiple EC2 instances.
Three EC2 instances are launched using a user-data script so that each one runs a web server with different content.
This setup helps you test and confirm that the load balancer is correctly distributing traffic to all the instances.
