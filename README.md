# LangChain Models

A collection of learning examples covering language models, chat models and text embeddings.

## Contents

- `1.LLMS/` — language model examples
- `2.ChatModels/` — chat model examples
- `3.EmbeddedModels/` — embedding model examples
- `test.py` — prints installed LangChain version

## Getting started

Create a Python virtual environment and install the dependencies from the repository root:

```bash
python -m venv .venv
# Activate the environment for your operating system.
python -m pip install -r requirements.txt
```

For examples using a hosted model, configure the appropriate provider credential in your local environment (for Hugging Face, `HUGGINGFACEHUB_API_TOKEN`; for OpenAI, `OPENAI_API_KEY`). Never commit API keys. Model access and support depend on the provider.

Run `python test.py` to check the installation, then explore the example directories.

## Scope

This is a learning and experimentation repository, not a production package. Dependency and model versions may need adjustment.
