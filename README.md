# my-agent-demo

## Overview

`my-agent-demo` is a lightweight demonstration of an autonomous AI agent built with the OpenAI API. It showcases how to structure prompts, manage tool usage, and handle conversational flows in a modular, extensible way. The project is intentionally minimal so that developers can quickly understand the core concepts and extend the agent for their own use‑cases.

## Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/yourusername/my-agent-demo.git
   cd my-agent-demo
   ```
2. **Create a virtual environment** (recommended)
   ```bash
   python -m venv venv
   source venv/bin/activate   # On Windows use `venv\\Scripts\\activate`
   ```
3. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```
4. **Set up OpenAI credentials**
   ```bash
   export OPENAI_API_KEY=your_openai_api_key   # On Windows: set OPENAI_API_KEY=your_openai_api_key
   ```

## Usage Examples

### Running the interactive demo
```bash
python -m my_agent_demo
```
You will be dropped into a REPL where you can type natural‑language commands and watch the agent reason, call tools, and respond.

### Using the agent programmatically
```python
from my_agent_demo.agent import Agent

agent = Agent()
response = agent.run("Summarize the latest news about AI.")
print(response)
```

### Adding a custom tool
1. Create a new file in `my_agent_demo/tools/` implementing a `Tool` subclass.
2. Register the tool in `my_agent_demo/__init__.py`.
3. The agent will automatically discover and use the new tool when appropriate.

## Contribution Guidelines

We welcome contributions! Please follow these steps:

1. **Fork the repository**.
2. **Create a feature branch**:
   ```bash
   git checkout -b feature/your-feature-name
   ```
3. **Make your changes** and ensure the test suite passes (if applicable).
4. **Commit with a clear message**.
5. **Push to your fork** and open a Pull Request against the `main` branch.
6. **Fill out the PR template** – describe what the change does, why it’s needed, and any relevant screenshots or logs.

### Code Style
- Follow PEP 8.
- Run `ruff`/`black` before committing.
- Add or update documentation strings for any new public functions or classes.

### Reporting Issues
If you encounter a bug or have a feature request, please open an issue with a clear description, steps to reproduce, and any relevant logs.

---

*Happy hacking!*
