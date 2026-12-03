# openai-prompt-engineering

Practice material for OpenAI prompt engineering. The repository contains a small helper module and a notebook.

- `guidelines_for_prompting.py` — loads `OPENAI_API_KEY` from a local `.env` file and exposes `get_completion(prompt, model="gpt-3.5-turbo")` using the official `openai` Chat Completions API (`temperature=0`).
- `OpenAI-Prompt-Engineering.ipynb` — companion notebook for the same topic.

## Requirements

- Python 3
- An OpenAI API key
- Packages listed in `requirements.txt`: `openai` and `python-dotenv`

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

## How to run

Create a `.env` file in the repository root (the file is ignored by git):

```
OPENAI_API_KEY=your-openai-api-key
```

Then either import the helper in a Python shell or open the notebook:

```bash
python -c "from guidelines_for_prompting import get_completion; print(get_completion('Say hello in one sentence.'))"
jupyter notebook OpenAI-Prompt-Engineering.ipynb
```

Do not commit the `.env` file or print the API key.
