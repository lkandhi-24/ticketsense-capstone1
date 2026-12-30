# ticketsense-capstone1
LLM-powered customer support agent with intent classification, tool execution, verification and FastAPI.
# TicketSense — AI-Powered Customer Support

## Project Overview

TicketSense is an LLM-powered customer support system designed for Kartly, an e-commerce platform. It classifies customer requests, resolves supported order-related enquiries using tools, verifies responses against business records and escalates uncertain requests to human support.

## Capstone

AI Forward Deployed Engineering Programme  
IIT Delhi × Varsity by InterviewBit  
Capstone 1 — TicketSense

## Technology Stack

- Python
- Groq API
- GPT-OSS 20B and GPT-OSS 120B
- Pydantic
- FastAPI
- Asyncio
- Google Colab

## Key Features

- Customer intent classification
- Zero-shot, few-shot and chain-of-thought prompt evaluation
- ReAct-based resolution agent
- Tool execution and response verification
- Retry, backoff and concurrency management
- Structured logging and request tracking
- Automated API testing

## Evaluation Results

| Metric | Result |
|---|---:|
| Intent classification accuracy | 93.33% |
| Agent action accuracy | 93.75% |
| Detected unverified facts | 0 |
| Detected policy violations | 0 |
| SMALL model cost per 1,000 classifications | $0.114 |
| LARGE model cost per 1,000 classifications | $0.333 |
| API tests passed | 5/5 |

## How to Run

1. Open ReferenceNotebookForProject.ipynb in Google Colab.
2. Configure GROQ_API_KEY in Colab Secrets.
3. Enable notebook access for the secret.
4. Select Runtime → Run all.
5. Review the final success-criteria summary.

## Limitations

The project uses a simulated order database and human escalation workflow. Cached execution results should not be interpreted as live model inference benchmarks.

## AI Assistance

ChatGPT was used for substantial implementation assistance, debugging, technical explanations and documentation. The project was executed and evaluated over four days.