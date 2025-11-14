# Dockerfile for Slack GIF Creator Claude Code Skill
# This image contains all dependencies needed to use the slack-gif-creator skill

FROM python:3.11-slim

# Set working directory
WORKDIR /workspace

# Install system dependencies
RUN apt-get update && apt-get install -y \
    git \
    curl \
    && rm -rf /var/lib/apt/lists/*

# Copy requirements and install Python dependencies
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# Copy the skill files explicitly
COPY core/ /workspace/slack-gif-creator/core/
COPY templates/ /workspace/slack-gif-creator/templates/

# Set the skill directory as the working directory
WORKDIR /workspace/slack-gif-creator

# Create output directory for generated GIFs
RUN mkdir -p /workspace/output

# Set environment variable for Python to run in unbuffered mode (better for logging)
ENV PYTHONUNBUFFERED=1

# Default command opens a shell for interactive use
CMD ["/bin/bash"]
