# Google ADK Skills Validation Workshop
**Dylan Hatcher**

Solutions to the Google Agentic AI Skills Validation Workshop, built using the
[Google Agent Development Kit (ADK)](https://google.github.io/adk-docs/).

## Challenges

| # | Challenge |                
|---|-----------|
| 1 | Real-Time Weather Alerts Agent|
| 2 | Enhancing Agents with Callbacks|
| 3 | Developing Multi-Agent Systems|
| 4 | Programming an Agent Workflow|
| 5 | Deploying Agents (Bonus)|
| 6 | Emergency Preparedness Assistant|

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
  challenge_6_readynow.ipynb
  challenge_6_arch_diagram.png
  challenge_6_arch_diagram.dio (drawio)
```

## Running a Notebook

1. Open in Colab Enterprise
2. Run Cell 1 to install dependencies, then restart the runtime
3. Run from Cell 2 onward — you will be prompted for any required API keys at runtime
