<<<<<<< HEAD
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
=======
# Prerequisites
#
- JDK 11 
- Maven 3 
- MySQL 8

# Technologies 
- Spring MVC
- Spring Security
- Spring Data JPA
- Maven
- JSP
- Tomcat
- MySQL
- Memcached
- Rabbitmq
- ElasticSearch
# Database
Here,we used Mysql DB 
sql dump file:
- /src/main/resources/db_backup.sql
- db_backup.sql file is a mysql dump file.we have to import this dump to mysql db server
- > mysql -u <user_name> -p accounts < db_backup.sql


>>>>>>> 7e45f69 (initial commit)
