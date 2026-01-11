# Example-5

Example number 5 from Chapter 5 of [Bootstrapping Microservices](https://www.bootstrapping-microservices.com).

Extension of example-4 with video ID support and MongoDB integration.

You need Docker and Docker-Compose installed to run this.

Boot it up from the terminal using:

    docker-compose up --build

## Usage

Point your browser at:
- http://localhost:4001/video?id=1 to watch video 1 (inserts "viewed-1" in MongoDB videos collection)
- http://localhost:4001/video?id=2 to watch video 2 (inserts "viewed-2" in MongoDB videos collection)

The recommendations microservice will print "recommendation video {id}" to the console for each video viewed.

