# Python Code Style Guide

This guide summarizes our Python code style conventions.

## General Style

### Follow [PEP 8](https://peps.python.org/pep-0008/) unless otherwise specified

#### Bad

```python
total=a+b
if(total>10):
    print("Total is large")
```

#### Good

```python
total = a + b

if total > 10:
    print("Total is large")
```

### Use meaningful variable and function names

#### Bad

```python
def f(x):
    return sum(x)/len(x)
```

#### Good

```python
def calculate_average(scores: list[int]) -> float:
    """Calculate the average of a list of scores."""
    return sum(scores) / len(scores)
```

### Keep functions short and focused

#### Bad

```python
def process(data, filename):
    with open(filename, "w") as f:
        f.write(data)
    print("Saved!")
    # ... more unrelated logic ...
```

#### Good

```python
def save_to_file(data: str, filename: str) -> None:
    """Save data to a file."""
    with open(filename, "w") as f:
        f.write(data)
```

## Docstrings

- Every function and method must have a docstring.
- The docstring should:
  - Start with a brief summary.
  - Optionally, follow with a more detailed description.
  - **Mention every argument** and its effect, but **do not** use a separate `Args` section.
  - Use double backticks (` ``some_code`` `) for parameter names and other inline code.
  - For cross-references to other symbols, use Sphinx roles such as `` :py:class:`SomeClass` ``.
  - Include [doctests](https://docs.python.org/3/library/doctest.html) when possible.

**Example:**

```python
def my_function(arg1: int, arg2: str) -> float:
    """Briefly describe what the function does.

    Then go on and describe it in detail. Make sure to mention what
    ``arg1`` does and also what the effect of ``arg2`` is.

    We also really like doctests. First, they are tested. Second,
    they directly showcase some examples:

    >>> my_function(5, "hey")
    hey
    8.14
    """
    print(arg2)
    return 3.14 + arg1
```

## Type Hints

- Use [type hints](https://docs.python.org/3/library/typing.html) wherever possible for function arguments and return values.
- Type hints improve readability and help with editor support, but we **do not** require type checking as part of CI or development.

## Linting

- We use [ruff](https://docs.astral.sh/ruff/) with sensible, project-wide rules to enforce code style and catch common issues.
- `ruff` should run automatically as part of our pre-commit hooks to enforce code style on every commit.

For any questions, refer to this guide.
