# Multi-Agent AI for Sales Engagement (LangGraph + Gemini)

An autonomous system of specialized AI agents designed to automate and optimize the sales outreach pipeline using Google Gemini for intelligence and LangGraph for stateful, multi-step workflow execution.

## Architecture Overview

This project uses a modular, multi-agent architecture where each agent has a specific role. The overall workflow is directed by a configurable mapping file, allowing for flexible and dynamic sales strategies. All agent activities are tracked by a central `CRMLoggerAgent`, which also enables a learning feedback loop by identifying success patterns.
  
## Key Features

* **Multi-Agent System**: Five specialized agents collaborate to handle the entire sales pipeline, from research to outreach.
* **Stateful Workflows with LangGraph**: Each agent's internal logic is a robust, multi-step process (`prepare_data` -> `analyze_patterns` -> `generate_insights`) managed by LangGraph.
* **Configurable Orchestration**: The master workflow is defined in `Agent_Mapping.csv`, allowing sales strategies to be modified without changing code.
* **LLM-Powered Intelligence**: Leverages Google Gemini for sophisticated analysis, pattern recognition, and human-like text generation.
* **Centralized Logging and Learning**: The `CRMLoggerAgent` creates a comprehensive history for each lead and can provide feedback to improve agent performance over time.

## The Agents

1.  **Lead Research Agent** 🔎: Analyzes raw lead data to uncover behavioral patterns and segment leads.
2.  **Intent Qualifier Agent** 🔥: Scores leads based on web activity and email engagement to identify high-intent prospects.
3.  **Follow-up Timing Agent** ⏰: Determines the optimal day and time to send an email for maximum engagement.
4.  **Email Strategy Agent** ✍️: Crafts highly personalized emails using lead data, intent signals, and patterns from previously successful emails.
5.  **CRM Logger Agent** 💾: Acts as the central memory, recording every action taken by other agents and calculating performance metrics.

## Getting Started

### Prerequisites

* Python 3.9+
* An active Google Gemini API key.

### Installation

1.  **Clone the repository:**
    ```bash
    git clone https://github.com/.git
    cd Sales-Multi-Agent-AI
    ```

2.  **Create and activate a virtual environment:**
    ```bash
    python -m venv venv
    source venv/bin/activate  # On Windows use `venv\Scripts\activate`
    ```

3.  **Install the required dependencies:**
    ```bash
    pip install -r requirements.txt
    ```

4.  **Set up your environment variables:**
    Create a file named `.env` in the root directory and add your Google API key:
    ```
    GOOGLE_API_KEY="YOUR_API_KEY_HERE"
    ```

### Data Setup

Place your data files (`Leads_Data.csv`, `Email_Logs.csv`, etc.) in the `data/` directory. The workflow logic is controlled by `data/Agent_Mapping.csv`.

## Demo: Agent Inputs & Outputs

Below are sample inputs and outputs for each agent, demonstrating the data flow through the pipeline.

### 1. Lead Research Agent

* **Input**
    ```json
    {
      "lead": {
        "company": "Innovate Inc.",
        "region": "North America",
        "source": "Organic Search",
        "visits": 10,
        "time_on_site": 360.0,
        "pages_per_visit": 4.5
      }
    }
    ```
* **Output**
    ```json
    {
      "quality_indicators": [
        {
          "metric": "Website visits per week",
          "threshold": ">5 visits",
          "importance": 0.8
        }
      ],
      "recommendation": {
        "segment": "High engagement leads",
        "strategy": "Immediate sales contact",
        "expected_impact": 0.85
      }
    }
    ```

### 2. Intent Qualifier Agent

* **Input**
    ```json
    {
      "lead": {
        "company": "CloudTech",
        "title": "VP Engineering",
        "visits": 30
      },
      "conversation_sample": [
        "Our cloud infrastructure team needs better code review tools",
        "We have 100+ microservices and reviews are a bottleneck"
      ]
    }
    ```
* **Output**
    ```json
    {
      "intent_score": 85.0,
      "key_signals": [
        {
          "signal": "Explicit Need",
          "strength": "high",
          "evidence": "States they need 'better code review tools'"
        }
      ],
      "recommendation": {
        "action": "Schedule immediate demo",
        "priority": "high"
      }
    }
    ```

### 3. Follow-up Timing Agent

* **Input**
    ```json
    {
      "lead_id": "L001",
      "email_history": [
        {
          "type": "initial",
          "sent": "2025-04-01 09:00:00",
          "response": "replied"
        }
      ]
    }
    ```
* **Output**
    ```json
    {
      "timing": {
        "recommended_date": "2025-04-08",
        "optimal_time_window": "Tuesday 10-11 AM"
      },
      "approach": {
        "type": "value_add",
        "urgency": 65
      }
    }
    ```

### 4. Email Strategy Agent

* **Input**
    ```json
    {
      "lead": {
        "company": "DataFlow Inc",
        "title": "Engineering Manager"
      },
      "intent_signals": [
        {
          "signal": "Team Pain Points",
          "strength": "high",
          "evidence": "Searched for 'code review automation'"
        }
      ]
    }
    ```
* **Output**
    ```json
    {
      "subject": "Boosting productivity at DataFlow Inc",
      "personalization_factors": [
        "Referenced their role as Engineering Manager.",
        "Acknowledged their interest in 'code review automation'."
      ],
      "email_preview": "Hi [Name], As an Engineering Manager..."
    }
    ```

### 5. CRM Logger Agent

* **Input (Single Event)**
    ```json
    {
      "lead_id": "L245",
      "source_agent": "email_strategy",
      "event_type": "email_sent",
      "email_id": "E123"
    }
    ```
* **Output (Lead Summary)**
    ```json
    {
      "lead_summary": {
        "total_events": 5,
        "response_rate": 0.5
      },
      "timeline": {
        "first_contact": "2025-08-06T12:00:00Z",
        "next_followup": "2025-08-09T10:00:00Z"
      }
    }
    ```

## Project Structure

```
.
├── agents/                 # Core agent class definitions
│   ├── lead_research_agent.py
│   ├── intent_qualifier_agent.py
│   └── ...
├── data/                   # CSV data files
│   ├── Leads_Data.csv
│   ├── Email_Logs.csv
│   ├── Agent_Mapping.csv
│   └── ...
├── langgraph_nodes/        # Node functions for LangGraph workflows
│   ├── lead_research_node.py
│   └── ...
├── prompts/                # LLM prompt templates
│   ├── lead_research_prompts.py
│   └── ...
├── tests/                  # Integration tests for each agent
│   ├── test_lead_research.py
│   └── ...
├── .env                    # Environment variables (e.g., API keys)
└── README.md
```
# sales-agent
# sales-agent
