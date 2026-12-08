FROM ubuntu:22.04

# Installing curl
RUN apt-get update && apt-get install -y curl

# Fetching node 16 to be compatible with project requirements
RUN curl -sL https://deb.nodesource.com/setup_16.x | bash 

#Install node.js and npm to the container
RUN apt-get install -y nodejs

# Directory where the image instructions work in
WORKDIR /usr/src/app

# Install Dependencies first
COPY package* ./

#Install package dependencies
RUN npm install

# Copy remaining files to current working directory
COPY . .

#Build static files
RUN npm run build

# Install -g serve to serve the project in port 5001
RUN npm install -g serve

#Exposing port 5001 on the container
EXPOSE 5001

CMD ["serve", "-s", "-l", "5001", "build" ]
