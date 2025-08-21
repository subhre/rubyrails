# Use the latest stable Ruby version (3.4) on a slim Debian base for minimal size
FROM ruby:3.4-slim

# Install system dependencies (build-essential for compiling gems, git for repos, etc.)
RUN apt-get update -qq && apt-get install -y --no-install-recommends \
    build-essential \
    git \
    curl \
    vim \
    && rm -rf /var/lib/apt/lists/*

# Set working directory
WORKDIR /workspace

# Copy your code into the container (mounted via Dev Container, but this ensures initial setup)
COPY . /workspace

# Expose any ports if needed (e.g., for future Rails server; not required for pure Ruby)
EXPOSE 3000

# Default command: Start an interactive Ruby shell (IRB) for learning/experimentation
CMD ["irb"]