FROM rust:1-bookworm AS builder
ENV APP webdocker
WORKDIR /usr/src/$APP
COPY . .
RUN cargo install --path .

FROM debian:bookworm-slim
COPY --from=builder /usr/local/cargo/bin/webdocker /usr/local/bin/webdocker
# actix must listen on 0.0.0.0:8080
EXPOSE 8080
CMD ["webdocker"]
