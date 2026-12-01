# Setup
 
How to get this project running on a new computer (Mac or Windows) after cloning
the repo. Python packages are managed with [uv](https://docs.astral.sh/uv/), so the
whole environment can be rebuilt from `pyproject.toml` and `uv.lock` with a single
command. The steps below also cover keeping the environment in sync across machines.

> All code in this document should be run in the Terminal, unless otherwise specified.

# Project overview

This repository contains Daniela Palleschi's personal scripts for the ZAS Pythong Working Group.

- Daniela's GitHub repo: [https://github.com/daniela-palleschi/zas_python_wg](https://github.com/daniela-palleschi/zas_python_wg)
- ZAS Pyton WG repo: [https://github.com/sarkadava/ZAS_Python_WG](https://github.com/sarkadava/ZAS_Python_WG)

## uv compared to other workflows

`uv` (2024) is the shiny new tool for managing Python environments. `pip` (2008) with `venv` (2012) is the
standard built-in approach, and `conda` (2012) has long been popular in data science. 
The table shows how they compare to `uv` in project workflow and structure, alongside
R Projects for anyone coming from that angle.

|                         | **uv**                       | **pip + venv**                      | **conda**                               | **R (.Rproj + renv)**            |
|-------------------------|------------------------------|-------------------------------------|-----------------------------------------|----------------------------------|
| Project file            | `pyproject.toml`             | none                                | none                                    | `project.Rproj`                  |
| Create environment      | `uv sync` (automatic)        | `python -m venv .venv`              | `conda create -n myenv`                 | `renv::init()`                   |
| Add a package           | `uv add pkg`                 | `pip install pkg`                   | `conda install pkg`                     | `install.packages("pkg")`        |
| Record dependencies     | automatic                    | `pip freeze > requirements.txt`     | `conda env export > environment.yml`    | `renv::snapshot()`               |
| Dependency file(s)      | `pyproject.toml` + `uv.lock` | `requirements.txt`                  | `environment.yml`                       | `renv.lock`                      |
| Restore on new machine  | `uv sync`                    | `pip install -r requirements.txt`   | `conda env create -f environment.yml`   | `renv::restore()`                |
| Manages Python/R itself | yes                          | no                                  | yes                                     | no                               |
| Where env lives         | `.venv/` in project          | `.venv/` in project                 | central conda folder                    | `renv/` in project               |
 
> `.Rproj` marks the project folder and sets the working directory, but doesn't manage
> packages. That's renv's job. Without renv, packages go into your global R library
> and aren't recorded anywhere. *All `renv` commands should be run in the Console, not the Terminal*
 
## Setting up on a new machine
 
### 1. Check for uv / install it (once per machine)
 
First check whether uv is already installed:
 
```bash
uv --version
```
 
If this prints a version number, skip to step 2. If you get "command not found"
(or "not recognized" on Windows), install it:
 
**Mac**
 
```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
```
 
**Windows (PowerShell)**
 
```powershell
powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"
```
 
Then close and reopen the terminal and run `uv --version` again to confirm.
 
### 2. Clone the repo
 
In Positron: Ctrl/Cmd+Shift+P → **Workspaces: New Folder from Git…** and paste the repo URL.
 
Or in the terminal:
 
```bash
cd ~/GitHub
git clone https://github.com/daniela-palleschi/REPO-NAME.git
cd REPO-NAME
```
 
> If Git features are greyed out in Positron, the folder is probably in Restricted Mode.
> Run **Workspaces: Manage Workspace Trust** and click **Trust**.
 
### 3. Create the environment
 
> **Make sure you're not in a conda environment.** If your terminal prompt starts with
> `(base)` or another env name, conda is active and can interfere with which Python
> uv picks up. Run `conda deactivate` first. To stop conda activating automatically in
> every new terminal, run once: `conda config --set auto_activate false`
 
From the project folder:
 
```bash
uv sync
```
 
This creates `.venv/` and installs the exact package versions from `uv.lock`
(and the right Python version, if it isn't installed yet).
 
### 4. Select the interpreter in Positron
 
Click the interpreter picker (top right) and choose the one in `.venv`.
 
## Keeping things in sync
 
- **Pull before starting work**, commit and push when done.
- Add or remove packages with uv, not pip:
```bash
uv add pandas
uv remove pandas
```
 
  This updates `pyproject.toml` and `uv.lock`. Commit both.
- On the other machine, after pulling: run `uv sync`.
- Run scripts without activating the venv: `uv run script.py`.
- `.venv/` is not committed (it's in `.gitignore`); each machine builds its own.
 