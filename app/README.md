# Calendar Anonymization App

This application is a tool for anonymizing calendar data in iCalendar format.

## Features

- Reading iCalendar files
- Anonymizing event data
- Outputting anonymized calendar data

## Usage

1. Start the application.
2. Input the URL of the iCalendar file.
3. The anonymized calendar data will be output.

## Running the Server

- To start the production server: `uv run fastapi run src/anonymize_calendar`
- To start the development server: `uv run fastapi dev src/anonymize_calendar`

## Dependencies

This project uses [uv](https://docs.astral.sh/uv/) for dependency management and execution. Project dependencies are defined in `pyproject.toml` and can be locked into `uv.lock`.

Common commands:

- Install uv: `curl -LsSf https://astral.sh/uv/install.sh | sh` (or `brew install uv` on macOS)
- Create venv and install deps: `uv sync`
- Lock dependencies: `uv lock`
- Run commands with the environment: `uv run <command>`

## License

For license information about this project, please refer to the LICENSE file in the root directory of the repository.
