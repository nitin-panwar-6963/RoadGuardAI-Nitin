FROM python:3.12-slim

WORKDIR /app

# Install all system dependencies in a single layer and clean apt cache
RUN apt-get update && apt-get install -y --no-install-recommends \
    git \
    libgl1 \
    libglib2.0-0 \
    && rm -rf /var/lib/apt/lists/*

COPY requirements.txt .

# Pre-install CPU PyTorch & torchvision first so Docker caches the heavy ML layer
RUN pip install --no-cache-dir --timeout=180 --retries=5 \
    --index-url https://download.pytorch.org/whl/cpu \
    torch==2.12.1+cpu torchvision==0.27.1+cpu

# Install remaining dependencies
RUN pip install --no-cache-dir --timeout=180 --retries=5 \
    --extra-index-url https://download.pytorch.org/whl/cpu \
    -r requirements.txt

COPY . .

EXPOSE 8000

CMD ["gunicorn", "--bind", "0.0.0.0:8000", "-w", "4", "-k", "uvicorn.workers.UvicornWorker", "--timeout", "600", "--access-logfile", "-", "--error-logfile", "-", "main:app"]
