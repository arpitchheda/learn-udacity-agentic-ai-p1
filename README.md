# AgentsVille Trip Planner

A Jupyter Notebook project that uses LLM-powered agents to plan a personalized vacation itinerary for the fictional city of AgentsVille.

## Overview

The application demonstrates several advanced LLM reasoning techniques:

- **Role-Based Prompting** — agents act as specialized travel planners
- **Chain-of-Thought Reasoning** — step-by-step itinerary planning
- **ReAct Prompting** — Thought → Action → Observation cycles
- **Feedback Loops** — self-evaluation using tools to find mistakes and improve plans

## Project Structure

```
project-p1/
├── project_starter.ipynb   # Main notebook with all implementation steps
├── project_lib.py          # Helper functions, mocked APIs, and ChatAgent base class
├── requirements.txt        # Python dependencies
└── .gitignore
```

## Setup

### 1. Install dependencies

```bash
pip install -r requirements.txt
```

### 2. Configure your API key

Create a `.env` file in the project root:

```
OPENAI_API_KEY=your_api_key_here
```

Or set the key directly in the notebook when initializing the `OpenAI` client.

### 3. Run the notebook

```bash
jupyter notebook project_starter.ipynb
```

## What the Notebook Does

1. **Define Vacation Details** — Encodes traveler info (names, ages, interests), destination, dates, and budget into a validated `VacationInfo` Pydantic model.

2. **Review Weather & Activities** — Simulates API calls to retrieve mock weather forecasts and available activities for AgentsVille (2025-06-10 through 2025-06-15).

3. **ItineraryAgent** — A single-call LLM agent that uses a Chain-of-Thought system prompt to generate a `TravelPlan` JSON object respecting weather, budget, and traveler interests.

4. **Evaluate the Itinerary** — Six evaluation functions check:
   - Dates match the requested arrival/departure
   - Total cost is accurate and within budget
   - No hallucinated activities (all activity IDs verified against the mock API)
   - At least one activity matches each traveler's interests
   - No outdoor-only activities scheduled during thunderstorms/rain (LLM-powered check)

5. **Define Tools** — Four tools for the revision agent:
   - `calculator_tool` — evaluates math expressions via `numexpr`
   - `get_activities_by_date_tool` — fetches available activities for a date
   - `run_evals_tool` — runs all evaluation functions on a travel plan
   - `final_answer_tool` — signals the agent to return its final answer

6. **ItineraryRevisionAgent** — A ReAct-based agent that iteratively refines the itinerary using the tools above until all evaluation criteria pass, including the traveler's feedback (at least 2 activities per day).

7. **Narrative Summary** — Generates a fun, readable trip summary using the LLM, optionally with text-to-speech audio output.

## Models Used

The project defaults to `gpt-4.1-mini` via the `OpenAIModel` enum. You can switch to `gpt-4.1` or `gpt-4.1-nano` in the notebook for different speed/cost tradeoffs.

## Mocked Data

`project_lib.py` contains hardcoded mock data for:
- Weather forecasts for AgentsVille (2025-06-10 to 2025-06-15)
- Activity calendar with events across all six days

No real external API calls are made.
