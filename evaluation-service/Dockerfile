# ---------- build stage ----------
FROM golang:1.22-alpine AS builder

WORKDIR /app

# Dependências necessárias para go mod tidy
RUN apk add --no-cache git

# Copia todo o código
COPY . .

# Resolve dependências
RUN go mod tidy

# Build do binário
RUN CGO_ENABLED=0 GOOS=linux GOARCH=amd64 go build -o evaluation-service

# ---------- runtime stage ----------
FROM alpine:3.19

WORKDIR /app

RUN adduser -D appuser
USER appuser

COPY --from=builder /app/evaluation-service .

EXPOSE 8080

CMD ["./evaluation-service"]
