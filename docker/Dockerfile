# syntax=docker/dockerfile:1
# Mochi's server image, from the released Linux program (.github/workflows/docker.yml).
FROM debian:trixie-slim
ARG TARGETARCH
# The distribution's own ffmpeg, and VA-API drivers for Intel and AMD GPUs (used when /dev/dri is mapped).
# The Intel one only exists for x64.
RUN apt-get update \
 && apt-get install -y --no-install-recommends ffmpeg ca-certificates tzdata mesa-va-drivers \
    $(if [ "$TARGETARCH" = amd64 ]; then echo intel-media-va-driver; fi) \
 && rm -rf /var/lib/apt/lists/* \
 && useradd --uid 1000 --create-home mochi \
 && mkdir -p /data /cache && chown mochi:mochi /data /cache
COPY --chmod=0755 ${TARGETARCH}/mochi /usr/local/bin/mochi
# MOCHI_INSTALL tells admins to update with Docker, since the image can't update itself.
ENV MOCHI_DATA_DIR=/data \
    MOCHI_CACHE_DIR=/cache \
    MOCHI_LISTEN=:6624 \
    MOCHI_INSTALL=docker
VOLUME ["/data", "/cache"]
EXPOSE 6624
USER mochi
ENTRYPOINT ["mochi"]
