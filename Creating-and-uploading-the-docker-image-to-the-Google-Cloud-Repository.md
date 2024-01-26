## Prerequisites 
* Install then setup Google CLI with `gcloud init`
* Install Docker

## Configure docker to use gcloud authentication for the glcoud repository
`gcloud auth configure-docker us-central1-docker.pkg.dev`
## Create the docker file
uh
##  Create the image
`docker build -t webserver-image -f Dockerfile .`  

## Run the image locally
`docker run --rm -p 8000:5000 webserver-image`

## Tag the image
`docker tag webserver-image us-central1-docker.pkg.dev/adventure-logger-408520/webserver/test-image:test`

## Push the image
`docker push us-central1-docker.pkg.dev/adventure-logger-408520/webserver/test-image:test`

## References
* https://cloud.google.com/artifact-registry/docs/docker/pushing-and-pulling
* https://learn.microsoft.com/en-us/dotnet/core/docker/build-container?tabs=windows&pivots=dotnet-8-0
* https://andrewlock.net/why-isnt-my-aspnetcore-app-in-docker-working/
* https://stackoverflow.com/questions/76498526/http-ports-when-running-asp-net-8-container-in-aks
