# Dockerized Web Application on AWS Custom VPC

## Project Overview

This project demonstrates how to deploy a Dockerized web application on an Amazon EC2 instance inside a custom Amazon VPC.

I created a custom AWS network environment, configured public subnet connectivity, launched an Amazon Linux 2023 EC2 instance, installed Docker, built a Docker image, and deployed a web application using an Nginx container.

## Project Objectives

- Understand AWS VPC networking.
- Create and configure a custom VPC.
- Configure public subnet connectivity.
- Configure Internet Gateway and Route Tables.
- Configure EC2 Security Groups.
- Launch an Amazon Linux EC2 instance.
- Install and configure Docker.
- Build a Docker image.
- Run a web application inside a Docker container.
- Access the application through the public IP address.

## Technologies Used

| Technology | Purpose |
|---|---|
| AWS VPC | Network isolation |
| Public Subnet | Hosts the EC2 instance |
| Internet Gateway | Internet connectivity |
| Route Table | Controls network traffic routes |
| Security Group | Controls inbound and outbound traffic |
| Amazon EC2 | Virtual server |
| Amazon Linux 2023 | Operating system |
| Docker | Containerization |
| Nginx | Web server |
| HTML | Web application |
| Git & GitHub | Version control and documentation |

## Architecture

```text
Internet
   |
Internet Gateway
   |
Custom VPC (10.0.0.0/16)
   |
Public Subnet (10.0.1.0/24)
   |
Route Table
   |
Security Group
   |
EC2 Instance
   |
Amazon Linux 2023
   |
Docker Engine
   |
Docker Container
   |
Nginx Web Server
   |
HTML Web Application
```

## AWS Configuration

### 1. VPC Configuration

- VPC Name: Cloud-Project-VPC
- CIDR Block: 10.0.0.0/16
- Region: Asia Pacific (Mumbai)

### 2. Subnet Configuration

- Subnet Name: Cloud-Public-Subnet
- CIDR Block: 10.0.1.0/24
- Auto-assign Public IPv4: Enabled

### 3. Internet Gateway

- Internet Gateway Name: Cloud-Project-IGW
- Attached to: Cloud-Project-VPC

### 4. Route Table

- Route Table Name: Cloud-Public-RT

| Destination | Target |
|---|---|
| 10.0.0.0/16 | Local |
| 0.0.0.0/0 | Internet Gateway |

### 5. Security Group

| Type | Port | Purpose |
|---|---|---|
| SSH | 22 | Secure remote access |
| HTTP | 80 | Web application access |

SSH access was restricted to a trusted source IP address. HTTP was allowed for public website access.

## EC2 Configuration

- Instance Name: Cloud-Docker-Server
- Operating System: Amazon Linux 2023
- Instance Type: [t3 micro]
- Key Pair: Cloud-Project-Key
- VPC: Cloud-Project-VPC
- Subnet: Cloud-Public-Subnet

## Docker Installation

Updated the Linux packages:

```bash
sudo dnf update -y
```

Installed Docker:

```bash
sudo dnf install docker -y
```

Started Docker:

```bash
sudo systemctl start docker
```

Enabled Docker at boot:

```bash
sudo systemctl enable docker
```

Verified Docker:

```bash
docker --version
```

## Dockerfile

```dockerfile
FROM nginx:alpine

COPY index.html /usr/share/nginx/html/index.html

EXPOSE 80
```

## Build Docker Image

```bash
docker build -t cloud-web-app:v1 .
```

## Run Docker Container

```bash
docker run -d --name cloud-web-container -p 80:80 cloud-web-app:v1
```

## Verify Container

```bash
docker ps
```

## Access the Web Application

Opened the EC2 public IPv4 address in a browser:

```text
http://15.206.123.19/
```

## Troubleshooting

| Issue | Solution |
|---|---|
| SSH connection failed | Checked Security Group SSH source IP and EC2 Instance Connect requirements |
| Website not accessible | Verified HTTP port 80 |
| Docker service inactive | Started Docker using systemctl |
| Docker image not found | Rebuilt the image |
| Container not running | Checked docker ps -a and container logs |

## Screenshots

1. VPC creation
2. Public subnet configuration
3. Internet Gateway attachment
4. Route table configuration
5. Security Group rules
6. EC2 instance running
7. Docker installation
8. Docker image creation
9. Docker container running
10. Web application in browser

## Skills Demonstrated

- AWS Networking
- Amazon VPC
- EC2 Instance Management
- Linux Administration
- Security Group Configuration
- Docker Installation
- Docker Image Building
- Container Deployment
- Application Troubleshooting
- Git and GitHub

## Future Improvements

- Add a private subnet.
- Configure an Application Load Balancer.
- Implement Auto Scaling.
- Add CloudWatch monitoring.
- Configure HTTPS using CloudFront.

## Author

Poovarasan

Aspiring Cloud Engineer

GitHub: https://github.com/poovarasananbu15-art
