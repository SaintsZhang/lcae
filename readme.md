The steps to create a new virtual environment for a langchain project
1. Open a new folder, and create requirements.txt, and then publish it to GitHub
2. Select Python 3.12.6 (/usr/local/bin/python3)
3. Create a new virtual environment: python3 -m venv lcae_venv; then activate it: source venvlcae/bin/activate
4. Install the required libraries: pip install -r requirements.txt
5. Install uv, pip install uv
6. uv run python env_utils.py
7. uv run jupyter lab
8. uv run langgraph dev