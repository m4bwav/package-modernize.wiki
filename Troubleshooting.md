Errors a missing or wrong prerequisite gives, and their fixes.

## Git and Bash

- **`'git' is not recognized`** or **`git: command not found`.** See [Install Git](Install-Git), then open a new terminal.
- **`'bash' is not recognized`, or a `.sh` script opens in an editor** (Windows). Run the scripts from Git Bash, or as `bash script.sh`. Git for Windows installs Bash ([Install Git](Install-Git)).

## GitHub CLI

- **`gh: command not found`.** See [Install the GitHub CLI](Install-GitHub-CLI).
- **`HTTP 401` or `To get started with GitHub CLI, please run: gh auth login`.** Sign in ([Sign in](Install-GitHub-CLI#sign-in)).
- **`HTTP 403` or `404` on a repository you own.** The `gh` login is a different account, or the token lacks a scope. Check `gh auth status`.

## Python and Node

- **`python` or `node` not found.** See [Install Python](Install-Python) or [Install Node](Install-Node). On macOS and Linux, use `python3`.
- **`No module named 'PIL'` from `make-icon.py`.** Run `python -m pip install pillow`. The other scripts need no packages.

## .NET

- **`'dotnet' is not recognized`.** Only NuGet packages need it ([Install .NET](Install-DotNet)).

## uv

- **`uvx: command not found` from `lint-workflows.sh`.** zizmor runs through uv. Install uv from <https://docs.astral.sh/uv/getting-started/installation/>; the other linters still run.
