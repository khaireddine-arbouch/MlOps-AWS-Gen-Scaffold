ARG VARIANT=3.11-bookworm
FROM mcr.microsoft.com/devcontainers/python:${VARIANT}

# Install AWS CLI v2 and basic tools
RUN apt-get update && apt-get install -y \
    curl \
    unzip \
    git \
    jq \
    less \
    && rm -rf /var/lib/apt/lists/*

RUN curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "/tmp/awscliv2.zip" \
    && unzip /tmp/awscliv2.zip -d /tmp \
    && /tmp/aws/install \
    && rm -rf /tmp/aws /tmp/awscliv2.zip

# Write ~/.aws files from env vars so CLI/tools that expect shared config files also work
RUN printf '%s\n' \
    '#!/bin/sh' \
    'set -e' \
    '[ -z "${AWS_ACCESS_KEY_ID:-}" ] && exit 0' \
    '[ -z "${AWS_SECRET_ACCESS_KEY:-}" ] && exit 0' \
    'mkdir -p "${HOME}/.aws"' \
    'umask 077' \
    'printf "%s\n" "[default]" "aws_access_key_id = ${AWS_ACCESS_KEY_ID}" "aws_secret_access_key = ${AWS_SECRET_ACCESS_KEY}" > "${HOME}/.aws/credentials"' \
    'if [ -n "${AWS_SESSION_TOKEN:-}" ]; then printf "%s\n" "aws_session_token = ${AWS_SESSION_TOKEN}" >> "${HOME}/.aws/credentials"; fi' \
    'printf "%s\n" "[default]" "region = ${AWS_DEFAULT_REGION:-us-east-1}" "output = json" > "${HOME}/.aws/config"' \
    'chmod 600 "${HOME}/.aws/credentials" "${HOME}/.aws/config"' \
    > /usr/local/bin/ensure-aws-config \
    && chmod 755 /usr/local/bin/ensure-aws-config

# Install project dependencies if present
COPY requirements.txt /tmp/requirements.txt
RUN if [ -f /tmp/requirements.txt ]; then pip install --no-cache-dir -r /tmp/requirements.txt; fi