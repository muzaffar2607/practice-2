
FROM golang:1.25-alpine AS builder

WORKDIR /app

ENV CGO_ENABLED=0 GOOS=linux GOARCH=amd64

COPY go.mod go.sum ./

RUN go mod download

COPY . .

RUN go build -trimpath -ldflags="-s -w" -o myapp .

FROM alpine:latest

WORKDIR /app

COPY --from=builder /app/myapp /usr/local/bin/app

EXPOSE 8070

CMD ["app"]

