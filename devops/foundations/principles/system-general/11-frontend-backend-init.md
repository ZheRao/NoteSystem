# Frontend

Let's establish a clean foundation for `strata-forecast`, following the same engineering conventions as `strata-configuration`.

Since your customized SSH alias `github-growlytics` is already working, we don't need to generate any keys or modify your SSH configuration. 😎

## **1. Clone the new repository**

Use your existing SSH alias and the correct organization name this time. 💀🤣

```bash
cd ~/projects

git clone git@github-growlytics:growlytics-inc/strata-forecast.git

cd strata-forecast
```

Verify the connection:

```bash
git remote -v
git status

git config user.email "xxx@xxx.com"
git config user.name "xxx"
```

If you created an empty GitHub repository, a warning about cloning an empty repository is perfectly normal.

## **2. Initialize the frontend**

Assuming we are continuing with React, JavaScript and Vite:

```bash
npm create vite@latest . -- --template react
```

If Vite asks about existing files, choose to preserve them. Do not remove the `.git` directory.

Then install the dependencies:

```bash
npm install
```

However, since you already have an established frontend environment in `strata-configuration`, I would inspect its dependencies before installing additional packages.

```bash
cat ../strata-configuration/package.json
```

Reuse the relevant dependencies and versions, particularly your routing and testing infrastructure. There is no need to introduce unnecessary version differences between the two systems.

Verify the frontend:

```bash
npm run dev
```



For a minimal FastAPI backend, the dependencies would be:

```bash
poetry add fastapi uvicorn pydantic

poetry add --group dev pytest httpx
```

If you intend to use Poetry solely for dependency management rather than packaging, add the following under the existing `[tool.poetry]` section in `pyproject.toml`, or create that section if absent:

```toml
[tool.poetry]
package-mode = false
```

Then:

```bash
poetry install
poetry run python --version
poetry env info
```

This should establish a local virtual environment at `backend/.venv`.


## **5. Configure** `.gitignore`

Vite should have generated a `.gitignore` already. Supplement it with the backend exclusions:

```gitignore
# Python
.venv/
__pycache__/
*.py[cod]
.pytest_cache/
.ruff_cache/
.mypy_cache/
.coverage
htmlcov/

# Environment
.env
.env.*
!.env.example

# Local databases
*.db
*.sqlite
*.sqlite3
```

Keep both `poetry.lock` and `package-lock.json` tracked for reproducible installations.

## **6. Verify and establish the initial commit**

From the repository root:

```bash
npm run build

cd backend
poetry check
poetry run python -c "import fastapi; print(fastapi.__version__)"
cd ..
```

Then:

```bash
git status
git add .
git diff --cached --stat
git commit -m "Initialize Strata forecast repository"
git push -u origin HEAD
```


# Backend Inspection - related environment, global dependencies like `poetry` or `jupyter`

Perfect. Before initializing the backend, let's inspect your existing environment so we can reproduce the setup from `strata-configuration` rather than introduce inconsistencies.

## **1. Identify how Poetry and Jupyter were installed**

Run:

```bash
pipx list
```

Then:

```bash
which poetry
poetry --version

which jupyter
which python3.13
python3.13 --version
```

If Poetry or Jupyter was installed through `pipx`, it should appear in the first command's output.

There is no need to reinstall Poetry if it is already available globally.

## **2. Inspect the existing configuration environment**

This is our source of truth.

```bash
cd ~/projects/strata-configuration/backend

poetry env info
poetry run python --version
poetry run python -c "import sys; print(sys._base_executable)"
```

The last command identifies the underlying Python interpreter used to create the virtual environment, rather than the virtual environment's own executable.

Also inspect:

```bash
cat pyproject.toml
poetry config --list
```

We want to establish:

- The exact Python interpreter path and version.
- Whether Poetry uses an in-project `.venv`.
- The existing Python version constraints.
- Dependency groups and package mode.

## **3. Initialize the new backend**

Once we have confirmed the interpreter, proceed with:

```bash
cd ~/projects/strata-forecast

mkdir backend
cd backend

poetry init --name strata-forecast --no-interaction

poetry config virtualenvs.in-project true --local
```

Then explicitly select the same Python interpreter as the configuration system:

```bash
poetry env use /path/to/python3.13
```

Replace the path with the output from `sys._base_executable` in Step 2.

Verify:

```bash
poetry env info
poetry run python --version
```

The expected result, based on your existing setup, is Python 3.13.16 with the virtual environment located at:

```plaintext
/home/zherao/projects/strata-forecast/backend/.venv
```

**For now, I would only execute Steps 1 and 2 and show me the outputs.** We can then initialize Poetry with the correct Python version constraints and dependency conventions.

No unnecessary installations, no global environment modifications, and no accidental Python version discrepancies between the two Strata systems. 😎

# Backend

## **0 Initialize the backend with Poetry**

From the repository root:

```bash
mkdir backend
cd backend

poetry config virtualenvs.in-project true --local
```

We have everything we need. Your existing setup uses:

| Component                | Configuration         |
| ------------------------ | --------------------- |
| Poetry                   | 2.4.0                 |
| Python version manager   | pyenv                 |
| Python                   | 3.13.16               |
| Virtual environment      | Project-local `.venv` |
| Dependency specification | `[project]`           |
| Development dependencies | `[dependency-groups]` |

No global installations or configuration changes are necessary.

## **1. Exit the configuration system's virtual environment**

Your terminal output indicates that you are still inside the configuration system's virtual environment.

```bash
deactivate

cd ~/projects/strata-forecast/backend
```

Verify that no virtual environment is active:

```bash
echo "$VIRTUAL_ENV"
```

It should return an empty line. This is important because we don't want Poetry accidentally using the configuration system's environment.

## **2. Initialize Poetry**

The command you're trying to remember is simply:

```bash
poetry init
```

This interactively generates the default `pyproject.toml` file.

I would use the following selections:

| Prompt                                        | Selection              |
| --------------------------------------------- | ---------------------- |
| Package name                                  | `backend`              |
| Version                                       | `0.1.0`                |
| Description                                   | Leave empty            |
| Author                                        | Your existing identity |
| License                                       | Leave empty            |
| Compatible Python versions                    | `>=3.13`               |
| Define main dependencies interactively        | No                     |
| Define development dependencies interactively | No                     |
| Confirm generation                            | Yes                    |

Alternatively, you can skip the interactive prompts:

```bash
poetry init --name backend --python ">=3.13" --no-interaction
```

## **3. Pin the local Python interpreter**

Since you already use pyenv:

```bash
pyenv local 3.13.16
```

This generates a `.python-version` file in the backend directory.

Then explicitly instruct Poetry to use that interpreter:

```bash
poetry env use /home/zherao/.pyenv/versions/3.13.16/bin/python3.13
```

Your existing Poetry configuration already has `virtualenvs.in-project = true`, so there is no need to configure it again unless the new project overrides it.

Verify:

```bash
poetry env info
poetry run python --version
```

The expected environment path is:

```plaintext
/home/zherao/projects/strata-forecast/backend/.venv
```

## **4. Install the same dependencies**

Let's maintain dependency compatibility with `strata-configuration`.

**Production dependencies:**

```bash
poetry add "fastapi>=0.149.0,<0.150.0" \
           "uvicorn[standard]>=0.54.0,<0.55.0"
```

**Development dependencies:**

```bash
poetry add --group dev \
    "pytest>=9.1.1,<10.0.0" \
    "ipykernel>=7.4.0,<8.0.0" \
    "httpx2>=2.16.0,<3.0.0"
```

These reproduce your existing version constraints, although the exact resolved versions may differ from the configuration system's lockfile.

## **5. Configure pytest**

Append the same pytest configuration to `pyproject.toml`:

```toml
[tool.pytest.ini_options]
pythonpath = ["."]
```

Since we haven't established the backend package structure yet, use:

```bash
poetry install --no-root
```

This installs the dependencies without attempting to install the backend itself as a Python package.

## **6. Final verification**

```bash
poetry check
poetry env info
poetry show --tree
poetry run python --version
poetry run pytest --version
```


Track `.python-version`, `pyproject.toml` and `poetry.lock` in Git, but exclude `.venv/`.

That's it. No additional architectural decisions necessary tonight. We are simply reproducing the established engineering environment from `strata-configuration`.

**Consistency, reproducibility, and isolation.** 😎