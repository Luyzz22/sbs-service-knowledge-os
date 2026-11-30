FROM postgres:17.12-bookworm@sha256:1eff563f6c868b9b433566e9f3cf6e5c79fbd3b95bf70ec7277d376cdbfc50d7 AS restic-download

ARG TARGETARCH
RUN apt-get update && \
    apt-get install --yes --no-install-recommends ca-certificates curl bzip2 && \
    case "$TARGETARCH" in \
        amd64) checksum=0ccd9fa7885074a24603b051e01bf9bd8b5e45d6a1791e9d9887e9e9372107f7 ;; \
        arm64) checksum=1188daded239bccb5952a01d2ad33e77a0d3dc34f9d9fc1e7fdda618d44938ef ;; \
        *) echo "Unsupported backup client architecture: $TARGETARCH" >&2; exit 1 ;; \
    esac && \
    curl --fail --silent --show-error --location --retry 3 \
        "https://github.com/restic/restic/releases/download/v0.20.0/restic_0.20.0_linux_${TARGETARCH}.bz2" \
        --output /tmp/restic.bz2 && \
    printf '%s  %s\n' "$checksum" /tmp/restic.bz2 | sha256sum --check - && \
    bunzip2 /tmp/restic.bz2 && \
    chmod 0555 /tmp/restic

FROM postgres:17.12-bookworm@sha256:1eff563f6c868b9b433566e9f3cf6e5c79fbd3b95bf70ec7277d376cdbfc50d7

RUN apt-get update && \
    apt-get upgrade --yes && \
    apt-get install --yes --no-install-recommends ca-certificates && \
    rm -rf /var/lib/apt/lists/* && \
    install -d -o postgres -g postgres /var/backups/postgres

# This client runs directly as postgres and never initializes a database server.
# Remove the unused privilege-switcher and server entrypoint inherited from postgres.
RUN rm -f /usr/local/bin/gosu /usr/local/bin/docker-entrypoint.sh

COPY --from=restic-download /tmp/restic /usr/local/bin/restic

COPY ops/scripts/backup-postgres.sh /usr/local/bin/backup-postgres
COPY ops/scripts/backup-loop.sh /usr/local/bin/backup-loop

RUN chmod 0555 /usr/local/bin/backup-postgres /usr/local/bin/backup-loop

USER postgres
ENTRYPOINT ["/usr/local/bin/backup-loop"]
