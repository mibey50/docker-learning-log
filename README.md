# Docker & Containerization

[![Docker](https://img.shields.io/badge/Technology-Docker-2496ED?logo=docker&logoColor=white)](https://www.docker.com/)
[![Platform](https://img.shields.io/badge/Platform-AWS_EC2-FF9900?logo=amazonaws&logoColor=white)](https://aws.amazon.com/ec2/)
[![Environment](https://img.shields.io/badge/Environment-Ubuntu-E95420?logo=ubuntu&logoColor=white)](https://ubuntu.com/)
[![Focus](https://img.shields.io/badge/Focus-Containers%20%26%20Networking-2F74C0)](#learning-coverage)

A structured learning portfolio documenting my hands-on study of Docker, containerization, Linux-based infrastructure, networking, image management, and application deployment.

## Overview

This repository summarizes my Docker learning journey and the practical concepts explored during the course. The material connects container fundamentals with real-world workflows, including cloud setup, Dockerfile creation, image lifecycle management, networking, persistent storage, Docker Compose, and web application deployment.

## Learning Coverage

| Area | Topics and skills studied |
|---|---|
| **Container fundamentals** | Containerization concepts, Docker architecture, software processes, virtualization, virtual machines, and container characteristics |
| **Linux and cloud environments** | Ubuntu administration, AWS Free Tier, EC2 instance setup, SSH, and AWS Session Manager |
| **Docker basics** | Pulling, running, stopping, and inspecting containers; core Docker commands; Docker installation |
| **Image development** | Dockerfiles, build instructions, `EXPOSE`, `COPY`, image layers, tags, and build-time concepts |
| **Registries and lifecycle** | Docker Hub, image naming conventions, tagging, pushing images, runtime containers, and image lifecycle |
| **Networking** | Docker network drivers, bridge networking, network inspection, and common networking commands |
| **Data persistence** | Container storage concepts and Docker volumes |
| **Multi-container applications** | Docker Compose file structure, services, commands, configuration, and application lifecycle |
| **Deployment** | Deploying a website using Nginx inside a Docker container |

## Core Concepts

### Docker and containerization

- Understand Docker's role in packaging applications and dependencies into portable environments.
- Compare containers with virtual machines and traditional server environments.
- Explain Docker architecture, including the Docker Engine and core runtime components.
- Recognize the benefits of reproducibility, dependency isolation, portability, and version control.

### Linux and AWS

- Configure Docker on an Ubuntu EC2 instance.
- Access and manage a cloud server through SSH or AWS Session Manager.
- Apply Linux command-line workflows in a container environment.

### Images and containers

- Create custom images using Dockerfiles.
- Understand build instructions and image layers.
- Follow Docker image naming conventions.
- Tag and push images to a container registry.
- Distinguish image build-time concepts from container runtime behavior.

### Networking and storage

- Understand Docker networking modes and drivers.
- Configure and test bridge-network communication.
- Inspect Docker networks and container connectivity.
- Use Docker volumes to persist application data beyond the container lifecycle.

### Docker Compose

- Organize application services in a Compose file.
- Start, stop, inspect, and manage multi-container applications.
- Use Compose for a consistent and repeatable local or server deployment workflow.

## Practical Workflow

1. Launch and connect to an Ubuntu EC2 instance.
2. Install and configure Docker.
3. Pull or build a container image.
4. Run and inspect containers.
5. Configure networking and persistent volumes where required.
6. Define multi-container applications with Docker Compose.
7. Deploy and test an Nginx-hosted website.

## Key Docker Operations

- Pull and run images.
- Inspect, start, stop, and manage containers.
- Create Dockerfiles for custom images.
- Build, tag, and push image versions.
- Explore bridge-network behavior.
- Manage containers and persistent volumes.
- Create and run Docker Compose applications.

## Course Curriculum

### Foundations

- Introduction to Containerization and Docker
- Docker course overview and learning objectives
- Instructor background and experience
- Docker market demand and career relevance
- Reproducibility, dependencies, portability, and version control
- Physical servers, virtualization, and computing components
- Virtual machines versus containers
- Software processes and container behavior
- Docker architecture and implementation alternatives

### Cloud Setup and Docker Fundamentals

- Docker on AWS Free Tier
- Ubuntu EC2 instance setup
- EC2 access through SSH and AWS Session Manager
- Docker installation on Ubuntu
- Essential Docker commands
- Pulling, running, stopping, and inspecting containers

### Images and Registries

- Dockerfile basics and custom Docker images
- `EXPOSE` and `COPY` instructions
- Docker images and image registries
- Build-time image concepts
- Image layers and best practices
- Container runtime concepts
- Docker image naming conventions
- Image tagging and pushing
- Docker image lifecycle

### Networking and Persistent Data

- Docker networking overview
- Network modes and drivers
- Bridge network labs
- Docker networking commands
- Persistent data strategies
- Docker volume usage

### Docker Compose and Deployment

- Docker Compose introduction
- Compose file structure
- Compose commands and configuration
- Creating a Compose application
- Deploying a website with Nginx and Docker

## Technologies

- Docker
- Docker Compose
- Docker Hub and container registries
- Dockerfile
- Linux and Ubuntu
- AWS EC2
- SSH and AWS Session Manager
- Nginx
- Bridge networking
- Docker volumes

## Learning Goals

- Build reliable container-based development environments.
- Package applications and dependencies consistently.
- Deploy services using Docker and Docker Compose.
- Understand container networking and persistent storage.
- Operate Docker workloads in a Linux and AWS environment.

## Repository Purpose

This repository serves as a professional reference for the Docker and containerization concepts studied. It documents both the knowledge gained and the practical areas of focus for future labs, projects, and cloud deployments.
