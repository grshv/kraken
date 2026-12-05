# syntax=docker/dockerfile:1@sha256:572cebbc2b15e6f84c077742952674889cb63cd5e9b80abdffcbe587b6f19183
ARG SQUID_IMAGE=ghcr.io/grshv/kraken-squid:7.8@sha256:94ee7cfc48ba667a455c1b210c40c197511e4958951d4e071b170d932d2a4ea8
# Runtime base. With SQUID_IMAGE it forms the image identity compiled into the
# binary: a revision rolls back only on the image it was applied on.
ARG ALPINE_IMAGE=alpine:3.25@sha256:69447917796609cfd4bc55d0e4989e311549510ca3c5ee4eb768e25dce5f78bc
FROM node:26-alpine@sha256:454d0b047f8c94058fee4e5c4c05c6ff84eb61989321c334cbb6f343f295a9eb AS web
WORKDIR /build/web
COPY src/web/package*.json ./
RUN npm ci
COPY src/web/ ./
RUN npm run build

FROM golang:1.27.4-trixie@sha256:0265811751813d84b20ece57dc7af6c2f9832595c5e8dc3d138f05aca9f9bf28 AS build
WORKDIR /build
COPY src/go.mod src/go.sum ./
RUN go mod download
COPY src/ ./
COPY --from=web /build/web/dist ./web/dist
ARG SQUID_IMAGE
ARG ALPINE_IMAGE
# Release version: X.Y.Z for a v* tag, sha-<commit> for main (set by CI).
ARG KRAKEN_VERSION=dev
RUN CGO_ENABLED=0 go build -trimpath -ldflags "-X main.baseImage=${ALPINE_IMAGE}+${SQUID_IMAGE} -X main.version=${KRAKEN_VERSION}" -o /out/kraken ./cmd/control
RUN GOBIN=/out CGO_ENABLED=0 go install github.com/canonical/pebble/cmd/pebble@v1.33.2

# Squid comes as its own image (deploy/squid, ADR 0012), built only when it
# changes and pinned here by digest; `make squid-image` builds it locally.
FROM ${SQUID_IMAGE} AS squid

FROM ${ALPINE_IMAGE}
ARG KRAKEN_VERSION=dev
# The source label links the GHCR package to the repository; CI adds the revision.
LABEL org.opencontainers.image.title="Kraken" \
      org.opencontainers.image.version="${KRAKEN_VERSION}" \
      org.opencontainers.image.description="Web panel for outbound client access through Squid" \
      org.opencontainers.image.source="https://github.com/grshv/kraken"
COPY --from=squid / /
COPY --from=build /out/kraken /usr/local/bin/kraken
COPY --from=build /out/pebble /usr/local/bin/pebble
COPY deploy/pebble/001-services.yaml /var/lib/pebble/default/layers/001-services.yaml
# Squid (proxy) and the panel (kraken, extra group proxy) use distinct UIDs
# (ADR 0009): Squid reads derivative files in the tmpfs run directory and the
# proxy cert through the group, but never the panel database, panel key or the
# manager auth secret. The volume holds only state: the control database under
# data/ (kraken-only), certificates under certs/ (setgid proxy), and Squid logs
# under log/ (proxy). Setgid directories give new files group proxy without
# CAP_CHOWN. Derivative runtime files (squid.conf, manager-auth.conf,
# proxy-accounts export, apply.lock) live only in the tmpfs run directory and
# are never persisted.
RUN apk add --no-cache libstdc++ libssl3 libcrypto3 libcap libltdl setpriv \
    && (deluser news 2>/dev/null || true) \
    && (delgroup news 2>/dev/null || true) \
    && addgroup -g 13 -S proxy \
    && adduser -S -D -H -u 13 -G proxy -s /sbin/nologin proxy \
    && addgroup -g 10013 -S kraken \
    && adduser -S -D -H -u 10013 -G kraken -s /sbin/nologin kraken \
    && addgroup kraken proxy \
    && install -d -o kraken -g proxy -m 0750 /var/lib/kraken \
    && install -d -o kraken -g kraken -m 0700 /var/lib/kraken/data \
    && install -d -o kraken -g kraken -m 0700 /var/lib/kraken/data/telemetry \
    && install -d -o kraken -g proxy -m 2750 /var/lib/kraken/certs \
    && install -d -o proxy -g proxy -m 2750 /var/lib/kraken/log
ENV PEBBLE=/var/lib/pebble/default
EXPOSE 8443 3128 3129
VOLUME /var/lib/kraken
# PID 1 prepares a foreign-owned state directory (fresh bind mount) with
# CAP_CHOWN, then execs Pebble with CMD as its arguments.
ENTRYPOINT ["/usr/local/bin/kraken", "entrypoint"]
CMD ["run", "--verbose"]
