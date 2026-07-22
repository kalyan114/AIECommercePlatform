# AI-Powered E-Commerce Assistant

An AI-native e-commerce platform built using Spring Boot, Spring AI, PostgreSQL, PGVector, AWS, Docker, and Jenkins.

## Features

- JWT Authentication
- Product Catalog Management
- Shopping Cart
- Order Management
- AI Shopping Assistant
- Retrieval Augmented Generation (RAG)
- Product Recommendation Agent
- Order Tracking Agent
- Vector Search using PGVector
- AWS Deployment
- Docker Containerization
- Jenkins CI/CD

## Tech Stack

Backend:
- Spring Boot
- Spring Security
- Spring Data JPA

AI:
- Spring AI
- AI Agents
- RAG
- PGVector

Database:
- PostgreSQL

Cloud:
- AWS EC2
- AWS RDS
- AWS S3
- CloudWatch

DevOps:
- Docker
- Jenkins
- GitHub

## Architecture

Modular Monolith Architecture

Modules:
- Authentication
- Product
- Cart
- Order
- AI Layer

## AI Components

### Product Agent
Handles product search and information retrieval.

### Recommendation Agent
Provides personalized product recommendations.

### Order Tracking Agent
Tracks order status and delivery updates.

### Router Agent
Routes user queries to the appropriate AI agent.

## Deployment

GitHub → Jenkins → Docker → AWS EC2

## Future Enhancements

- Multi-Agent Collaboration
- Customer Review Summarization
- Personalized Recommendations
- Semantic Product Search
- Hybrid Search (Keyword + Vector)