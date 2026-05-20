# Build redirector
FROM dhi.io/rust:1.95.0-alpine3.23-sfw-dev AS builder
RUN apk --no-cache add musl-dev perl make
WORKDIR /ocg
COPY Cargo.* ./
COPY ocg-redirector ocg-redirector
COPY ocg-server/build.rs ocg-server/build.rs
COPY ocg-server/Cargo.* ocg-server
COPY ocg-server/src/main.rs ocg-server/src/main.rs
WORKDIR /ocg/ocg-redirector
RUN cargo build --locked --release

# Final stage
FROM dhi.io/static:20260413-alpine3.23
#WORKDIR /home/ocg --> is this needed anymore?
COPY --from=builder /ocg/target/release/ocg-redirector /usr/local/bin
