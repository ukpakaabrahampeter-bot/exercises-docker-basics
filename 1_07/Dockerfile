# Starting from Ubuntu image
FROM ubuntu:24.04

#Installing curl. first need to update and then install curl
RUN apt-get update && apt-get install -y curl

# Use /usr/src/app to be our working directory
WORKDIR /usr/src/app

# Copy the script.sh to the file location /usr/src/app
COPY script.sh .

#When running docker and not found in default bin so command will be ./script.sh
CMD ["./script.sh"]
