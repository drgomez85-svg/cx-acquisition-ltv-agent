# cx-acquisition-ltv-agent
4-agent LTV attribution system built with LangChain, LangGraph, and Claude Sonnet
# Customer Acquisition LTV Attribution Agent

## What this is

A production-grade 4-agent system that answers:
> "Which acquisition channels produce the highest 5-year 
> customer LTV, and at what CAC threshold does each channel 
> remain profitable?"

## Architecture
## Stack

- **Inference:** Claude Sonnet (Anthropic)
- **Orchestration:** LangGraph
- **Tools:** LangChain @tool decorator
- **RAG:** FAISS + HuggingFace all-MiniLM-L6-v2
- **Memory:** Conversation buffer + semantic RAG

## Key Results

| Metric | Value |
|---|---|
| Evaluation Score | 9/10 (90%) |
| Agents | 4 (Data, RAG, Analyst, Critique) |
| Tools | 6 (5 dataset + 1 RAG) |
| RAG chunks | 41 child / 10 parent |
| Memory turns tested | 8 |
| Guardrail layers | 3 |

## Core Finding

Channel choice is the most important growth lever.

| Channel | LTV:CAC | Net NPV | Verdict |
|---|---|---|---|
| Social Media | 14.9x | +$1,812 | 🚀 SCALE |
| Referral | 15.3x | +$973 | 🚀 SCALE |
| Email Marketing | 10.8x | +$133 | ⚠️ MONITOR |
| Paid Advertising | 1.8x | -$222 | 🛑 REDUCE |

Paid Advertising is the only channel with negative Net NPV
and is already $171 above its LTV:CAC ceiling of $253.

## Dataset

Kaggle: `amirmotefaker/customer-acquisition-data`  
800 customers × 4 channels, normalized to financial services benchmarks.

## Project Structure
