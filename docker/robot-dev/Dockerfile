FROM ubuntu:24.04

RUN apt-get update && apt-get install -y --no-install-recommends \
    bash \
    build-essential \
    ca-certificates \
    curl \
    git \
    iputils-ping \
    i2c-tools \
    minicom \
    net-tools \
    openssh-client \
    passwd \
    python3 \
    python3-pip \
    python3-venv \
    rsync \
    usbutils \
    vim \
    avahi-utils \
    && rm -rf /var/lib/apt/lists/*

# Rename the default ubuntu user/group to roboticist while keeping UID/GID 1000.
RUN set -eux; \
    if getent group ubuntu >/dev/null; then \
        groupmod -n roboticist ubuntu; \
    fi; \
    if id -u ubuntu >/dev/null 2>&1; then \
        usermod -l roboticist -d /home/roboticist -m ubuntu; \
    fi; \
    mkdir -p /workspace /home/roboticist; \
    chown -R 1000:1000 /workspace /home/roboticist

ENV HOME=/home/roboticist
WORKDIR /workspace
USER roboticist

CMD ["/bin/bash"]
