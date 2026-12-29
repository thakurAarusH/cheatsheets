# Python virtual environments

A virtual environment keeps one project's packages apart from the rest of your computer.

| I want to... | Command |
|---|---|
| create one | `python -m venv .venv` |
| turn it on in Windows PowerShell | `.venv\Scripts\Activate.ps1` |
| turn it on in macOS or Linux | `source .venv/bin/activate` |
| install a project's packages | `python -m pip install -r requirements.txt` |
| save the packages I have now | `python -m pip freeze > requirements.txt` |
| turn it off | `deactivate` |

Check which Python is running:

```
python -c "import sys; print(sys.prefix != sys.base_prefix)"
```

It prints `True` inside a virtual environment.

Add `.venv/` to `.gitignore`. If the environment breaks, delete the folder and create it again.
