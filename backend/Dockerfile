# Use an official Python runtime as a parent image
FROM python:3.12-slim-buster

# Set environment variables
ENV PYTHONDONTWRITEBYTECODE 1
ENV PYTHONUNBUFFERED 1

# Set work directory
WORKDIR /app

# Install system dependencies
RUN apt-get update && apt-get install -y --no-install-recommends gcc libpq-dev && rm -rf /var/lib/apt/lists/*

# Install python dependencies
COPY requirements.txt /app/
# Using --no-cache-dir to reduce image size
# Installing with --user is not recommended in Docker, instead we create a non-root user
RUN pip install --no-cache-dir -r requirements.txt

# Create a non-root user
RUN addgroup --system app && adduser --system --ingroup app app

# Copy project
COPY . /app/

# Change ownership of the app directory
RUN chown -R app:app /app

# Switch to the non-root user
USER app
