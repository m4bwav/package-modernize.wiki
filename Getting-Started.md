New to this? Do these in order, skipping any you already have.

1. Git, with Git Bash on Windows ([Install Git](Install-Git)). Most scripts are Bash scripts.
2. The GitHub CLI, signed in to the account that owns the package's repository ([Install the GitHub CLI](Install-GitHub-CLI)).
3. Python 3.9 or later ([Install Python](Install-Python)) and Node.js 22 or later ([Install Node](Install-Node)).
4. For a NuGet package: the .NET SDK ([Install .NET](Install-DotNet)). For npm packages, Node is enough.
5. The plugin, as below.

Stuck? See [Troubleshooting](Troubleshooting).

## Install

From a clone, as in the README (not run for this wiki):

<!-- snippets: skip (install commands change the agent setup) -->
```sh
git clone https://github.com/m4bwav/package-modernize
claude plugin marketplace add ./package-modernize
claude plugin install package-modernize@package-modernize
```

Other agents can read `skills/package-modernize/SKILL.md` directly.

## Check the tools

Each of these should print a version:

```sh
git --version
gh --version
python --version
node --version
```

On the PC that checked this page, on 2026-12-06:

```text
git version 2.55.0.windows.3
gh version 2.100.0 (2026-09-03)
Python 3.14.6
v24.18.0
```

## First run

In the package's repository, ask the agent to modernize it, for example "modernize this package and release it". The skill starts with a survey and a baseline and asks before anything that changes the registry or the repository's settings. `lint-workflows.sh` downloads its own pinned tools (actionlint, shellcheck) on first use; zizmor runs through `uvx` when [uv](https://docs.astral.sh/uv/) is installed.
