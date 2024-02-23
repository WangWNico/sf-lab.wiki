>`# Use an existing Docker image as a base`

>`FROM ubuntu:latest`

>`# Update package lists and install git`

>`RUN apt-get update && apt-get install -y git`

>`# Set the working directory inside the container`

>`WORKDIR /app`

>`# Clone the GitHub repository into the container`

>`RUN git clone https://github.com/sysflow-telemetry/sf-apis`