FROM python:3.13.18-slim-bookworm

RUN apt-get update \
    && apt-get install -y --no-install-recommends git \
    && rm -rf /var/lib/apt/lists/*

# Example: Install 3rd party plugin dependencies
# RUN apt-get update \
#     && apt-get install -y --no-install-recommends \
#         build-essential libsass-dev \
#         libcairo2-dev libfreetype6-dev libffi-dev libjpeg-dev libpng-dev libz-dev pngquant \
#     && rm -rf /var/lib/apt/lists/*

COPY requirements.txt /tmp/requirements.txt
RUN pip3 install --no-cache-dir -r /tmp/requirements.txt
