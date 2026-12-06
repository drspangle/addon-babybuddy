# Upstream add-on runtime (OS packages, Supervisor tooling, Python and Nginx).
ARG BUILD_FROM=docker.io/ottpeterr/image-amd64-babybuddy@sha256:091083acce71cd092e8aff5467ffde2387a5928859605acd65b70ae4626fadab
FROM ${BUILD_FROM}

ARG BABYBUDDY_REVISION=edaf7b89f0c0126a09aece7e507ccd4b6137ec0e
ARG BABYBUDDY_ARCHIVE_SHA256=e83a0b13ce7aa834d74fb986c1d11fffda2045a7d4d1a2870ed053c453d84eb1
ARG BUILD_ARCH
ARG BUILD_VERSION

ADD --checksum=sha256:${BABYBUDDY_ARCHIVE_SHA256} https://codeload.github.com/drspangle/babybuddy/tar.gz/${BABYBUDDY_REVISION} /tmp/babybuddy.tar.gz

RUN rm -rf /app/babybuddy \
  && mkdir -p /app/babybuddy \
  && tar -xzf /tmp/babybuddy.tar.gz -C /app/babybuddy --strip-components=1 \
  && rm /tmp/babybuddy.tar.gz \
  && python3 -m venv --without-pip /opt/babybuddy-venv \
  && python3 -m pip --python /opt/babybuddy-venv/bin/python3 install \
       --no-cache-dir --only-binary=:all: --no-deps -r /app/babybuddy/requirements.txt \
  && python3 -m pip --python /opt/babybuddy-venv/bin/python3 check

ENV PATH="/opt/babybuddy-venv/bin:${PATH}"

COPY root /

LABEL io.hass.name="Baby Buddy Dev" \
  io.hass.description="Development build of Baby Buddy with separate storage" \
  io.hass.type="addon" \
  io.hass.arch="${BUILD_ARCH}" \
  io.hass.version="${BUILD_VERSION}" \
  org.opencontainers.image.source="https://github.com/drspangle/addon-babybuddy" \
  org.opencontainers.image.description="Home Assistant development add-on for Baby Buddy" \
  io.babybuddy.source.revision="${BABYBUDDY_REVISION}"
