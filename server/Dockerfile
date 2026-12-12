# Immich server (API + web UI + background jobs)
# Keep this tag in sync with machine-learning/Dockerfile (Renovate groups both).
FROM ghcr.io/immich-app/immich-server:v3.4.2

# Defaults matching the official docker-compose.yml / example.env of the release.
ENV DB_USERNAME=postgres \
    DB_DATABASE_NAME=immich \
    REDIS_PORT=6379 \
    PORT=2283

# The image entrypoint is `tini -- /bin/bash -c`, so CMD is a shell string.
# Railway routes the public domain and the healthcheck to $PORT.
CMD ["export IMMICH_PORT=\"${PORT:-2283}\"; exec start.sh"]
