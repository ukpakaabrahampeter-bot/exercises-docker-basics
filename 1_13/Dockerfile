FROM golang:1.16

# Image instructions to be carried out
WORKDIR /usr/src/app

# Copy all files from the local directory
COPY . .

# Build the files by running go build
RUN go build

# Open port 8080 on the container to listen 
EXPOSE 8080

CMD ["./server"]

