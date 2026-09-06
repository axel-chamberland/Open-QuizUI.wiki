# Development

## Repository Structure

The project is written in Python and uses a `pyproject.toml` file for project metadata, dependencies, and test configuration.

```text
Open-QuizUI/
├── src/
│   └── openquizui/    # Main source code
├── tests/             # Test suite
├── examples/          # Examples
├── pyproject.toml     # Project configuration and dependencies
└── README.md
```

## Local Development

Clone the repository:

```bash
git clone https://github.com/axel-chamberland/Open-QuizUI.git
cd Open-QuizUI
```

The project requires **Python 3.11 or 3.12**, matching the versions currently supported by Open WebUI.

It is recommended to use a virtual environment for development:

```bash
python -m venv .venv
```

Activate it:

**Linux / macOS:**

```bash
source .venv/bin/activate
```

**Windows:**

```powershell
.venv\Scripts\Activate.ps1
```

Install the project and its dependencies:

```bash
pip install -e .
```

The dependencies are defined in `pyproject.toml`, so there is no separate `requirements.txt` file to maintain.

## Tests

Tests are located in the `tests/` directory and use `pytest`.

Run the test suite with:

```bash
pytest
```

The pytest configuration in `pyproject.toml` automatically uses the `tests/` directory and discovers files matching `test_*.py`.

Run the test suite before submitting changes to make sure the affected functionality still works.

## Contributing

Bug fixes, tests, improvements, documentation, and new features are welcome.

For larger changes, consider opening an issue first to discuss the proposed change.

### Code Contributions

1. Fork the repository.
2. Create a branch for your changes.
3. Make and test your changes locally.
4. Push the branch to your fork.
5. Open a pull request against the main repository.

When submitting a pull request:

* Clearly describe what was changed.
* Explain any relevant implementation decisions.
* Add or update tests when appropriate.
* Run the test suite before submitting the pull request.

### Wiki Contributions

For small documentation changes, open an issue describing the suggested change. This allows the change to be reviewed before it is added to the wiki.

For larger documentation changes, you can clone the wiki repository, make your changes, and provide a link to your changes in an issue:

```bash
git clone https://github.com/axel-chamberland/Open-QuizUI.wiki.git
```
