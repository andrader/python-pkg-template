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

## Usage

To generate a new project from this template, ensure you have `uv` and `copier` installed, then run:

```bash
uvx copier copy https://github.com/andrader/python-pkg-template.git path/to/your-project
cd path/to/your-project
git init -b main
```

### Prompts

Copier will ask you several questions to customize your project:

1. **Project Name**: The display name of your project.
2. **Package Name**: The Python package name (slugified).
3. **Description**: A short description of the project.
4. **Author Details**: Your name and email.
5. **Optional Features**: Toggle on/off Documentation, Type Checking, Semantic Release, GitHub Workflows, CLI setup, Commitizen, and the FastAPI API.

## Development

After generating the project, follow the `CONTRIBUTING.md` instructions within the generated folder to set up your development environment:

```bash
just setup
git add .
git commit -m "chore: initial commit"
```

Run all quality checks:

```bash
just qa
```
