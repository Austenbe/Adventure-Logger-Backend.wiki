## Prerequisites 
* Install then setup Google CLI with `gcloud init`
* Install Docker

## Configure docker to use gcloud authentication for the glcoud repository
`gcloud auth configure-docker us-central1-docker.pkg.dev`
## Create the docker file
##  Create the image
`dotnet publish --os linux --arch x64 -p:PublishProfile=DefaultContainer -c Release`  
or  
`docker build -t counter-image -f Dockerfile .`  

## Tag the image
`docker tag counter-image us-central1-docker.pkg.dev/adventure-logger-408520/webserver/test-image:test`

## Push the image
`docker push us-central1-docker.pkg.dev/adventure-logger-408520/webserver/test-image:test`

## References
* https://cloud.google.com/artifact-registry/docs/docker/pushing-and-pulling
* https://learn.microsoft.com/en-us/dotnet/core/docker/build-container?tabs=windows&pivots=dotnet-8-0
* https://andrewlock.net/why-isnt-my-aspnetcore-app-in-docker-working/
* https://stackoverflow.com/questions/76498526/http-ports-when-running-asp-net-8-container-in-aks
