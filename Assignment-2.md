# Assignment 2

Architecture built in assignment has been improved and have been made more robust in this assignment using Message queue(RabbitMQ).

# Architecture Diagram:

![](https://github.com/airavata-courses/madrinathapa/blob/master/Assignment1/Architecture/Architecture_diagram_v2.png)

# RabbitMQ:
I have used direct exchange and each message is published with a routing key and is routed to the queue whose binding key is same as the routing key.
The RabbitMQ server is running on an instance with public IP - http://129.114.104.76:15672/

# Jenkins:
Jenkins is running on an instance with public IP - http://129.114.104.76:8080/

# Microservices:
All microservices are running on an instance with public IP - 129.114.104.54
1. Hello-world Service
   This service is pushed on Docker Hub.
   Repository: madrinathapa/microservices:greet
2. Circle Service
   This service is pushed on Docker Hub.
   Repository: madrinathapa/microservices:circle
3. Square Service
   This service is pushed on Docker Hub.
   Repository: madrinathapa/microservices:square

# API Gateway:
API Gateway is running on the same VM where RabbitMQ and Jenkins are running.
URL: http://129.114.104.76:58912

# User Interface:
User interface is running on the same VM where RabbitMQ and Jenkins are running.
URL: http://129.114.104.76:3000.

The interface has three text input fields and a button for each input.

