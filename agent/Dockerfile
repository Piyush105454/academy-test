# Use stable Debian Bookworm Python 3.11 runtime (avoids Trixie OpenSSL 3.5 SSL EOF issues)
FROM python:3.11-slim-bookworm

# Copy uv binary for fast, rustls-based package installation
COPY --from=ghcr.io/astral-sh/uv:latest /uv /bin/uv

# Set the working directory in the container
WORKDIR /app

# Install system dependencies
# ffmpeg is required by the grading agent for audio/video processing
RUN apt-get update && apt-get install -y \
    ffmpeg \
    gcc \
    python3-dev \
    && rm -rf /var/lib/apt/lists/*

# Copy the requirements file first to leverage Docker cache
COPY requirements.txt .

# Prefer IPv4 over IPv6 in glibc getaddrinfo so pip doesn't hang on unrouted IPv6 in Docker
RUN echo "precedence ::ffff:0:0/96  100" >> /etc/gai.conf

# Install Python dependencies using uv (fast rustls HTTP client), fallback to pip if needed
RUN uv pip install --system --no-cache -r requirements.txt || \
    pip install --no-cache-dir --prefer-binary --default-timeout=60 --retries=3 -r requirements.txt

# Copy the rest of the application code into the container
COPY . .

# Expose port 5000 for the Flask API
EXPOSE 5000

# Set default environment variables
ENV FLASK_APP=app.py
ENV PORT=5000

# Run the app using gunicorn for production reliability
# We set timeout to 300s to support large video downloads & model inference
# We avoid max-requests 1 to prevent killing worker while other threads are grading
CMD ["gunicorn", "--bind", "0.0.0.0:5000", "--workers", "1", "--threads", "4", "--timeout", "300", "--max-requests", "100", "--max-requests-jitter", "20", "app:app"]
