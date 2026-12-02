FROM golang:1.24-alpine AS build

WORKDIR /app

RUN addgroup -g 1001 -S nonroot && \
    adduser -u 1001 -S -G nonroot nonroot

ENV CGO_ENABLED=0

COPY go.mod go.sum ./

RUN --mount=type=cache,target=/go/pkg/mod \
    go mod download

COPY . .

RUN --mount=type=cache,target=/go/pkg/mod \
    --mount=type=cache,target=/root/.cache/go-build \
    go build \
    -ldflags="-linkmode=internal" \
    -tags netgo \
    -o /api-golang

FROM scratch

ENV GIN_MODE=release

COPY --from=build /etc/passwd /etc/passwd
COPY --from=build /etc/group /etc/group

COPY --from=build /api-golang /api-golang

USER nonroot:nonroot

EXPOSE 8080

CMD ["/api-golang"]
