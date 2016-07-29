This document describes a sample development environment setup based on Docker, using the available Dockerfile in the repository.

These instructions can be used on Windows, Mac and Linux based Development boxes. The included Docker image is based on Ubuntu and provides instructions for a Linux based compile. We don't have instructions yet for other Docker images. 

# Install Docker 

Docker is available at [https://docker.io](https://docker.io). Download and install the Docker version suitable for your platform. 

For best performance, after setup, open Docker settings and setup for as many cores possible (as supported by your machine). Also setup atleast 4-8GB of memory as default. 

# Clone Git repository 

To begin, clone the Git repo into a local folder on your machine. 

    $git clone https://github.com/mitls/mitls-fstar.git 

# Build Docker image 

The first step in using Docker is to build the custom image. 

Change to the clone folder or if you just downloaded the Dockerfile switch to the folder where you have the file. 

    $cd mitls-fstar
    $docker build

The image should successfully build and will end with a message showing a container id. 
    
    Successfully built dc4f1a1e7831 //Sample id shown

To check Docker has registered the image successfully, run the following command 
    $ docker images

# Run Docker image 


## Run Docker image without mounting Git Repo folder

# Compile FStar and miTLS sources