# High-Availability Web Architecture on AWS
**Deployed by Onuabueke Martina Chiemezuo<img width="512" height="254" alt="aws image screenshot 3" src="https://github.com/user-attachments/assets/230a1883-d929-4512-aab6-54b5f5196307" />
<img width="512" height="425" alt="aws image screenshot 2" src="https://github.com/user-attachments/assets/8caff5c2-7ef4-4f6d-a5b1-ff2c8185c540" />
<img width="512" height="285" alt="aws image screenshot" src="https://github.com/user-attachments/assets/e86648a2-eeb3-473b-b397-f1f0b4554d93" />
<img width="512" height="285" alt="aws image screenshot" src="https://github.com/user-attachments/assets/627f7926-e89d-4762-bb39-4a5cd0c30006" />
<img width="512" height="285" alt="aws image screenshot" src="https://github.com/user-attachments/assets/d8896110-5872-4262-bea2-553492c0628e" />
**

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

Medium Article
Link: https://medium.com/@chiemezuomartina/secure-automated-my-journey-building-a-high-availability-web-app-on-aws-90f53abf2503
