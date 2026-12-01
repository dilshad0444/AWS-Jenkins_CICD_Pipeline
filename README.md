🚀 End-to-End CI/CD Pipeline Using AWS, Jenkins, Docker & Terraform

📌 Project Overview

This project demonstrates the implementation of an end-to-end DevOps CI/CD workflow using Jenkins, Docker, Terraform, and Amazon Web Services (AWS).

The primary objective is to automate infrastructure provisioning using Terraform, containerize a Python Flask application using Docker, and integrate Jenkins to orchestrate the build and infrastructure deployment workflow.

The project demonstrates practical implementation of Infrastructure as Code (IaC), CI/CD automation, containerization, and cloud infrastructure management.

🏗️ Architecture

The project follows this workflow:

Developer → GitHub → Jenkins → Terraform → AWS Infrastructure → Docker → Application Deployment

🛠️ Technologies Used

Technology	Purpose
AWS	Cloud infrastructure
Terraform	Infrastructure provisioning
Jenkins	CI/CD automation
Docker	Application containerization
Python Flask	Web application
Git	Version control
GitHub	Source code management
Linux	Server management

☁️ AWS Services & Infrastructure

The infrastructure is provisioned using Terraform.

The project includes:

* VPC – Custom virtual private cloud.
* Public Subnets – Network infrastructure for public-facing resources.
* Private Subnets – Separate private network segments.
* Internet Gateway – Internet connectivity for public resources.
* Route Tables – Network traffic routing.
* Security Groups – Instance-level network access control.
* EC2 – Virtual server instances.
* Application Load Balancer – Distributes incoming application traffic.
* Target Groups – Registers application instances.
* Launch Template – Defines EC2 launch configurations.
* Auto Scaling Group – Manages EC2 instance capacity.

⚙️ CI/CD Pipeline Workflow

1. Source Code Management

Application source code and configuration files are maintained in GitHub.

2. Jenkins Integration

Jenkins executes the pipeline defined in the Jenkinsfile.

3. Terraform Initialization

Initializes Terraform and downloads the required AWS provider.

4. Terraform Validation

Validates the Terraform configuration.

5. Terraform Plan

Generates an execution plan to identify infrastructure changes.

6. Terraform Apply

Requires manual approval before provisioning AWS infrastructure.

7. Application Build

Prepares the Flask application for containerization.

8. Docker Build

Builds a Docker image for the Flask application.

9. Application Deployment

The EC2 instance bootstrap configuration installs Docker and pulls the application image from Docker Hub.

🐳 Docker Implementation

The Python Flask application is containerized using a Dockerfile.

Build the Docker image:

docker build -t devops-flask-app .

Run the Docker container:

docker run -d -p 5000:5000 --name devops-flask-container devops-flask-app

Check running containers:

docker ps

🧪 Application Testing

Access the Flask application:

http://localhost:5000

Health check endpoint:

http://localhost:5000/health

Expected health check response:

{
  "status": "healthy"
}

📂 Project Structure

AWS-Jenkins_CICD_Pipeline/
│
├── Terraform/
│   ├── main.tf
│   ├── variables.tf
│   └── output.tf
│
├── app.py
├── Dockerfile
├── Jenkinsfile
├── requirements.txt
├── .gitignore
└── README.md

🎯 Key Learnings

* Implementing Infrastructure as Code using Terraform.
* Provisioning AWS infrastructure.
* Configuring Jenkins pipelines.
* Containerizing applications using Docker.
* Integrating GitHub with Jenkins.
* Understanding CI/CD workflows.
* Deploying containerized applications on AWS.
* Working with AWS networking and load balancing.

📸 Project Screenshots

Jenkins Pipeline

AWS Infrastructure

Application Deployment

👨‍💻 Conclusion

This project provided practical experience in implementing DevOps practices by integrating Jenkins, Terraform, Docker, GitHub, and AWS.

It demonstrates how infrastructure provisioning and application containerization can be incorporated into an automated software delivery workflow.

The project strengthened my understanding of cloud infrastructure, Infrastructure as Code, CI/CD automation, and containerization.

⸻

Project Name: End-to-End CI/CD Pipeline Using AWS, Jenkins, Docker & Terraform

Repository: https://github.com/dilshad0444/AWS-Jenkins_CICD_Pipeline
