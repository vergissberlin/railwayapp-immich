# Postgres 14 with VectorChord (+ pgvecto.rs for migrations) as required by Immich.
# Only bump this together with the official Immich docker-compose.yml.
FROM ghcr.io/immich-app/postgres:14-vectorchord0.4.3-pgvectors0.2.0@sha256:bcf63357191b76a916ae5eb93464d65c07511da41e3bf7a8416db519b40b1c23

# Railway volumes contain lost+found, so initialise the cluster in a sub directory.
ENV PGDATA=/var/lib/postgresql/data/pgdata \
    POSTGRES_USER=postgres \
    POSTGRES_DB=immich \
    POSTGRES_INITDB_ARGS=--data-checksums \
    DB_STORAGE_TYPE=SSD
