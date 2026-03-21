# docker-containerisation-project
 Containerized Application Deployment
 Overview

This project demonstrates the containerization of a multi-tier application using Docker to ensure consistent, portable, and efficient deployment across environments. The application is packaged into containers, enabling simplified dependency management and improved scalability.

 Architecture

The application follows a multi-tier architecture:

Frontend → JSP / Web Layer (Tomcat)
Backend → Spring MVC Application
Database → MySQL
Caching → Memcached
Messaging → RabbitMQ
Search → ElasticSearch

Each component is either containerized or integrated to simulate a production-like environment.

 Technologies Used
Containerization: Docker, Docker Compose
Backend: Java, Spring MVC, Spring Security, Spring Data JPA
Build Tool: Maven
Web Server: Apache Tomcat
Database: MySQL
Caching: Memcached
Messaging Queue: RabbitMQ
Search Engine: ElasticSearch
 Prerequisites

Ensure the following are installed:

Docker
Docker Compose
Java (JDK 11)
Maven 3
Git
