# LangChain, LangGraph, LangSmith & Ollama

A collection of hands-on notebooks and examples exploring **LangChain**, **LangGraph**, **LangSmith**, and local LLM inference with **Ollama**.

## Repository Structure

```text
.
└── Section-1/
    └── Basics.ipynb    # Basic LLM setup with Ollama, simple StateGraph, and conditional edges
```

## Contents

### Section 1: Basics ([`Section-1/Basics.ipynb`](Section-1/Basics.ipynb))
- **Basic LLM Setup**: Configuring `ChatOllama` (`gemma4:e2b`) against a local Ollama server (`http://localhost:11434`).
- **Simple LangGraph Workflow**: Defining a `TypedDict` `State`, building a `StateGraph` with nodes and edges (`START` -> `node_1` -> `node_2` -> `END`), visualizing the graph, and invoking it.
- **Conditional Edges**: Routing graph execution dynamically between nodes using conditional edge logic.

## Prerequisites

- Python 3.10+
- [Ollama](https://ollama.com/) running locally on `http://localhost:11434` with the `gemma4:e2b` model pulled:
  ```bash
  ollama pull gemma4:e2b
  ```
- Python packages:
  ```bash
  pip install langgraph langchain-ollama typing-extensions jupyter
  ```

## Usage

1. Clone the repository:
   ```bash
   git clone https://github.com/vineeshLee/LangChain_langraph_langSmith_ollama.git
   cd LangChain_langraph_langSmith_ollama
   ```
2. Start Jupyter Notebook or JupyterLab and open `Section-1/Basics.ipynb`:
   ```bash
   jupyter notebook Section-1/Basics.ipynb
   ```
