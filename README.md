# OpsDesk AI

## Project Goal

OpsDesk AI is an AI-powered technical support assistant designed to help support teams and backend engineers investigate incidents, retrieve relevant technical documentation, analyze order lifecycle events, and automate routine troubleshooting tasks.

The project aims to demonstrate production-oriented AI engineering practices, including LLM integration, Retrieval-Augmented Generation (RAG), tool calling, AI agents, MCP, evaluation, security, and observability using Java and Spring AI.

## Use Cases

### 1. Knowledge Base Assistant

Users can ask questions about technical documentation, business processes, and troubleshooting procedures. The assistant retrieves relevant information from a knowledge base and generates answers with references to the original sources using RAG.

### 2. Order Status Investigation

Users can request information about a specific order, including its current status, lifecycle events, and processing errors. The assistant retrieves information from backend services using tool calling.

### 3. Incident Analysis

Users can provide an incident description or error logs. The assistant classifies the incident, determines its severity, identifies potential causes, and recommends troubleshooting steps using structured output.

### 4. Intelligent Troubleshooting Agent

An AI agent performs multi-step incident investigations by combining technical documentation, order information, and available backend tools. It generates an evidence-based summary and recommends actions to resolve the issue.

### 5. Support Ticket Generation

The assistant generates structured support ticket drafts based on investigation results, including incident descriptions, severity, supporting evidence, and recommended actions. Any external action requires explicit human approval.

## Data Privacy

The project uses exclusively synthetic data and fictional technical documentation. No confidential company information, customer data, or credentials are included.
