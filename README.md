# Text-to-Math-Agent
Tool-augmented reasoning agent converting natural-language word problems into structured, verified step-by-step mathematical solutions.

# Stateful Step-by-Step Math Reasoning Agent

Tool-augmented reasoning agent that parses natural-language math problems—arithmetic word problems, percentages, and simple linear algebra—breaks them into verified steps, and preserves multi-turn context in Streamlit.

## Architecture & Key Components
- **Agent Orchestration:** LangChain tool-calling agent (`create_tool_calling_agent` + `AgentExecutor`) with `MessagesPlaceholder` for `chat_history` and `agent_scratchpad`.
- **Calculation Tools:**
  - `math_calculator`: AST-validated arithmetic evaluator (`safe_math_eval`) blocking arbitrary code execution and handling division-by-zero / syntax errors.
  - `percentage_helper`: Computes percentage ratios safely.
- **LLM Backend:** `ChatGroq` (`openai/gpt-oss-20b` with automatic model resolution and `temperature=0.0`).
- **Session Memory (`app.py`):** Stores display turns (`math_turns`) and LangChain messages (`lc_history`) inside `st.session_state` across reruns.

## Project Structure
```text
.
├── math_agent_core.py   # Tools, AST evaluator, and agent builder
└── app.py               # Streamlit chat UI with st.session_state memory

