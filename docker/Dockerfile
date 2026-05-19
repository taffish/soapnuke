FROM debian:12-slim AS builder

ENV DEBIAN_FRONTEND=noninteractive

ARG SOAPNUKE_VERSION=2.1.9
ARG SOAPNUKE_TAG=SOAPnuke2.1.9
ARG SOAPNUKE_SHA256=322655c1f872df84b9c7452b5b5cfcd697648b6b27197f0980ad5afb2ebbacea

RUN set -eux; \
    echo 'Acquire::Retries "5";' > /etc/apt/apt.conf.d/80-retries; \
    for attempt in 1 2 3 4 5; do \
      if apt-get update \
        && apt-get install -y --no-install-recommends \
          ca-certificates \
          curl \
          build-essential \
          bc \
          zlib1g-dev \
          libhts-dev; \
      then \
        break; \
      fi; \
      if [ "$attempt" = "5" ]; then exit 1; fi; \
      rm -rf /var/lib/apt/lists/*; \
      sleep 5; \
    done; \
    rm -rf /var/lib/apt/lists/*

WORKDIR /tmp/build

RUN set -eux; \
    curl -fsSL "https://github.com/BGI-flexlab/SOAPnuke/archive/refs/tags/${SOAPNUKE_TAG}.tar.gz" -o soapnuke.tar.gz; \
    echo "${SOAPNUKE_SHA256}  soapnuke.tar.gz" | sha256sum -c -; \
    mkdir source; \
    tar -xzf soapnuke.tar.gz -C source --strip-components=1; \
    cd source; \
    make USEHTS=true; \
    mkdir -p /opt/soapnuke/bin /opt/soapnuke/Rscripts /opt/soapnuke/share/doc /opt/soapnuke/share/licenses; \
    install -m 0755 SOAPnuke /opt/soapnuke/bin/SOAPnuke; \
    cp -a src/Rscripts/. /opt/soapnuke/Rscripts/; \
    cp -a Readme.md ChangeLog /opt/soapnuke/share/doc/; \
    cp -a COPYING /opt/soapnuke/share/licenses/COPYING

FROM debian:12-slim

ENV DEBIAN_FRONTEND=noninteractive

RUN set -eux; \
    echo 'Acquire::Retries "5";' > /etc/apt/apt.conf.d/80-retries; \
    for attempt in 1 2 3 4 5; do \
      if apt-get update \
        && apt-get install -y --no-install-recommends \
          ca-certificates \
          libhts3 \
          samtools \
          r-base-core \
          gawk \
          gzip \
          file; \
      then \
        break; \
      fi; \
      if [ "$attempt" = "5" ]; then exit 1; fi; \
      rm -rf /var/lib/apt/lists/*; \
      sleep 5; \
    done; \
    rm -rf /var/lib/apt/lists/*

COPY --from=builder /opt/soapnuke /opt/soapnuke

ENV SOAPNUKE_HOME=/opt/soapnuke
ENV SOAPNUKE_RSCRIPTS=/opt/soapnuke/Rscripts
ENV PATH="/opt/soapnuke/bin:${PATH}"
ENV TAFFISH_ENV=TAFFISH
ENV TAFFISH_NAME=soapnuke

RUN set -eux; \
    ln -sf /opt/soapnuke/bin/SOAPnuke /usr/local/bin/SOAPnuke; \
    ln -sf /opt/soapnuke/bin/SOAPnuke /usr/local/bin/soapnuke; \
    ln -sf /usr/bin/samtools /opt/soapnuke/bin/samtools; \
    command -v SOAPnuke; \
    command -v soapnuke; \
    command -v samtools; \
    command -v Rscript; \
    command -v gawk; \
    command -v gzip; \
    SOAPnuke -v 2>&1 | grep -F "SOAPnuke filter tools version 2.1.9" >/dev/null; \
    SOAPnuke 2>&1 | grep -F "Program: SOAPnuke" >/dev/null; \
    SOAPnuke filter -h 2>&1 | grep -F "Usage: filter" >/dev/null; \
    SOAPnuke filterHts -h 2>&1 | grep -F "Usage: filterHts" >/dev/null; \
    Rscript /opt/soapnuke/Rscripts/Q20Q30.R 2>&1 | grep -F "Usage:" >/dev/null; \
    samtools --version 2>&1 | grep -F "samtools" >/dev/null; \
    ldd /opt/soapnuke/bin/SOAPnuke | grep -F "libhts" >/dev/null; \
    ldd /opt/soapnuke/bin/SOAPnuke | grep -F "libz" >/dev/null

WORKDIR /data
