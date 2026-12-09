
FROM golang:1.27.3

WORKDIR /app

COPY . .

RUN go build -o server main.go

EXPOSE 4444

CMD ["./server"]
