FROM golang

WORKDIR /usr/src/app

EXPOSE 8080

COPY . .

ENV REQUEST_ORIGIN=https://example.com

RUN go build && go test ./...

CMD ["./server"]
