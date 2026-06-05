# Study AI Agent

AI-powered educational content processing platform built with Django REST Framework.

Study AI Agent transforms educational content into structured learning materials by leveraging Large Language Models (LLMs). The system automatically analyzes documents, extracts key concepts, and generates educational question-answer pairs suitable for self-learning, assessments, and knowledge retention.

---

## Overview

Study AI Agent is designed for educational platforms, training systems, corporate learning environments, and knowledge management applications.

The platform accepts educational content and automatically generates:

* Questions & Answers
* Learning Materials
* Knowledge Assessments
* Study Guides
* Training Content

The system supports large documents by intelligently splitting content into meaningful chunks before sending them to the language model.

---

## Features

### AI-Powered Question Generation

Generate educational questions directly from textual content.

### Automatic Answer Generation

Each generated question includes a contextual answer extracted from the source material.

### Smart Document Chunking

Large documents are automatically split into meaningful sections using NLP sentence segmentation and token-aware chunking.

### Persian Language Support

Optimized for Persian educational content using spaCy sentence processing.

### Cost Tracking

Tracks:

* Prompt tokens
* Completion tokens
* Estimated API cost

### Educational Content Optimization

Questions are generated in multiple formats:

* Conceptual
* Process-oriented
* Comparative
* Practical
* Scenario-based
* Example-driven

### REST API Ready

Built on Django REST Framework for easy integration with:

* Learning Management Systems (LMS)
* E-learning platforms
* Corporate training portals
* Educational mobile applications

---

## Technology Stack

| Component        | Technology            |
| ---------------- | --------------------- |
| Backend          | Django                |
| API              | Django REST Framework |
| AI Provider      | OpenAI                |
| NLP              | spaCy                 |
| Token Processing | tiktoken              |
| Database         | PostgreSQL            |
| Authentication   | JWT                   |

---

## Architecture

```text
Document
    │
    ▼
Text Processing
    │
    ▼
Sentence Segmentation
    │
    ▼
Token-Based Chunking
    │
    ▼
OpenAI LLM
    │
    ▼
Question Generation
    │
    ▼
Answer Generation
    │
    ▼
Structured Learning Dataset
```

---

## Example Workflow

### Input

Educational document:

```text
Project management is the practice of planning, organizing,
and managing resources to achieve specific goals.
```

### Output

```json
[
  {
    "question": "What is project management?",
    "answer": "Project management is the practice of planning, organizing and managing resources to achieve specific goals."
  }
]
```

---

## Core Capabilities

### Document Analysis

Analyze educational and business documents.

### Knowledge Extraction

Extract important concepts and learning points.

### Automated Assessment Creation

Generate assessment-ready question banks.

### Learning Material Generation

Transform raw content into structured educational assets.

---

## Use Cases

### E-Learning Platforms

Automatically generate quizzes from course materials.

### Corporate Training

Convert internal documentation into learning resources.

### Educational Institutions

Create assessments from lecture notes and study materials.

### Knowledge Bases

Transform documentation into searchable Q&A datasets.
---

## Installation

Clone repository:

```bash
git clone https://github.com/your-username/study-ai-agent.git
```

Create virtual environment:

```bash
python -m venv .venv
source .venv/bin/activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Configure environment variables:

```env
OPENAI_API_KEY=your_api_key
DATABASE_URL=postgresql://user:password@localhost/study_ai
```

Run migrations:

```bash
python manage.py migrate
```

Start server:

```bash
python manage.py runserver
```

---

## Roadmap

* Flashcard generation
* Multi-language support
* Quiz generation
* MCQ generation
* Difficulty scoring
* Vector search integration
* RAG-based learning workflows
* Learning analytics
* Student progress tracking

---

## Future Vision

Study AI Agent aims to become a complete AI-powered learning engine capable of transforming raw educational content into personalized learning experiences, assessments, and knowledge discovery systems.

---

## License

MIT License
