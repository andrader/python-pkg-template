# Python Package Template

A [copier](https://github.com/copier-org/copier) template for scaffolding modern, production-ready Python packages.

## Features

- ⚡ **[uv](https://github.com/astral-sh/uv)** for fast dependency management and packaging.
- 🛠 **[just](https://github.com/casey/just)** for automated tasks.
- ✨ **[Ruff](https://github.com/astral-sh/ruff)** for linting and formatting.
- ✅ **[pytest](https://github.com/pytest-dev/pytest)** for testing.
- 🪝 **[prek](https://github.com/j178/prek)** for pre-commit hooks.
- 🏗 **[hatchling](https://hatch.pypa.io/)** as the build backend.
- 🛠 **Optional Features** (via Copier prompts):
    - **[Zensical](https://github.com/zensical/zensical)** documentation setup.
    - **ty** for high-performance type checking.
    - **Python Semantic Release** for automated versioning and changelogs.
    - **GitHub Actions** CI and release workflows.
    - **Typer** CLI entry point boilerplate.
    - **[Commitizen](https://github.com/commitizen-tools/commitizen)** for conventional commits.
    - **[FastAPI](https://fastapi.tiangolo.com/)** API with a health endpoint (off by default).

## Quick Start

You need [uv](https://docs.astral.sh/uv/) and [just](https://just.systems/). `uvx` downloads Copier for you. To generate a new project, run:

```bash
uvx copier copy --trust gh:andrader/python-pkg-template path/to/your-project
```

`--trust` lets the template run commands after generating the files: it creates a git repository, runs `just setup` and commits the result. If the folder is already in a git repository, it skips all of that.

Copier will ask you several questions to customize your project:

1. **Project Name**: The display name of your project.
2. **Package Name**: The Python package name (slugified).
3. **Description**: A short description of the project.
4. **Author Details**: Your name and email.
5. **Optional Features**: Toggle on/off Documentation, Type Checking, Semantic Release, GitHub Workflows, CLI setup, Commitizen, and the FastAPI API.

## Development

See `CONTRIBUTING.md` in the generated folder. Run all quality checks:

```bash
just qa
```

## Updating a project

To bring in later template changes, commit your work, then run this in the project folder:

```bash
uvx copier update --trust
uv lock
```

Copier asks the questions again with your previous answers filled in; add `--defaults` to keep them all. Resolve any conflict markers before running `uv lock`, then run `just qa`, review the diff and commit it, including `uv.lock`.
