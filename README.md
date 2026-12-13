# Logistics AI Assistant – Modernizing a Legacy System with AI

## Overview

Recently, I built this **Logistics AI Assistant** to explore how Generative AI, AI Agents, and modern data engineering can transform traditional logistics operations.

The application connects legacy logistics data with an AI-powered assistant that helps analyze shipment risks, query operational telemetry, retrieve Standard Operating Procedures (SOPs), and provide actionable insights.

It combines database querying, Retrieval-Augmented Generation (RAG), AI agent orchestration, and simulated cloud infrastructure monitoring in one application.

## Key Features

- **Shipment Risk Analysis:** Analyze logistics records and identify high-risk shipments.
- **SQL Database Integration:** Query Microsoft SQL Server through a FastAPI backend using read-only database access and SQL views.
- **AI Agent Orchestration:** Use LangGraph to coordinate different tools and workflows.
- **RAG-Based SOP Retrieval:** Retrieve relevant operational guidelines using LangChain, Pinecone, and BAAI/bge-m3 embeddings.
- **AI-Powered Reasoning:** Integrate Groq LLM to interpret queries and generate responses.
- **Infrastructure Monitoring:** Monitor simulated EC2 instances using AWS-compatible FLOCI services.
- **Containerization:** Run application services using Docker.

## Technology Stack

| Category | Technologies |
|---|---|
| Programming | Python |
| Backend | FastAPI, REST APIs |
| Database | Microsoft SQL Server |
| AI/LLM | Groq LLM |
| Agent Framework | LangGraph, LangChain |
| RAG & Vector Database | Pinecone, BAAI/bge-m3 |
| Cloud Simulation | FLOCI, Boto3, EC2, S3 |
| Data Processing | SQL, Pandas |
| Deployment | Docker |

## Data Overview

- More than **32,000 logistics records**
- 26 data columns containing operational and shipment telemetry information
- Shipment risk categories: High, Moderate, and Low
- SOP document processing for retrieval-based assistance

## Architecture

The application follows an agent-based architecture:

1. User submits a logistics-related query.
2. LangGraph coordinates the workflow.
3. The appropriate tool is selected, such as SQL querying, SOP retrieval, or infrastructure monitoring.
4. SQL Server provides operational data through read-only views.
5. The RAG pipeline retrieves relevant SOP information when required.
6. Groq LLM processes the available context and generates a response.
7. The frontend displays the result to the user.

## Testing and Learning

During development, I focused on testing the agent's ability to handle ambiguous queries, retrieve relevant SOPs, use the correct tools, and ground recommendations in actual database results.

An important learning was that a confident AI response is not necessarily a correct response. Validating data, retrieval quality, and tool execution is essential for building reliable AI systems.

## Project Objective

The objective is to demonstrate how legacy operational systems can be extended with AI capabilities without replacing their existing data infrastructure.

This project represents my hands-on exploration of **Forward Deployed Engineering, Generative AI, Agentic AI, RAG, and Legacy System Modernization**.
