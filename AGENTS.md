# Repository Guidelines

## Project Structure
- `server.py` contains the FastAPI MCP server and tool handlers.
- `entrypoint.sh` provides optional socat/stdin bridge wiring for orchestrators.
- `requirements.txt` lists Python dependencies.
- `Dockerfile` builds the container image.
- `README.md` documents usage and API examples.

## Build, Test, and Development Commands
- `python -m venv .venv && source .venv/bin/activate` sets up a local venv.
- `pip install -r requirements.txt` installs runtime dependencies.
- `DEXCOM_USERNAME=... DEXCOM_PASSWORD=... DEXCOM_REGION=us python server.py` runs the HTTP server locally on `HTTP_PORT` (default `8007`).
- `docker build -t dexcom-mcp .` builds the container image.
- `docker run -p 8007:8007 -e DEXCOM_USERNAME=... -e DEXCOM_PASSWORD=... -e DEXCOM_REGION=us dexcom-mcp` runs the container.
- `mcp-compose up dexcom` starts the service when using the provided compose example.

## Coding Style & Naming Conventions
- Python uses 4-space indentation and PEP 8 naming (`snake_case` for functions, `UPPER_SNAKE_CASE` for constants).
- Keep endpoints and tool names stable (`get_current_glucose`, `get_glucose_history`) because clients rely on them.
- Use structured logging via the existing `logging` setup instead of `print`.

## Testing Guidelines
- No automated test suite is currently defined in this repository.
- For changes to MCP behavior, manually validate with `curl` requests from `README.md` or a local MCP client.
- If you add tests, place them under a `tests/` directory and document how to run them.

## Commit & Pull Request Guidelines
- Existing history uses short, imperative summaries (e.g., "Add README").
- Keep commits focused; include a brief body if the change is non-trivial.
- PRs should describe the behavior change, include relevant commands run, and link any related issues.

## Security & Configuration Tips
- Do not commit Dexcom credentials; use environment variables or Docker secrets.
- Default to `DEXCOM_REGION=us` unless operating outside the US (`ous`).
- Restrict network access to trusted clients when exposing the HTTP port.
