
FROM golang:1.22-alpine AS build

WORKDIR /src

COPY go.mod ./

RUN go mod download

COPY . ./

RUN CGO_ENABLED=0 GOOS=linux go build -ldflags="-s -w" -o /out/go-api .

FROM gcr.io/distroless/static-debian12:nonroot

WORKDIR /app

COPY --from=build /out/go-api /app/go-api



ENV PORT=9090

EXPOSE 9090

USER nonroot:nonroot

ENTRYPOINT ["/app/go-api"]
