# --- Builder: resolve and install deps with uv (Python 3.11 to match Debian 12) ---
FROM ghcr.io/astral-sh/uv:python3.11-bookworm AS builder

WORKDIR /app

# Copy project metadata first for better layer caching
COPY pyproject.toml uv.lock README.md ./

# 1) Install only dependencies into a local .venv (no project) to maximize cache hits
RUN uv sync --frozen --no-dev --no-install-project

# 2) Copy application source and install the project itself into the same .venv
COPY src ./src
RUN uv sync --frozen --no-dev


# --- Runtime: distroless Python (secure, minimal) ---
FROM gcr.io/distroless/python3-debian12:debug

WORKDIR /app

# Copy only what is needed to run: the virtualenv and the source code
COPY --from=builder /app/.venv /app/.venv
COPY --from=builder /app/src /app/src

# Ensure the app and venv site-packages are importable
# Avoid executing scripts from the venv directly to prevent shebang issues across stages
ENV PYTHONPATH="/app:/app/.venv/lib/python3.11/site-packages"

# Run as non-root (distroless default user is 65532)
USER 65532:65532

EXPOSE 8000

# Run FastAPI via Python module to avoid relying on venv script shebangs
ENTRYPOINT ["/usr/bin/python3", "-m", "fastapi", "run", "src/anonymize_calendar"]
