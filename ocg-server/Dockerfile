# Build server
FROM dhi.io/rust:1.95.0-alpine3.23-sfw-dev AS builder
ARG OCG_COMMIT_SHA
ENV OCG_COMMIT_SHA=$OCG_COMMIT_SHA
RUN apk --no-cache add musl-dev perl make
RUN wget -O /usr/local/bin/tailwindcss https://github.com/tailwindlabs/tailwindcss/releases/download/v4.1.10/tailwindcss-linux-x64-musl
RUN chmod +x /usr/local/bin/tailwindcss
WORKDIR /ocg
COPY Cargo.* ./
COPY docs docs
COPY ocg-redirector/Cargo.* ocg-redirector
COPY ocg-server ocg-server
WORKDIR /ocg/ocg-server
RUN cargo build --locked --release

FROM dhi.io/rust:1.95.0-alpine3.23-sfw-dev AS runtime-deps
RUN apk --no-cache add postgresql17-client && \
    addgroup -S ocg && adduser -S ocg -G ocg

# Final stage
FROM dhi.io/static:20260413-alpine3.23
COPY --from=runtime-deps /etc/passwd /etc/passwd
COPY --from=runtime-deps /etc/group /etc/group
COPY --from=runtime-deps /usr/lib/postgresql17 /usr/lib/postgresql17
COPY --from=runtime-deps /usr/bin/psql* /usr/bin/
COPY --from=runtime-deps /usr/bin/pg* /usr/bin/
COPY --from=builder --chown=ocg:ocg /ocg/target/release/ocg-server /usr/local/bin
WORKDIR /home/ocg
USER ocg
