# lab-8
Lab 8: AWS Setup, IAM Management, and EC2 Deployment
📖 Overview
This lab covers the foundational steps of working with Amazon Web Services (AWS). It includes setting up a root account, managing identity through IAM, inspecting default networking infrastructure (VPC), and performing a real-world deployment of Docker and Gitea on an EC2 instance.

🎯 Objectives
Initialize an AWS account and enable specific regions (Middle East - UAE).

Implement security best practices using IAM users and groups.

Understand the default networking stack (VPC, Subnets, Route Tables).

Deploy a functional Gitea service using Docker Compose on an Amazon Linux EC2 instance.

🛠 Task List & Documentation
Task 1: Account Setup & Region Management
Signed up for an AWS account and enabled the me-central-1 (UAE) region for infrastructure deployment.

Deliverables: task1_open_signup_page.png, task1_root_signed_in.png, task1_enable_region_me-central-1.png.

Task 2: IAM User & Security Management
Created administrative and standard users to avoid using the root account for daily tasks.

Actions: Created Admin and Lab8User, configured console access, and saved credentials.

Deliverables: task2_admin_create_confirmation.png, task2_lab8user_logged_in.png, task2_summary.png.

Task 3: Inspecting VPC Resources
Explored the default Virtual Private Cloud (VPC) components in the me-central-1 region.

Components Inspected: VPC IDs, Subnets, Route Tables, and Network ACLs.

Deliverables: task3_vpcs_list.png, task3_subnets_list.png, task3_route_tables_list.png, task3_summary.png.

Task 4: EC2 Deployment & Gitea Setup
Launched an EC2 instance and used the terminal to deploy a Git service.

Process:

Launched EC2 with Amazon Linux 2023.

Connected via SSH from a local machine.

Installed Docker and Docker Compose.

Deployed Gitea using a docker-compose.yml file.

Deliverables: task4_launch_instance_config.png, task4_ssh_from_windows_to_ec2.png, task4_ec2_install_docker_compose.png, task4_gitea_web_ui_ready.png.

📦 Tech Stack
Cloud Provider: AWS (EC2, VPC, IAM)

OS: Amazon Linux 2023

Containerization: Docker, Docker Compose

Application: Gitea (Self-hosted Git service)

📝 Credentials & Security
Note: All .csv credential files and private .pem keys generated during this lab are ignored by Git via .gitignore to prevent security leaks.

🚀 How to Run Gitea
Once the EC2 instance is running and Docker is installed:

Create a docker-compose.yml.

Run sudo docker-compose up -d.

Access the UI via http://<EC2_PUBLIC_IP>:3000
