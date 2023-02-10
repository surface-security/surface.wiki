In this page, you can find the coding guidelines to contribute to the project. Even though some of these may seem difficult and not worthy it, making the contributions look-a-like and predictable does wonders in the code review tasks.

1. Use [Black](https://github.com/psf/black) so we don't have to discuss code style.
    - [Multiple text editors / IDEs](https://black.readthedocs.io/en/stable/editor_integration.html) support Black already.
    - Run `pre-commit install` after you install developer requirements to use [pre-commit](https://pre-commit.com/) (it runs black, ruff and two other pre-commit hooks for you on every new commit).
1. Use Python 3's [f-strings](https://www.python.org/dev/peps/pep-0498/) to format strings all the time. Prettier and nicer to understand.
    - **Except** when using the `logging` framework to log errors or exceptions. In those cases, keep the old printf (`"%s", foo`) style, passing the variables as arguments. This helps grouping errors in application performance monitoring tools.
    - This applies **specifically** to `self.log_exception()` and  `self.log_error()` calls in commands.
    - The other log calls (`self.log`, `self.log_warning` and the same with `logging`) are optional because these print to stdout only.
1. Never use bare `except:`. Always use a specific exception or as last resort `except Exception:`
    - Inside an `exception` block, use `logger.exception()` or `self.log_exception()`. Avoid `log_error` because the full stack trace will not be used.
    - There's no need to catch exceptions with `exception Exception as e` when calling `log_exception` because the exception context is automatically sent.
1. **Avoid** `import *`. Follow [PEP 8](https://www.python.org/dev/peps/pep-0008/#imports) and/or use [isort](https://github.com/timothycrosley/isort).
1. **Never** push code or files that contain sensitive data in them, whether that's passwords, tokens, API keys, personal identifiable information and so on. Case in point, **never** push your `local.env` to GitHub, nor store secrets in GitHub code (maybe in GitHUb's native secret's manager, if that's your choice).
1. Write code comments to explain the why or explain what is not obvious. Do not overuse them.
1. Write [unit tests](https://docs.djangoproject.com/en/2.1/topics/testing/). We use [pytest](https://docs.pytest.org/en/latest/).
    - Long term goal: have high coverages in the future and start writing some integration and end-to-end tests.
1. Use [type hints](https://docs.python.org/3/library/typing.html) if you are feeling adventurous.
    - Long term goal: run `mypy` on Surface code and enforce no errors.