# Architecture

```mermaid
flowchart TD
    F[Farmer] --> A[Smart Farming Advisor<br>watsonx Orchestrate + claude]
    A --> K[(Knowledge base: RAG)]
    A --> W[get_weather]
    W --> O[Open-Meteo API]
    A --> D[add_farm_activity / get_farm_dashboard]
    D --> C[(IBM Cloudant)]
```

## Flow
1. The farmer asks a question.
2. The agent collects missing details.
3. It searches the knowledge base and calls tools as needed.
4. It replies with a recommendation, reason, next steps and warnings.
