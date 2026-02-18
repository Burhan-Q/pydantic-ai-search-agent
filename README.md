## Web Research Agent

This project uses [pydantic-ai](https://ai.pydantic.dev) to run a minimal multi-agent workflow for web research. The pipeline includes a planning coordinator, concurrent research specialists equipped with the built-in `WebSearchTool`, and a validator that approves or rejects each finding with structured feedback.

### Installation

```bash
uv sync  # or: pip install -e .
```

### Configuration

- Provide any required API keys for the LLM provider and `WebSearchTool` through the environment. For OpenAI models, export `OPENAI_API_KEY`. The web search backend is automatically handled by the provider when available.
- Optional environment variables: `COORDINATOR_MODEL`, `RESEARCH_MODEL`, `VALIDATOR_MODEL` (defaults align with OpenAI Responses models such as `gpt-5`, `o4-mini-deep-research`, and `gpt-4o-mini`). Ensure your account has access to these models and the OpenAI web search preview capability.

### Usage

```bash
python main.py "Outline the latest breakthroughs in quantum error correction"
```

Run without arguments to be prompted interactively. The script prints validated findings together with cited sources once the coordinator concludes that sufficient evidence is collected.
