# Highly Available Web Application on AWS

## Project Overview

This project demonstrates the deployment of a highly available web application on AWS using multiple Amazon Linux EC2 instances, an Application Load Balancer (ALB), and an Auto Scaling Group (ASG). The setup distributes incoming traffic 
across multiple servers to ensure fault tolerance, scalability, and improved availability.

## Features

* Multiple Amazon Linux EC2 instances
* Apache HTTP Server configuration
* Application Load Balancer (ALB)
* Auto Scaling Group (ASG)
* Security Groups for controlled access
* Health checks and traffic distribution
* High availability across multiple Availability Zones

## Technologies Used

* AWS EC2
* Application Load Balancer (ALB)
* Auto Scaling Group (ASG)
* Amazon Linux
* Apache HTTP Server
* Security Groups
* CloudWatch
* VPC

## Architecture

Client → Application Load Balancer → Multiple EC2 Instances

## Steps Performed

1. Launched EC2 instances in different Availability Zones.
2. Installed and configured Apache web server.
3. Created custom HTML pages for each server.
4. Configured Security Groups.
5. Created a Target Group and registered instances.
6. Created an Application Load Balancer.
7. Verified traffic distribution between instances.
8. Configured Auto Scaling Group for scalability.

## Outcome

Successfully deployed a fault-tolerant and scalable web application on AWS. The load balancer distributes traffic among 
multiple EC2 instances, ensuring continuous availability even if one instance becomes unavailable.
