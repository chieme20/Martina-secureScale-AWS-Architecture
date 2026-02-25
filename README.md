# High-Availability Web Architecture on AWS
**Deployed by Odo Kingsley Uchenna**

## Project Overview
This project demonstrates a secure, automated cloud infrastructure. I deployed a fleet of web servers into a private subnet, protected by a Bastion host and served to the public via an Application Load Balancer.

## Architecture Features
* **VPC Networking:** Custom VPC with Public/Private subnets across multiple Availability Zones.
* **Security:** Bastion Host architecture with SSH Agent Forwarding (no private keys stored on the cloud).
* **Automation:** Ansible Playbooks used for zero-touch Nginx configuration.
* **Load Balancing:** AWS ALB for high availability and traffic distribution.

## Tech Stack
* **Cloud:** AWS (EC2, VPC, ALB, NAT Gateway)
* **Automation:** Ansible
* **Web Server:** Nginx
* **OS:** Ubuntu 24.04 LTS