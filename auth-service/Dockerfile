# ---------- build stage ----------
FROM golang:1.22-alpine AS builder

WORKDIR /app

# Instala git (necessário para go mod tidy)
RUN apk add --no-cache git

# Copia todo o código
COPY . .

# Resolve dependências e gera go.sum corretamente
RUN go mod tidy

# Build do binário
RUN CGO_ENABLED=0 GOOS=linux GOARCH=amd64 go build -o auth-service

# ---------- runtime stage ----------
FROM alpine:3.19

WORKDIR /app

RUN adduser -D appuser
USER appuser

COPY --from=builder /app/auth-service .

EXPOSE 8080

CMD ["./auth-service"]
