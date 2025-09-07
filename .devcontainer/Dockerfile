# Use Ruby 3.4 slim base image (Rails 8 compatible)
FROM ruby:3.4-slim

# Install system dependencies for Rails (Node.js/Yarn for assets, SQLite/Postgres support)
RUN apt-get update -qq && apt-get install -y --no-install-recommends \
    build-essential \
    git \
    curl \
    vim \
    libsqlite3-dev \
    libpq-dev \
    nodejs \
    npm \
    && npm install -g yarn \
    && rm -rf /var/lib/apt/lists/*

# Install Rails 8 to avoid running gem install every container start
RUN gem install rails --version 8.0.0

# Set working directory
WORKDIR /workspace

# Copy local code (mounted, but ensures initial setup)
COPY . /workspace

# Expose Rails default port
EXPOSE 3000

# Default command: Start Rails server (overridden for Ruby learning or specific tasks)
CMD ["rails", "server", "-b", "0.0.0.0"]