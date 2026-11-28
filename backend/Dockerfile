
FROM python:3.12-slim

WORKDIR /app

# Prevent Python from generating unnecessary files
ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1 \
    PIP_DISABLE_PIP_VERSION_CHECK=1 \
    PIP_DEFAULT_TIMEOUT=300 \
    PIP_RETRIES=10

# Install system dependencies
RUN apt-get update && \
    apt-get install -y --no-install-recommends \
    git \
    ca-certificates \
    libgl1 \
    libglib2.0-0 \
    libgomp1 && \
    rm -rf /var/lib/apt/lists/*

# Upgrade pip
RUN python -m pip install --no-cache-dir --upgrade pip

# Copy requirements separately for better caching
COPY requirements.txt .

# Install Python dependencies
RUN pip install --no-cache-dir \
    --timeout 300 \
    --retries 10 \
    -r requirements.txt

# Copy application
COPY . .

# Expose FastAPI port
EXPOSE 8000

# Run FastAPI using Gunicorn
CMD ["gunicorn", "--bind", "0.0.0.0:8000", "-w", "2", "-k", "uvicorn.workers.UvicornWorker", "--timeout", "600", "--access-logfile", "-", "--error-logfile", "-", "main:app"]
