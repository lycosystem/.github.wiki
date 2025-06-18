Below follow some explanations on hat initial setup needs to be done when one wants to develop and contribute to a code base.

## Machine-Wide Setup

The fundamental requirements for any development machine include [git], [Python], and some way of managing virtual environments.

One great way of managing *both* [Python] and virtual environments is to use the amazing tool [uv]. In this document, we will assume you have [uv] installed.

## Project Setup

### 1. Clone the Repository

To start working on the project, you need to clone the repository and change your working directory. Open your terminal and run:

```bash
git clone <repository-url>
cd <repository-name>
```

Then, immediately switch to the `dev` branch, where all development happens:

```bash
git switch dev
```

### 2. Create a Virtual Environment

Using [uv], this step is as simple as:

```bash
uv venv
source .venv/bin/activate
uv sync --all-extras
```

### 3. Setup Pre-Commit Hooks

To ensure code quality and consistency, we use pre-commit hooks. These hooks will automatically run checks before you commit your changes.

The tool [pre-commit] should have already been installed as part of the `uv sync --all-extras` command.

To set up the pre-commit hooks, run:

```bash
pre-commit install
```

> [!NOTE]
> From time to time it might make sense to update the pre-commit hooks. You can do this by running:
>
> ```bash
> pre-commit autoupdate
> ```
>
> Then, don't forget to commit the changes that were made to the `.pre-commit-config.yaml` file.

[git]: https://git-scm.com/
[Python]: https://www.python.org/
[uv]: https://astral.sh/uv/
[pre-commit]: https://pre-commit.com/
