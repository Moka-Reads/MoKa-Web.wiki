The website itself is deployed via a Dockerfile which is why we have a lot of support for Docker and would like to bring improvement to the image created since it can bring benefits to the production build. 

I don't like running long commands, and if I need to do it often then I prefer using `Makefile` although `just` is also being considered. 

1. To start with the docker deployment you will need to create the `moka-web` image using the command `make build_docki`. 
2. To create the docker container `moka_reads`, you will need to run the command `make start_container` 

All docker related commands under the `Makefile`: 
- `build_docki`: Builds the docker image `moka-web:latest` 
- `start_container`: Runs the image in a container `moka_reads` 
- `stop_container`: Stops the container `moka_reads` 
- `rm_container`: Removes the container 
- `exec_it`: Runs the container interactively in a shell environment 


