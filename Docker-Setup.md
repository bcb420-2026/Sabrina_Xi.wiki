# Base Docker Image

Docker (and Docker desktop) is a software that allows the containerization of applications. In our case, we are using Docker to run a containerized version of Rstudio and R. 

I pulled the Docker image for this class with the following command: 
```
docker pull risserlin/bcb420-base-image:winter2026
```
and ran it using the command:
```
docker run -e PASSWORD=changeit -v ${PWD}:/home/rstudio/projects -p 8787:8787 risserlin/bcb420-base-image:winter2026
```

# HW1 Docker Image

I created a Dockerfile based on the base image that installed all the necessary packages. I built the image using the Dockerfile with the following command:
```
docker build -t hw1 ./Dockerfile
``` 
and ran it using the command:
```
docker run -e PASSWORD=changeit -v ${PWD}:/home/rstudio/projects -p 8787:8787 hw1
```
