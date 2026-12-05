
# Nova Science — Autonomous AI Newsroom

### A Self-Improving Autonomous Newsroom through Collaborative AI Agents

An autonomous, multi-agent AI system designed to generate, evaluate, and publish scientific news content, incorporating feedback mechanisms to iteratively improve its editorial performance.

Developed as part of my MSc thesis in Physics at the University of Milan, in collaboration with CompAI.

**Live Newsroom:** [Nova Science](https://newsroom.compai.team/r/nova-science)

---

## Project Overview

Nova Science explores how collaborative Large Language Model (LLM) agents can reproduce the workflow of a digital newsroom, from information retrieval and article generation to editorial review, visual content creation, and multi-platform publishing.

The main objective is to investigate how an autonomous multi-agent system can leverage structured feedback from simulated readers to improve its editorial strategy and content quality across successive iterations.

The project combines:

- Agentic AI and multi-agent architectures
- Large Language Models (LLMs)
- Retrieval-Augmented Generation (RAG)
- Automated content generation and evaluation
- Synthetic reader simulation
- Iterative feedback and self-improvement

## System Architecture

The newsroom is structured as a modular architecture in which specialized AI agents collaborate throughout the editorial pipeline.

Each agent performs a specific task, contributing to the production, evaluation, and distribution of scientific content.

```mermaid
flowchart TD
    A[Editorial Planner] --> B[Web Search Agent]
    B --> C[Writer Agent]
    C --> D[Editorial Audit]
    D -->|Revision required| C
    D -->|Approved| E[Designer Agent]
    E --> F[Social Media Manager]
    F --> G[Social Media Audit]
    G -->|Revision required| F
    G -->|Approved| H[Social Media Designer]
    H --> I[Publisher]
    I --> J[Synthetic Readers]
    J --> K[Feedback Analysis]
    K --> A
```

## Multi-Agent Workflow

| Agent | Responsibility |
|---|---|
| Planner | Defines editorial topics and content strategy. |
| Web Search | Retrieves relevant external information and sources. |
| Writer | Generates scientific articles using retrieved knowledge. |
| Editorial Audit | Evaluates content quality, structure, and factual consistency. |
| Designer | Generates visual content associated with articles. |
| Social Media Manager | Adapts editorial content to different publishing platforms. |
| Social Media Audit | Evaluates platform-specific content. |
| Social Media Designer | Creates visual assets for social media publications. |
| Publisher | Manages the distribution of approved content. |

The modular architecture enables task specialization, iterative revision, and separation of responsibilities across the editorial workflow.

## Retrieval-Augmented Generation

The system integrates a Retrieval-Augmented Generation pipeline to provide AI agents with relevant contextual information and support knowledge-grounded content generation.

The retrieval architecture incorporates:

- Semantic embeddings
- Vector-based document storage and retrieval
- Similarity search
- Maximal Marginal Relevance (MMR)
- Cross-encoder reranking
- Context integration into LLM prompts

This approach aims to improve information relevance, reduce redundancy, and mitigate unsupported content generation.

## Synthetic Readers

A key component of the project is the implementation of a synthetic audience composed of simulated readers with heterogeneous psychological profiles.

Reader personas are characterized using the Big Five personality model, together with additional variables representing individual preferences and behavioral states.

Synthetic readers interact with published content and evaluate multiple dimensions:

- Clarity
- Engagement
- Trust
- Platform suitability
- Image coherence
- Overall content quality

The system also simulates whether readers choose to engage with or skip individual publications.

This mechanism provides a controlled experimental environment for investigating audience feedback without relying exclusively on real-world user interactions.

## Self-Improvement Mechanism

The newsroom operates through successive editorial iterations.

Each iteration generates a set of publications that are subsequently evaluated by synthetic readers. The resulting feedback is collected and analyzed to inform future editorial decisions.

```mermaid
flowchart LR
    A[Content Generation] --> B[Publication]
    B --> C[Reader Evaluation]
    C --> D[Feedback Aggregation]
    D --> E[Editorial Strategy Update]
    E --> A
```

The objective is to investigate whether structured feedback can improve the system's editorial performance over time.

Self-improvement occurs at the workflow and editorial strategy level, rather than through direct retraining of the underlying language models.

## Multi-Platform Publishing

The system is designed to generate and adapt content for multiple digital platforms:

- Website
- LinkedIn
- X
- Facebook

Content is adapted according to the characteristics and communication requirements of each platform.

## Technology Stack

| Technology | Application |
|---|---|
| Python | Core system development |
| Large Language Models | Agent reasoning and content generation |
| LangChain | LLM and retrieval integration |
| ChromaDB | Vector database |
| Sentence Transformers | Semantic text embeddings |
| Cross-Encoders | Retrieval reranking |
| SQLite | Synthetic reader data management |
| REST APIs | Integration with external services |

## Research Objectives

The project investigates several research questions related to autonomous AI systems:

- How can specialized LLM agents collaborate to perform complex editorial tasks?
- How can retrieval mechanisms improve the reliability of AI-generated content?
- Can synthetic personas provide meaningful feedback for autonomous systems?
- Can iterative feedback improve content quality and editorial decisions?
- How can autonomous agents adapt content to heterogeneous audiences and publishing platforms?

## My Contribution

My work focused on the design, development, and experimental evaluation of the autonomous newsroom, including:

- Multi-agent system architecture
- Agent orchestration and editorial workflows
- LLM integration and prompt engineering
- Retrieval-Augmented Generation pipelines
- Synthetic reader modeling
- Feedback-driven iterative improvement
- Content evaluation and performance analysis

## Academic Context

**Thesis:** A Self-Improving Autonomous Newsroom through Collaborative AI Agents

**Degree:** MSc in Physics

**University:** University of Milan

**Industry Collaboration:** CompAI

**Year:** 2026

## Source Code Availability

This repository serves as a technical overview and portfolio presentation of the research project.

The complete source code is not publicly available in this repository.

## Acknowledgments

This project was developed as part of my MSc thesis at the University of Milan in collaboration with CompAI.

Special thanks to the academic supervisors and collaborators who supported the research and development of the project.

---

**Explore the autonomous newsroom:**

[Nova Science — Live Newsroom](https://newsroom.compai.team/r/nova-science)
