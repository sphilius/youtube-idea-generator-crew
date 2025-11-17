# CLAUDE.md - AI Assistant Guide

## Overview

This document provides comprehensive guidance for AI assistants (like Claude, ChatGPT, etc.) working with the YouTube Idea Generator Crew codebase. It explains the architecture, conventions, workflows, and best practices to follow when making modifications or enhancements.

**Last Updated:** 2025-11-17
**Project Version:** 0.1.0
**crewAI Version:** >=0.76.9,<1.0.0

---

## Table of Contents

1. [Project Architecture](#project-architecture)
2. [Codebase Structure](#codebase-structure)
3. [Key Concepts](#key-concepts)
4. [Development Workflows](#development-workflows)
5. [Code Conventions](#code-conventions)
6. [Testing Strategy](#testing-strategy)
7. [Common Tasks](#common-tasks)
8. [Troubleshooting](#troubleshooting)
9. [Do's and Don'ts](#dos-and-donts)

---

## Project Architecture

### High-Level Design

This is a **multi-agent AI system** built with the crewAI framework. It processes YouTube comments through a 4-stage pipeline:

```
YouTube Comments (JSON)
        ↓
  [Comment Filter Agent] ← Filters actionable comments
        ↓
  [Video Idea Generator] ← Creates structured video concepts
        ↓
  [Research Agent] ← Searches YouTube for similar content
        ↓
  [Scoring Agent] ← Assigns popularity score (1-10)
        ↓
  VideoIdeasList (Pydantic model)
```

### Core Components

| Component | Location | Purpose |
|-----------|----------|---------|
| **Agents** | `config/agents.yaml` | Defines 4 AI agent roles, goals, backstories |
| **Tasks** | `config/tasks.yaml` | Defines 4 sequential tasks with I/O examples |
| **Crew** | `crew.py` | Orchestrates agents, tasks, process type |
| **Models** | `crew.py` | Pydantic models for type-safe data flow |
| **Tools** | `tools/SearchYouTubeTool.py` | YouTube Data API v3 integration |
| **Entry Point** | `main.py` | CLI commands: run, train, replay, test |

### Process Flow

**Sequential Processing** (`Process.sequential` in crew.py:88):
- Tasks execute one after another
- Each task receives output from the previous task
- Final task outputs a Pydantic `VideoIdeasList` model

---

## Codebase Structure

### Directory Layout

```
youtube-idea-generator-crew/
├── .git/                          # Git repository
├── .gitignore                     # Ignores: .env, __pycache__/
├── README.md                      # User-facing documentation
├── UPDATES.md                     # Project status report
├── CLAUDE.md                      # This file
├── pyproject.toml                 # Python project config (dependencies, scripts)
├── uv.lock                        # Locked dependencies (4,242 lines)
└── src/
    └── youtube_idea_generator_crew/
        ├── __init__.py            # Empty package initializer
        ├── main.py                # CLI entry point (4 functions)
        ├── crew.py                # Crew class with @decorators
        ├── config/
        │   ├── agents.yaml        # 4 agent definitions
        │   └── tasks.yaml         # 4 task definitions
        └── tools/
            ├── __init__.py        # Empty package initializer
            ├── SearchYouTubeTool.py   # YouTube API custom tool
            └── custom_tool.py         # Unused template (can be removed)
```

### File Purposes

#### `pyproject.toml`
- **Dependencies:** `crewai[tools]>=0.76.9,<1.0.0`
- **Python requirement:** 3.10-3.13
- **Scripts:** Defines CLI commands (run_crew, train, replay, test)
- **Build backend:** Hatchling

#### `main.py`
- **Lines 12-20:** `run()` - Main execution function with hardcoded sample comments
- **Lines 23-34:** `train()` - Trains crew for n iterations
- **Lines 37-45:** `replay()` - Replays specific task by task_id
- **Lines 48-59:** `test()` - Tests crew with specific OpenAI model

**Important:** Comments are hardcoded on lines 16-18 (single JSON string, not file input).

#### `crew.py`
- **Lines 12-28:** Pydantic models (`ResearchItem`, `VideoIdea`, `VideoIdeasList`)
- **Lines 31-32:** `@CrewBase` decorator marks this as a crewAI crew
- **Lines 35-55:** Agent methods with `@agent` decorator
- **Lines 57-80:** Task methods with `@task` decorator
- **Lines 82-91:** `@crew` method returns configured Crew instance

**Key Pattern:** Agents and tasks use `self.agents_config` and `self.tasks_config`, which crewAI automatically loads from YAML files.

#### `config/agents.yaml`
Structure for each agent:
```yaml
agent_name:
  role: "Short title"
  goal: "What the agent aims to achieve"
  backstory: "Context about the agent's expertise"
```

#### `config/tasks.yaml`
Structure for each task:
```yaml
task_name:
  description: >
    Detailed instructions with input/output examples
  expected_output: >
    Format specification with example
  agent: agent_name  # Must match agent key in agents.yaml
```

#### `tools/SearchYouTubeTool.py`
- **Lines 8-12:** Pydantic models for tool I/O
- **Lines 15-86:** `YoutubeVideoSearchAndDetailsTool` class
  - Inherits from `BaseTool`
  - **Line 20:** Tool name and description
  - **Lines 36-61:** `fetch_video_details_sync()` - Gets video stats
  - **Lines 63-86:** `_run()` - Main tool execution method
- **Environment variable required:** `YOUTUBE_API_KEY`

---

## Key Concepts

### crewAI Framework Patterns

#### 1. Decorators
```python
@CrewBase  # Marks class as a crew
@agent     # Marks method as an agent definition
@task      # Marks method as a task definition
@crew      # Marks method as the crew assembly point
```

#### 2. Configuration Loading
crewAI automatically loads `config/agents.yaml` and `config/tasks.yaml`:
- Accessible via `self.agents_config["agent_name"]`
- Accessible via `self.tasks_config["task_name"]`

#### 3. Agent Configuration
```python
Agent(
    config=self.agents_config["agent_name"],  # From YAML
    tools=[YoutubeVideoSearchAndDetailsTool()],  # Optional tools
    verbose=True  # Enables logging
)
```

#### 4. Task Configuration
```python
Task(
    config=self.tasks_config["task_name"],  # From YAML
    output_pydantic=VideoIdeasList  # Optional: type-safe output
)
```

#### 5. Process Types
- **Sequential** (current): Tasks execute in order
- **Hierarchical** (commented out): Manager agent delegates tasks

### Pydantic Models

**Purpose:** Ensure type-safe, validated data flow between tasks.

**Pattern:**
```python
class ResearchItem(BaseModel):
    title: str
    url: str
    view_count: int
```

**Usage in Tasks:**
```python
@task
def score_video_ideas_task(self) -> Task:
    return Task(
        config=self.tasks_config["score_video_ideas_task"],
        output_pydantic=VideoIdeasList  # Forces output to match schema
    )
```

### Custom Tools

**Structure:**
```python
from crewai.tools import BaseTool
from pydantic import BaseModel

class MyToolInput(BaseModel):
    """Pydantic model for tool input schema"""
    param: str

class MyTool(BaseTool):
    name: str = "Tool Name"
    description: str = "What the tool does"

    def _run(self, **kwargs) -> str:
        """Main execution logic"""
        # Implementation
        return result
```

**Registration:** Pass tool instances to agent:
```python
@agent
def my_agent(self) -> Agent:
    return Agent(
        config=self.agents_config["my_agent"],
        tools=[MyTool()]
    )
```

---

## Development Workflows

### 1. Adding a New Agent

**Steps:**

1. **Define in `config/agents.yaml`:**
```yaml
my_new_agent:
  role: "Role Title"
  goal: "What it aims to accomplish"
  backstory: "Context about expertise"
```

2. **Create agent method in `crew.py`:**
```python
@agent
def my_new_agent(self) -> Agent:
    return Agent(
        config=self.agents_config["my_new_agent"],
        tools=[],  # Add tools if needed
        verbose=True
    )
```

3. **Update crew assembly** (if changing agent order):
```python
# Agents are auto-added via @agent decorator
# But you can specify order explicitly:
return Crew(
    agents=[self.agent1(), self.agent2(), self.my_new_agent()],
    tasks=self.tasks,
    process=Process.sequential
)
```

### 2. Adding a New Task

**Steps:**

1. **Define in `config/tasks.yaml`:**
```yaml
my_new_task:
  description: >
    Clear instructions with input/output examples.

    Input Example:
    [example input]

  expected_output: >
    Output format specification.

    Example Output:
    [example output]

  agent: my_new_agent
```

2. **Create task method in `crew.py`:**
```python
@task
def my_new_task(self) -> Task:
    return Task(
        config=self.tasks_config["my_new_task"],
        output_pydantic=MyOutputModel  # Optional
    )
```

3. **Add Pydantic model** (if using `output_pydantic`):
```python
class MyOutputModel(BaseModel):
    field1: str
    field2: int
```

### 3. Creating a Custom Tool

**Steps:**

1. **Create new file** `tools/MyTool.py`:
```python
from crewai.tools import BaseTool
from pydantic import BaseModel, Field

class MyToolInput(BaseModel):
    query: str = Field(..., description="Search query")

class MyTool(BaseTool):
    name: str = "My Tool Name"
    description: str = "Detailed description of what the tool does"
    args_schema: type[BaseModel] = MyToolInput

    def _run(self, query: str) -> str:
        # Implementation
        result = self.do_something(query)
        return result
```

2. **Import and register in `crew.py`:**
```python
from youtube_idea_generator_crew.tools.MyTool import MyTool

@agent
def my_agent(self) -> Agent:
    return Agent(
        config=self.agents_config["my_agent"],
        tools=[MyTool()]
    )
```

### 4. Modifying Execution Logic

**Entry point:** `main.py`

**To add CLI arguments:**
```python
import argparse

def run():
    parser = argparse.ArgumentParser()
    parser.add_argument('--input', type=str, help='Path to comments JSON')
    args = parser.parse_args()

    with open(args.input) as f:
        comments = f.read()

    inputs = {"comments": comments}
    result = YoutubeIdeaGeneratorCrew().crew().kickoff(inputs=inputs)

    # Save result
    with open('output.json', 'w') as f:
        json.dump(result.dict(), f, indent=2)
```

**Update `pyproject.toml` if changing entry points:**
```toml
[project.scripts]
my_new_command = "youtube_idea_generator_crew.main:my_function"
```

### 5. Testing Changes

**Manual testing:**
```bash
# Install dependencies
uv pip install -e .

# Set environment variables
export OPENAI_API_KEY="sk-..."
export YOUTUBE_API_KEY="AIza..."

# Run
python -m youtube_idea_generator_crew.main
# or
crewai run
```

**Recommended test approach:**
1. Test individual tools in isolation
2. Test agents with mock tool responses
3. Test full crew with small dataset
4. Validate output format matches Pydantic models

---

## Code Conventions

### Python Style

- **PEP 8 compliant** (assumed, not enforced by config)
- **Type hints:** Use for function signatures
- **Docstrings:** Add for all public functions

**Example:**
```python
def my_function(param: str) -> dict:
    """
    Brief description of function.

    Args:
        param: Description of parameter

    Returns:
        Description of return value
    """
    return {"result": param}
```

### YAML Style

- **2-space indentation**
- **Multi-line strings:** Use `>` for folding
- **Include examples** in task descriptions

**Example:**
```yaml
task_name:
  description: >
    First line of description.
    Continuation of description.

    Input Example:
    [example]

  expected_output: >
    Output format

  agent: agent_name
```

### Pydantic Model Naming

- **Singular for single items:** `VideoIdea`, `ResearchItem`
- **Plural for collections:** `VideoIdeasList`
- **Suffix with purpose:** `MyToolInput`, `MyToolOutput`

### File Naming

- **PascalCase for classes:** `SearchYouTubeTool.py`
- **snake_case for modules:** `main.py`, `crew.py`
- **Config files:** Lowercase, e.g., `agents.yaml`, `tasks.yaml`

### Environment Variables

- **Store in `.env` file** (gitignored)
- **Uppercase names:** `OPENAI_API_KEY`, `YOUTUBE_API_KEY`
- **Access in code:**
```python
import os
api_key = os.getenv("YOUTUBE_API_KEY")
```

---

## Testing Strategy

### Current State

**No tests exist.** The project relies on manual testing with sample data.

### Recommended Testing Approach

#### 1. Unit Tests (Recommended)

**Test YouTube Tool:**
```python
# tests/test_youtube_tool.py
import pytest
from unittest.mock import patch, Mock
from youtube_idea_generator_crew.tools.SearchYouTubeTool import YoutubeVideoSearchAndDetailsTool

def test_youtube_tool_search():
    with patch('requests.get') as mock_get:
        mock_get.return_value = Mock(
            status_code=200,
            json=lambda: {'items': [{'id': {'videoId': '123'}}]}
        )

        tool = YoutubeVideoSearchAndDetailsTool()
        result = tool._run(query="test")

        assert "123" in result
```

**Test Pydantic Models:**
```python
# tests/test_models.py
from youtube_idea_generator_crew.crew import VideoIdea, ResearchItem

def test_video_idea_validation():
    idea = VideoIdea(
        score=8,
        video_title="Test",
        description="Description",
        video_id="123",
        comment_id="456",
        research=[]
    )
    assert idea.score == 8
```

#### 2. Integration Tests

**Test Full Workflow:**
```python
# tests/test_integration.py
def test_crew_execution():
    from youtube_idea_generator_crew.crew import YoutubeIdeaGeneratorCrew

    inputs = {"comments": '[{"video_title":"Test","comment":"Make a video","video_id":"1","comment_id":"1"}]'}

    # Mock OpenAI and YouTube APIs
    with patch('openai.ChatCompletion.create'), \
         patch('requests.get'):

        crew = YoutubeIdeaGeneratorCrew().crew()
        result = crew.kickoff(inputs=inputs)

        assert result is not None
```

#### 3. Test Data

**Create `tests/fixtures/sample_comments.json`:**
```json
[
  {
    "video_title": "Test Video",
    "comment": "Please make a video about X",
    "video_id": "test-123",
    "comment_id": "comment-456"
  }
]
```

#### 4. Running Tests

**Setup:**
```bash
uv pip install pytest pytest-cov
```

**Execute:**
```bash
pytest tests/ -v
pytest tests/ --cov=youtube_idea_generator_crew
```

---

## Common Tasks

### Task: Add Support for File Input

**Current state:** Comments hardcoded in main.py
**Goal:** Accept JSON file path as argument

**Implementation:**
```python
# main.py
import sys
import json

def run():
    if len(sys.argv) < 2:
        print("Usage: crewai run <comments.json>")
        sys.exit(1)

    with open(sys.argv[1]) as f:
        comments = f.read()

    inputs = {"comments": comments}
    result = YoutubeIdeaGeneratorCrew().crew().kickoff(inputs=inputs)

    # Save output
    output_file = "video_ideas_output.json"
    with open(output_file, 'w') as f:
        json.dump(result.dict(), f, indent=2)

    print(f"Results saved to {output_file}")
```

### Task: Add a New Research Source

**Goal:** Research on Reddit in addition to YouTube

**Steps:**

1. **Create Reddit tool** (`tools/SearchRedditTool.py`):
```python
from crewai.tools import BaseTool
import praw  # Reddit API wrapper

class RedditSearchTool(BaseTool):
    name: str = "Reddit Search"
    description: str = "Searches Reddit for posts about a topic"

    def _run(self, query: str) -> str:
        reddit = praw.Reddit(
            client_id=os.getenv("REDDIT_CLIENT_ID"),
            client_secret=os.getenv("REDDIT_CLIENT_SECRET"),
            user_agent="youtube-idea-generator"
        )

        results = []
        for post in reddit.subreddit("all").search(query, limit=5):
            results.append({
                "title": post.title,
                "score": post.score,
                "url": post.url
            })

        return str(results)
```

2. **Update research agent** in `crew.py`:
```python
@agent
def research_agent(self) -> Agent:
    return Agent(
        config=self.agents_config["research_agent"],
        tools=[
            YoutubeVideoSearchAndDetailsTool(),
            RedditSearchTool()  # Add new tool
        ],
        verbose=True
    )
```

3. **Update task description** in `config/tasks.yaml`:
```yaml
research_video_ideas_task:
  description: >
    Research on YouTube AND Reddit for similar content.
    For each idea, search both platforms and gather metrics.
```

### Task: Change to Parallel Processing

**Current:** Sequential (one task at a time)
**Goal:** Run multiple tasks in parallel

**Implementation:**
```python
# crew.py
@crew
def crew(self) -> Crew:
    return Crew(
        agents=self.agents,
        tasks=self.tasks,
        process=Process.parallel,  # Changed from sequential
        verbose=True
    )
```

**Note:** Parallel processing requires tasks to be independent. In this project, tasks depend on previous outputs, so this isn't suitable unless you redesign the workflow.

### Task: Add Cost Tracking

**Goal:** Log API costs for each run

**Implementation:**
```python
# main.py
import time
from datetime import datetime

def run():
    start_time = time.time()
    start_tokens = 0  # Would need OpenAI callback to track actual tokens

    inputs = {"comments": ...}
    result = YoutubeIdeaGeneratorCrew().crew().kickoff(inputs=inputs)

    end_time = time.time()
    duration = end_time - start_time

    # Log run metadata
    metadata = {
        "timestamp": datetime.now().isoformat(),
        "duration_seconds": duration,
        "comments_processed": len(json.loads(inputs["comments"])),
        "ideas_generated": len(result.video_ideas)
    }

    with open("run_log.json", "a") as f:
        f.write(json.dumps(metadata) + "\n")
```

### Task: Switch to Local LLM (Ollama)

**Goal:** Use local LLM instead of OpenAI API

**Implementation:**
```python
# crew.py
from langchain_community.llms import Ollama

@agent
def comment_filter_agent(self) -> Agent:
    return Agent(
        config=self.agents_config["comment_filter_agent"],
        llm=Ollama(model="llama2"),  # Specify local model
        verbose=True
    )
```

**Note:** Remove OpenAI dependency and ensure Ollama is running locally.

---

## Troubleshooting

### Error: Missing API Keys

**Symptom:**
```
Error: OPENAI_API_KEY environment variable not set
```

**Solution:**
```bash
# Create .env file
cat > .env << EOF
OPENAI_API_KEY=sk-proj-...
YOUTUBE_API_KEY=AIza...
EOF

# Load in shell (if not using python-dotenv)
export $(cat .env | xargs)
```

### Error: YouTube API Quota Exceeded

**Symptom:**
```
googleapiclient.errors.HttpError: 429 quotaExceeded
```

**Solution:**
- YouTube API has daily quota (default: 10,000 units)
- Each search = 100 units, each video detail = 1 unit
- Wait 24 hours for quota reset
- Or request quota increase in Google Cloud Console

**Mitigation:**
```python
# Add caching in SearchYouTubeTool.py
import json
from pathlib import Path

def _run(self, query: str) -> str:
    cache_file = Path(f".cache/{query}.json")
    if cache_file.exists():
        return cache_file.read_text()

    result = # ... actual API call

    cache_file.parent.mkdir(exist_ok=True)
    cache_file.write_text(result)
    return result
```

### Error: Crew Execution Hangs

**Symptom:** Process runs indefinitely without output

**Possible causes:**
1. LLM not responding (OpenAI API issue)
2. Infinite loop in agent reasoning
3. Tool execution timeout

**Debugging:**
```python
# Add timeout to crew
import signal

def timeout_handler(signum, frame):
    raise TimeoutError("Crew execution timed out")

signal.signal(signal.SIGALRM, timeout_handler)
signal.alarm(300)  # 5 minute timeout

try:
    result = crew.kickoff(inputs=inputs)
except TimeoutError:
    print("Execution timed out - check agent logs")
```

### Error: Pydantic ValidationError

**Symptom:**
```
pydantic.error_wrappers.ValidationError: 1 validation error for VideoIdea
score
  field required (type=value_error.missing)
```

**Cause:** LLM output doesn't match expected Pydantic schema

**Solution:**
1. **Improve task description** in `config/tasks.yaml` to be more explicit about output format
2. **Add examples** showing exact JSON structure
3. **Use stricter LLM prompting:**

```yaml
score_video_ideas_task:
  expected_output: >
    Return ONLY valid JSON matching this exact schema:
    {
      "video_ideas": [
        {
          "score": 8,
          "video_title": "...",
          "description": "...",
          "video_id": "...",
          "comment_id": "...",
          "research": [...]
        }
      ]
    }
```

### Error: ImportError for crewai

**Symptom:**
```
ModuleNotFoundError: No module named 'crewai'
```

**Solution:**
```bash
# Install dependencies
uv pip install -e .

# Or manually
uv pip install "crewai[tools]>=0.76.9,<1.0.0"
```

---

## Do's and Don'ts

### ✅ Do's

1. **Always use Pydantic models** for structured data
   - Prevents data corruption
   - Makes debugging easier
   - Enables type checking

2. **Include examples in task descriptions**
   - Shows LLM exactly what output format you expect
   - Reduces validation errors

3. **Test tools independently** before integrating
   - Create standalone scripts to test YouTube API
   - Verify API keys work before adding to crew

4. **Use verbose logging** during development
   - Set `verbose=True` on agents and crew
   - Helps debug agent reasoning

5. **Pin dependencies** in `pyproject.toml`
   - Prevents breaking changes from crewAI updates
   - Current: `crewai[tools]>=0.76.9,<1.0.0`

6. **Validate environment variables** at startup
   ```python
   required_vars = ["OPENAI_API_KEY", "YOUTUBE_API_KEY"]
   missing = [v for v in required_vars if not os.getenv(v)]
   if missing:
       raise EnvironmentError(f"Missing: {missing}")
   ```

7. **Handle API errors gracefully**
   ```python
   try:
       response = requests.get(url)
       response.raise_for_status()
   except requests.exceptions.HTTPError as e:
       return f"API error: {str(e)}"
   ```

8. **Document breaking changes** in git commits
   - If changing Pydantic models, note in commit message
   - Update this CLAUDE.md file

### ❌ Don'ts

1. **Don't hardcode credentials**
   - Never commit API keys
   - Always use environment variables
   - Keep `.env` in `.gitignore`

2. **Don't modify crewAI auto-generated properties**
   - `self.agents` and `self.tasks` are auto-populated
   - Use decorators (`@agent`, `@task`) instead of manual lists

3. **Don't skip Pydantic validation**
   - If tempted to use `dict` instead of models, resist
   - Type safety prevents bugs downstream

4. **Don't ignore YAML indentation**
   - YAML is whitespace-sensitive
   - Use 2 spaces consistently
   - Test YAML syntax: `python -c "import yaml; yaml.safe_load(open('file.yaml'))"`

5. **Don't use blocking I/O in tools** (if possible)
   - Prefer async operations for network calls
   - Or use threading for concurrent tool calls

6. **Don't change task order without understanding dependencies**
   - Sequential process means each task uses previous output
   - Reordering will break data flow

7. **Don't assume LLM output is valid**
   - Always validate with Pydantic
   - Add try/except around crew.kickoff()

8. **Don't forget to update documentation** when changing:
   - Agent roles or capabilities
   - Task descriptions
   - Required environment variables
   - Dependencies

9. **Don't remove `verbose=True` in production** without adding alternative logging
   - Silent failures are hard to debug
   - Consider using proper logging module

10. **Don't mix crewAI versions**
    - If updating crewAI, test thoroughly
    - Breaking changes are common in pre-1.0 versions

---

## Additional Resources

### crewAI Documentation

- **Official Docs:** https://docs.crewai.com
- **GitHub:** https://github.com/joaomdmoura/crewai
- **Discord:** https://discord.com/invite/X4JWnZnxPb

### API Documentation

- **OpenAI API:** https://platform.openai.com/docs
- **YouTube Data API v3:** https://developers.google.com/youtube/v3

### Related Tools

- **Pydantic:** https://docs.pydantic.dev
- **UV Package Manager:** https://docs.astral.sh/uv/
- **Python Dotenv:** https://pypi.org/project/python-dotenv/

---

## Maintenance

### Updating This Guide

When making significant changes to the codebase:

1. Update relevant sections in this CLAUDE.md
2. Add new troubleshooting entries if you encounter issues
3. Document new conventions or patterns
4. Add examples for new workflows

### Version History

| Date | Version | Changes |
|------|---------|---------|
| 2025-11-17 | 1.0.0 | Initial creation covering base implementation |

---

## Quick Reference

### Commands

```bash
# Install dependencies
uv pip install -e .
crewai install

# Run crew
crewai run
python -m youtube_idea_generator_crew.main

# Train crew
python -m youtube_idea_generator_crew.main train <iterations> <filename>

# Replay task
python -m youtube_idea_generator_crew.main replay <task_id>

# Test with specific model
python -m youtube_idea_generator_crew.main test <iterations> <model_name>
```

### File Locations

```bash
# Agents: src/youtube_idea_generator_crew/config/agents.yaml
# Tasks:  src/youtube_idea_generator_crew/config/tasks.yaml
# Models: src/youtube_idea_generator_crew/crew.py (lines 12-28)
# Tools:  src/youtube_idea_generator_crew/tools/
# Entry:  src/youtube_idea_generator_crew/main.py
```

### Environment Variables

```bash
OPENAI_API_KEY=sk-proj-...    # OpenAI API key
YOUTUBE_API_KEY=AIza...       # Google Cloud YouTube API key
```

---

## Contact

For questions about this codebase or crewAI in general:
- Check crewAI documentation: https://docs.crewai.com
- Join crewAI Discord: https://discord.com/invite/X4JWnZnxPb
- Review this repository's UPDATES.md for project status

---

*This guide is maintained alongside the codebase. Last updated: 2025-11-17*
