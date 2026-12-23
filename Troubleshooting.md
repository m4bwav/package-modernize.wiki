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
- **`make-icon.py: Pillow is missing in ...`** (a traceback with `No module named 'PIL'` up to 1.0.2). Run `python -m pip install pillow` with the Python the message names. The other scripts need no packages.
- **`cannot read the Dependabot alerts` from `post-merge-cleanup.sh`.** GitHub refused the request, most often because the alerts are switched off for the repository. The script stops there, because it closes old bot pull requests only when no alert is open. Switch the alerts on with the `gh api` command it prints and run it again after the first scan. Up to 1.0.2 it counted a refused request as zero alerts and went on.

## .NET

- **`'dotnet' is not recognized`.** Only NuGet packages need it ([Install .NET](Install-DotNet)).

## uv

- **`uvx: command not found` from `lint-workflows.sh`.** zizmor runs through uv. Install uv from <https://docs.astral.sh/uv/getting-started/installation/>; the other linters still run.
