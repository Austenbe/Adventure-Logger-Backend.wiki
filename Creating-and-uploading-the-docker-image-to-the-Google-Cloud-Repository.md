## Prerequisites 
* Install then setup Google CLI with `gcloud init`
* Install Docker

### Configure docker to use gcloud authentication
In order to upload your image you need to configure docker to use the gcloud service you just installed to authenticate you.  
**YOU ONLY DO THIS ONCE AFTER YOU INSTALL THE PREREQUISITES**  
Run the command:  
`gcloud auth configure-docker us-central1-docker.pkg.dev`

## Commands
**Make sure you are in the root of the repository for all these commands**   

###  Create the image
This creates the docker container image  
`docker build -t webserver-image -f Dockerfile .`  

### Test the image locally
only do this if you want  
`docker run --rm -p 8000:5000 webserver-image`

### Tag the image
Google needs to know where the image should go and this is done with a tag    
`docker tag webserver-image us-central1-docker.pkg.dev/adventure-logger-408520/webserver/test-image:latest`

### Push the image
This uploads the image to Google image storage  
`docker push us-central1-docker.pkg.dev/adventure-logger-408520/webserver/test-image:latest`

### Deploy the image
This tells google to deploy the just uploaded image to the internet  
`gcloud run deploy webserver-image --image=us-central1-docker.pkg.dev/adventure-logger-408520/webserver/test-image:latest --region=us-central1`

## References
* https://cloud.google.com/artifact-registry/docs/docker/pushing-and-pulling
* https://learn.microsoft.com/en-us/dotnet/core/docker/build-container?tabs=windows&pivots=dotnet-8-0
* https://andrewlock.net/why-isnt-my-aspnetcore-app-in-docker-working/
* https://stackoverflow.com/questions/76498526/http-ports-when-running-asp-net-8-container-in-aks
