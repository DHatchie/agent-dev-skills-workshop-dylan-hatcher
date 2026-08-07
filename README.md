# Google ADK Skills Validation Workshop
**Dylan Hatcher**

Solutions to the Google Agentic AI Skills Validation Workshop, built using the
[Google Agent Development Kit (ADK)](https://google.github.io/adk-docs/).

## Challenges

| # | Challenge | Points | Status |
|---|-----------|--------|--------|
| 1 | Real-Time Weather Alerts Agent | 15 | ✅ |
| 2 | Enhancing Agents with Callbacks | 15 | ✅ |
| 3 | Developing Multi-Agent Systems | 15 | ✅ |
| 4 | Programming an Agent Workflow | 15 | ✅ |
| 5 | Deploying Agents (Bonus) | 10 | ✅ |
| 6 | Emergency Preparedness Assistant | 40 | |

## Stack

- **Google ADK** — agent framework
- **Gemini 2.5 Flash** — primary model (via Vertex AI)
- **Claude Sonnet 4.5** — third-party model (via LiteLLM)
- **Colab Enterprise** — development environment

## Structure

Each challenge lives in its own folder with a self-contained Jupyter notebook.

```
challenge_1/
  challenge_1_weather_agent.ipynb
challenge_2/
  challenge_2_callbacks.ipynb
challenge_3/
  challenge_3_multi_agent.ipynb
challenge_4/
  challenge_4_agent_workflow.ipynb
challenge_5/
  challenge_5_deploying_agents.ipynb
challenge_6/
  ...
```

## Running a Notebook

1. Open in Colab Enterprise
2. Run Cell 1 to install dependencies, then restart the runtime
3. Run from Cell 2 onward — you will be prompted for any required API keys at runtime
