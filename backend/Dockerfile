# Build stage: pip and its cache stay here and never reach the final image.
FROM python:3.13-alpine AS builder

RUN python -m venv --without-pip /venv
COPY requirements.txt .
RUN pip --python /venv/bin/python install --no-cache-dir -r requirements.txt


FROM python:3.13-alpine

ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1 \
    PATH=/venv/bin:$PATH

# Take OS security fixes newer than the base image, and drop pip (not needed at runtime).
RUN apk upgrade --no-cache \
    && /usr/local/bin/python -m pip uninstall -y --root-user-action=ignore pip \
    && addgroup -g 1000 -S app \
    && adduser -u 1000 -S -G app -h /app app \
    && mkdir -p /app/data \
    && chown app:app /app/data

WORKDIR /app

COPY --from=builder /venv /venv
COPY . .

USER app

HEALTHCHECK --interval=30s --timeout=5s --start-period=10s --retries=3 \
    CMD ["python", "-c", "import httpx; httpx.get('http://localhost:8000/health').raise_for_status()"]

CMD ["uvicorn", "main:app", "--host", "0.0.0.0", "--port", "8000"]
