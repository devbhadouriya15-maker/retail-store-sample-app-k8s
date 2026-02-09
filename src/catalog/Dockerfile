# ---------- BUILD STAGE ----------
FROM golang:1.23-bookworm AS build

WORKDIR /build

# Install CGO dependencies
RUN apt-get update && apt-get install -y \
    gcc \
    libc6-dev \
    && rm -rf /var/lib/apt/lists/*

# Enable CGO
ENV CGO_ENABLED=1
ENV GOOS=linux
ENV GOARCH=amd64

COPY go.mod go.sum ./
RUN go mod download

COPY . .

# Build catalog binary
RUN go build -o catalog .

# ---------- RUNTIME STAGE ----------
FROM debian:bookworm-slim

WORKDIR /app

# SQLite runtime dependency
RUN apt-get update && apt-get install -y \
    ca-certificates \
    libc6 \
    && rm -rf /var/lib/apt/lists/*

COPY --from=build /build/catalog .

EXPOSE 8080

ENTRYPOINT ["./catalog"]

