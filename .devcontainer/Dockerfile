FROM python:3.10-slim

ENV PYTHONUNBUFFERED 1

WORKDIR /workspace

COPY requirements.txt .
RUN pip install --require-hashes --only-binary :all: -r requirements.txt

RUN apt-get update && apt-get install -y \
    git \
    vim \
    curl \
    wget \
    postgresql-client \
    procps \
    net-tools \
    redis-tools

RUN groupadd --gid 1000 vscode \
    && useradd --uid 1000 --gid 1000 --create-home --shell /bin/bash vscode \
    && chown vscode:vscode /workspace

USER vscode

CMD ["bash"]
