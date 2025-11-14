# Project Setup

This project uses a Python virtual environment (`venv`) to isolate dependencies. Follow the steps below using a Bash-compatible shell on Windows (e.g., Git Bash) to install Python packages and manage the virtual environment.

## 1. Create the virtual environment
```bash
python3 -m venv venv
```
This command creates a folder named `venv` that holds the isolated Python interpreter and dependencies.

## 2. Activate the virtual environment (Bash on Windows)
```bash
source venv/Scripts/activate
```
After activation, your shell prompt will usually show `(venv)` to indicate that the environment is active.

### Alternative: WSL/Linux Bash
If you are running the commands from WSL or any Unix-like environment, activate with:
```bash
source venv/bin/activate
```

## 3. Install project dependencies (if any)
Once the environment is active, install requirements as needed, for example:
```bash
pip install -r requirements.txt
```

### Install the Kaggle CLI
While testing Kaggle workflows in VS Code, install the Kaggle CLI inside the active virtual environment:
```bash
python -m pip install --upgrade pip
python -m pip install kaggle
kaggle --version
```
The `kaggle --version` command confirms the installation succeeded.

### Test the Kaggle CLI
With the API key in `~/.kaggle/kaggle.json`, run a quick command to ensure authentication works:
```bash
kaggle competitions list
```

```bash
kaggle competitions list -n 5
```
or search datasets:
```bash
kaggle datasets list -s "titanic" -n 5
```
Either command should print results; if not, re-check the API token location and permissions.

## 4. Deactivate the virtual environment
```bash
deactivate
```
This returns the shell to the global Python environment.

Repeat steps 2–4 whenever you work on the project.

Reference to : https://www.kaggle.com/code/webdevbadger/comprehensive-kaggle-workspace-with-vs-code-wsl