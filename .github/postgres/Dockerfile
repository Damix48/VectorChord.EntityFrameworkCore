# PostgreSQL with pgvector and vchord for the test suite.
# The vchord version is pinned to the one the README says is tested; bump both together.
# CI runs on 19; any supported major works by changing PG_MAJOR to 17 or 18.
FROM postgres:19-bookworm

ARG VCHORD_VERSION=1.5.0
ARG PG_MAJOR=19

RUN apt-get update \
 && apt-get install -y --no-install-recommends postgresql-${PG_MAJOR}-pgvector curl ca-certificates \
 && arch="$(dpkg --print-architecture)" \
 && curl -fsSL -o /tmp/vchord.deb \
      "https://github.com/pgsty/vchord/releases/download/${VCHORD_VERSION}/postgresql-${PG_MAJOR}-vchord_${VCHORD_VERSION}-1_${arch}.deb" \
 && apt-get install -y /tmp/vchord.deb \
 && rm -rf /var/lib/apt/lists/* /tmp/vchord.deb
