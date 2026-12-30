# AWS Architecture Documentation

# AWS Architecture Design

## 1. Project Overview

This document describes the proposed cloud architecture for an AI-powered, highly available e-commerce web application hosted on Amazon Web Services (AWS).

The architecture is designed to support reliable application hosting, secure data storage, scalability, and AI-powered customer assistance.

## 2. Architecture Objectives

The proposed architecture aims to:

- Provide high availability across multiple Availability Zones.
- Distribute incoming traffic across application servers.
- Automatically scale application capacity when demand increases.
- Securely store customer, product, and order information.
- Integrate an AI chatbot using Amazon Bedrock.
- Monitor application performance and AWS resource health.

## 3. Proposed AWS Services

| AWS Service | Purpose |
|---|---|
| Amazon VPC | Provides an isolated network environment. |
| Amazon EC2 | Hosts the web application and backend. |
| Application Load Balancer | Distributes incoming traffic across application instances. |
| EC2 Auto Scaling | Adjusts the number of application instances based on demand. |
| Amazon RDS | Stores application and customer data. |
| Amazon S3 | Stores product images and other static files. |
| Amazon Bedrock | Provides AI capabilities for the customer chatbot. |
| AWS Lambda | Supports selected background and event-driven tasks. |
| AWS IAM | Manages permissions and access to AWS services. |
| Amazon CloudWatch | Monitors application and infrastructure performance. |

## 4. Proposed Network Design

The application will use an Amazon VPC spanning two Availability Zones.

The proposed network will contain:

- Two public subnets for the Application Load Balancer.
- Two private application subnets for EC2 instances.
- Two private database subnets for Amazon RDS.

This design separates public-facing resources from application and database resources.

## 5. Application Request Flow

1. A customer accesses the e-commerce website through a web browser.
2. The request reaches the Application Load Balancer.
3. The load balancer forwards the request to a healthy EC2 application instance.
4. The application processes the request.
5. Amazon RDS is used when customer, product, or order data is needed.
6. Amazon S3 provides stored product images and other static files.
7. Amazon Bedrock provides AI responses through the application's backend.
8. The response is returned to the customer.

## 6. High Availability and Scalability

The proposed design uses multiple Availability Zones to reduce dependence on a single data centre location.

The Application Load Balancer will distribute requests across healthy application instances.

EC2 Auto Scaling will help maintain the required application capacity as demand changes.

Amazon RDS Multi-AZ is proposed to improve database availability through a standby database deployment.

## 7. AI Chatbot Integration

Amazon Bedrock will power the customer-support chatbot.

The chatbot is intended to:

- Recommend products based on customer needs and budget.
- Answer questions about product specifications.
- Compare products.
- Assist customers with order enquiries.

The application backend will communicate with Amazon Bedrock using permissions managed through IAM.

Product and order information will be retrieved from trusted application data sources rather than invented by the chatbot.

## 8. Project Status

**Status: Proposed architecture – implementation in progress.**

The services and architecture described in this document represent the intended design. Actual implementation, testing, and high-availability verification will be documented as the project progresses.
