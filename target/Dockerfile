# Reproducible Linux target asset for the JumpServer PAM lab.
# Everything the target needs is baked into the image at build time,
# so it starts instantly, works offline after the first build, and is
# byte-for-byte identical on any machine that builds this Dockerfile.

FROM debian:12

# Tools:
#  - openssh-server : the SSH service JumpServer connects to
#  - python3        : required by JumpServer's Ansible-based connectivity test
#  - procps/iproute2/net-tools/curl : so `ps`, `ss`, `netstat`, `curl` work
#    (richer command activity = better feature signal)
RUN apt-get update \
    && apt-get install -y --no-install-recommends \
        openssh-server python3 sudo procps iproute2 net-tools curl ca-certificates \
    && useradd -m -s /bin/bash labadmin \
    && echo 'labadmin:LabPass123!' | chpasswd \
    && mkdir -p /run/sshd \
    && sed -i 's/#*PasswordAuthentication.*/PasswordAuthentication yes/' /etc/ssh/sshd_config \
    && rm -rf /var/lib/apt/lists/*

EXPOSE 22

# -D = run in foreground, -e = log to stderr (visible via `docker logs`)
CMD ["/usr/sbin/sshd", "-D", "-e"]
