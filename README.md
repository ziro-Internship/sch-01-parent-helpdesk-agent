# SCH-01 - Parent Helpdesk Agent

An AI-powered school helpdesk assistant designed to make communication easier for parents, students and school staff.

Built in the **Ziro.digital 20-Day Agent Internship**.

## 1. Who Uses It?

The Parent Helpdesk Agent is designed for:

- **Parents:** To get information about school announcements, events, attendance and schedules.
- **Students:** To access school-related information and important updates.
- **School Administrative Staff:** To reduce repetitive enquiries and improve communication with parents and students.

## 2. What Does It Do?

The proposed agent aims to:

- Answer common school-related questions.
- Help parents and students find relevant information.
- Retrieve information using available tools and data.
- Provide simple and understandable responses.
- Refer unanswered or complex questions to school staff.
- Require human approval before sensitive actions such as sending messages.

## 3. How Does It Work?

The planned workflow:

1. A parent or student asks a question.
2. The AI agent understands the user's query.
3. The agent identifies whether a tool is needed.
4. Relevant information is retrieved using available tools and data.
5. The agent generates a clear response.
6. Sensitive actions wait for human approval.

### Agent Workflow

```text
START -> Agent -> Tool Decision -> Approval (if needed)
      -> Tools -> Agent -> END
```

**Current Development Status:** The repository contains a starter LangGraph workflow and generic demo tools. School-specific data sources and integrations are planned for development.

## 4. Technology Stack

- Python 3.11
- LangGraph
- LangChain
- Large Language Models (LLMs)
- Git and GitHub

## 5. Project Goal

To build a helpful and reliable AI-powered school helpdesk that improves communication between schools, parents and students while reducing repetitive work for administrative staff.

## Run It

```bash
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
python scripts/generate_data.py --rows 200
python -m app.graph
```

## Tests and Evals

```bash
pytest -q
python evals/run_evals.py
```

## Deploy

```bash
docker compose up --build
```

## Repo Map

| Path | What | Day |
|---|---|---|
| `PROBLEM.md` | Users, pain, user stories | 2 |
| `DATA_SCHEMA.md` | Tables, fields, sample rows | 3 |
| `scripts/generate_data.py`, `data/`, `DATA_CARD.md` | Synthetic data | 4 |
| `DESIGN.md` | Graph diagram, state, tools, approvals | 5 |
| `app/tools/` + `tests/` | Tools with tests | 6-7 |
| `app/prompts/`, `app/llm.py` | Prompts and model | 8 |
| `app/graph.py`, `app/state.py` | The agent graph | 9-11 |
| `app/api.py` | Channel / API | 12 |
| `EVALS.md`, `evals/` | Test conversations and pass rate | 14-15 |
| `Dockerfile`, `docker-compose.yml` | Deploy | 16 |
| `ADOPTION.md`, `config/client.yaml` | Adoption kit | 17 |

## Rules

- Never commit `.env`, API keys or real people's data.
- Risky actions such as sending messages require human approval.
