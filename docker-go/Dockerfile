# STAGE 1: Build
FROM golang:1.26-alpine AS builder
WORKDIR /app
COPY go.mod go.sum ./
RUN go mod download
COPY . .
RUN go build -o main .

# STAGE 2: Run
FROM alpine:latest
WORKDIR /root/
# Only copy the compiled binary from the builder stage
COPY --from=builder /app/main .
EXPOSE 8080
CMD ["./main"]