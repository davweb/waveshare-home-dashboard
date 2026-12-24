FROM python:3.15-alpine

# Install uv
RUN pip install --no-cache-dir uv
WORKDIR /app

# Install dependencies from lockfile
COPY pyproject.toml uv.lock .python-version /app/
RUN uv sync --frozen --no-dev

# Copy the app files
COPY dashboard dashboard
COPY entrypoint.sh /app

# Make python unbuffered to keep logs as up to date as possible
ENV PYTHONUNBUFFERED=1

# Run our entrypoint
CMD ["sh", "/app/entrypoint.sh"]
