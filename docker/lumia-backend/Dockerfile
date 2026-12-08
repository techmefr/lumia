FROM python:3.15.2-slim AS build

RUN apt-get update \
    && apt-get install -y --no-install-recommends gcc libc6-dev \
    && rm -rf /var/lib/apt/lists/* \
    && pip install --no-cache-dir uv==0.12.20

WORKDIR /app

COPY backend/pyproject.toml backend/uv.lock* ./
RUN uv sync --no-dev --no-install-project

COPY backend/ ./
RUN uv sync --no-dev

FROM python:3.15.2-slim AS base

RUN pip install --no-cache-dir uv==0.12.20

WORKDIR /app

COPY --from=build /app /app

ENV PATH="/app/.venv/bin:${PATH}"

# Adds ruff, mypy and pytest on top of the runtime image, so the gate runs against exactly the
# dependency versions the app ships with. Used by the lumia-backend-tests service.
FROM base AS dev

RUN uv sync

# Kept last so a build without an explicit target produces the runtime image, not the dev one.
FROM base AS runtime

# The image is published, so it has to be useful without the compose file that used to carry
# every command. This one serves the API; the worker overrides it with the arq command.
# With a home directory: the documented maintenance commands go through "uv run", and uv
# needs somewhere to put its cache. Without one it exits on a permission error.
RUN useradd --system --create-home --uid 10001 lumia \
    && chown -R lumia:lumia /app

USER lumia

EXPOSE 8000

HEALTHCHECK --interval=30s --timeout=5s --start-period=20s --retries=3 \
    CMD python -c "import urllib.request; urllib.request.urlopen('http://localhost:8000/health', timeout=3)"

CMD ["uvicorn", "api.main:app", "--host", "0.0.0.0", "--port", "8000"]
