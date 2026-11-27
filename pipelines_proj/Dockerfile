FROM python:3.14-slim

COPY --from=ghcr.io/astral-sh/uv:latest /uv /bin/

WORKDIR /code

ENV PATH="/code/.venv/bin:$PATH"

COPY "pyproject.toml" "uv.lock" ".python-version" "README.md" ./
COPY src ./src

RUN uv sync --locked

COPY pipeline.py .

ENTRYPOINT [ "python", "pipeline.py" ]