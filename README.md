# ResearchMate AI — Multi-Step Research Agent

ResearchMate AI is an AI-powered research and decision-support agent built with **n8n**.

It accepts natural-language questions, determines what actions are required, uses external tools when necessary, and produces a concise, structured final response.

The project was built as part of a 24-hour AI Agent assessment.

---

## 🚀 Features

- Natural-language chat interface
- AI-powered task understanding and planning
- Current web research using Tavily
- Numerical calculations using Calculator
- Conversational memory using n8n Simple Memory
- Multi-step tool usage
- Source-aware responses
- Fallback LLM configuration for improved resilience
- Local n8n deployment

---

## 🧠 Agent Capabilities

ResearchMate AI can:

1. Understand the user's request.
2. Determine whether external information is required.
3. Search the web using Tavily when current information is needed.
4. Perform calculations using the Calculator tool.
5. Combine information from tools.
6. Produce a concise final answer with a clear action/tool summary.

---

## 🏗️ Architecture

```text
                    ┌──────────────────┐
                    │   Chat Trigger   │
                    └────────┬─────────┘
                             │
                             ▼
                    ┌──────────────────┐
                    │  ResearchMate AI │
                    │     AI Agent     │
                    └───────┬──────────┘
                            │
              ┌─────────────┼─────────────┐
              │             │             │
              ▼             ▼             ▼
        Groq Chat       Simple Memory   Tools
          Model                            │
                                    ┌──────┴──────┐
                                    ▼             ▼
                                  Tavily      Calculator
                                    │             │
                                    └──────┬──────┘
                                           ▼
                                    Final Response
```

---

## 🔧 Technology Stack

| Component | Technology |
|---|---|
| Automation / Agent Framework | n8n |
| LLM | Groq |
| Web Search | Tavily |
| Calculation | n8n Calculator |
| Memory | n8n Simple Memory |
| Interface | n8n Chat Trigger |
| Deployment | Local / Self-hosted n8n |

---

## 🔍 Tools

### Tavily Search

Used when the user asks for current, external, changing, or verifiable information.

Examples:

- Current product prices
- Recent news
- Product specifications
- Current market information
- External research

### Calculator

Used for:

- Arithmetic
- Percentages
- Budget calculations
- Price differences
- Ratios
- Numerical comparisons

---

## 💬 Example

### User

> What is the current price of the iPhone 17 in India, and what percentage of my ₹80,000 budget would that price use?

### Agent workflow

```text
User Request
     ↓
AI Agent
     ↓
Tavily Search
     ↓
Current Price
     ↓
Calculator
     ↓
Budget Percentage
     ↓
Final Response
```

### Example Response Structure

```text
Plan
1. Find the current price.
2. Calculate the percentage of the budget.

Tools Used
- Tavily Search
- Calculator

Key Findings
...

Calculation
...

Recommendation
...

Sources
...
```

---

## 🧩 Agent Design

The system prompt instructs the agent to:

- Use Tavily for current or external information.
- Use Calculator for numerical calculations.
- Minimize unnecessary tool calls.
- Avoid repeated searches when existing results are sufficient.
- Never fabricate tool results or calculations.
- Provide a concise action/tool summary instead of exposing private chain-of-thought.

---

## ⚠️ Limitations

During testing, repeated agent/tool iterations caused multiple Groq LLM calls within a short period.

This resulted in Groq free-tier TPM rate-limit errors.

Example:

```text
AI Agent
   ↓
Tavily
   ↓
AI Agent
   ↓
Tavily
   ↓
AI Agent
   ↓
Tavily
   ↓
Groq 429
```

To reduce unnecessary token consumption, the workflow was optimized by:

- Using the smaller `openai/gpt-oss-20b` model.
- Reducing maximum generated tokens.
- Limiting Tavily search results.
- Reducing memory context.
- Limiting agent iterations.
- Instructing the agent to prefer focused tool usage.

---

## 🔮 Future Improvements

With more development time, the system could be improved with:

- Deterministic tool orchestration
- Better rate-limit handling and exponential backoff
- Persistent user memory
- More specialized research tools
- Structured output validation
- Tool-call observability and analytics
- Better source ranking and citation handling
- Production deployment

---

## 📁 Project Structure

```text
researchmate-n8n-agent/
│
├── README.md
├── workflow/
│   └── researchmate-ai.json
├── screenshots/
│   ├── workflow.png
│   ├── web-search-demo.png
│   └── two-tool-demo.png
└── demo/
    └── demo-link.txt
```

---

## ▶️ Running Locally

### 1. Install n8n

```bash
npm install n8n -g
```

### 2. Start n8n

```bash
n8n start
```

The local n8n editor will be available at:

```text
http://localhost:5678
```

### 3. Import the workflow

Open n8n and import:

```text
workflow/researchmate-ai.json
```

### 4. Configure credentials

Add your own credentials for:

- Groq
- Tavily

Do not commit API keys or credentials to this repository.

---

## 🔐 Security

API keys and credentials are intentionally excluded from this repository.

Before publishing the workflow:

- Remove credential values from exported files if present.
- Never commit `.env` files.
- Never commit API keys.
- Configure credentials directly inside your local n8n instance.

---

## 📹 Demo

Demo video:

https://drive.google.com/file/d/11DlsDr6cktD-ZSUaPN5XNx2rKGxHhYXi/view?usp=sharing

---

## 👨‍💻 Author

**Rahul Kumar**

Built as part of an AI Agent Intern assessment.
