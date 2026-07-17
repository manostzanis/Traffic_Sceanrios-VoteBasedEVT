FROM python:3.7.17-slim-bullseye

ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1 \
    TF_CPP_MIN_LOG_LEVEL=2 \
    CUDA_VISIBLE_DEVICES=""

ARG USERNAME=vscode
ARG USER_UID=1000
ARG USER_GID=${USER_UID}

RUN apt-get update \
    && apt-get install -y --no-install-recommends \
        bash \
        build-essential \
        git \
        libfreetype6-dev \
        libhdf5-dev \
        libpng-dev \
        pkg-config \
    && groupadd --gid ${USER_GID} ${USERNAME} \
    && useradd --uid ${USER_UID} --gid ${USER_GID} -m ${USERNAME} \
    && python -m pip install --no-cache-dir --upgrade \
        pip==23.3.2 \
        setuptools==68.0.0 \
        wheel==0.42.0 \
    && rm -rf /var/lib/apt/lists/*

WORKDIR /workspace

COPY requirements-lock.txt /tmp/requirements-lock.txt
RUN python -m pip install --no-cache-dir -r /tmp/requirements-lock.txt

USER ${USERNAME}
