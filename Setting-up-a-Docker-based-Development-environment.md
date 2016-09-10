This document describes a sample development environment setup based on Docker, using the available Dockerfile in the repository.

These instructions can be used on Windows, Mac and Linux based Development boxes. The included Docker image is based on Ubuntu and provides instructions for a Linux based compile. We don't have instructions yet for other Docker images. 

# Install Docker 

Docker is available at [https://docker.io](https://docker.io). Download and install the Docker version suitable for your platform. See also [Running F* from a docker image](https://github.com/FStarLang/FStar/wiki/Running-F%2A-from-a-docker-image) from the F* Wiki. 

For best performance, after setup, open Docker settings and setup for as many cores possible (as supported by your machine). Also setup atleast 4-8GB of memory as default. 

# Clone Git repository 

To begin, clone the Git repo into a local folder on your machine. 

    $git clone https://github.com/mitls/mitls-fstar.git 

# Build Docker image 

The first step in using Docker is to build the custom image. 

Change to the clone folder or if you just downloaded the Dockerfile switch to the folder where you have the file. 

    $cd mitls-fstar
    $docker build -t mitls-ubuntu . 

The image should successfully build and will end with a message showing a container id. 
    
    Successfully built dc4f1a1e7831 //Sample id shown

**You will have to build the Docker image only once**

To check Docker has registered the image successfully, run the following command (Sample id shown, your container id might vary) 

    $ docker images

    REPOSITORY          TAG                 IMAGE ID            CREATED             SIZE
    mitls-ubuntu        latest              dc4f1a1e7831        12 minutes ago      855.2 MB

# Run Docker image 

We will run the Docker image with the host folder mounted by default. This way the host folder can be used for Editing and Development and Docker for compilation. The host folder location might vary and will have a different syntax on Windows, i.e., it will include your volume name as `/c/Users...`. 

    docker run -t -i -v /Users/vkanne/mitls-dev/mitls-fstar/:/home/mitls-fstar mitls-ubuntu /bin/bash

Here 
`/Users/vkanne/mitls-dev/mitls-fstar` is my home folder 
`/home/mitls-fstar` is the folder where this source code will be mounted 
`mitls-ubuntu` is the name of the image we just built 
`/bin/bash` instructs Docker to start the bash shell 

You should now see a Linux command prompt with root@<some id>. Your Docker image is ready and running. 

*Pitfalls on Windows:* Be sure to activate `C:` as a shared drive in the docker settings and to add it in front of your path as `/c/Users...`. 

## Run Docker image without mounting Git Repo folder

Some developers might choose to clone the Git repo inside the Docker image. In such a case you can use the simpler command to run the Docker image and open a shell. 

    docker run -t -i mitls-ubuntu /bin/bash


# Compile FStar and miTLS sources

Once in the bash shell from the Docker image you can run the required steps to compile fstar and mitls

    root@3077c4233e59:~# cd /home/mitls-fstar/ 
    root@3077c4233e59:/home/mitls-fstar# git submodule init  
    Submodule '.fstar' (https://github.com/FStarLang/FStar.git) registered for path '.fstar'  
    root@3077c4233e59:/home/mitls-fstar# git submodule update  
    root@3077c4233e59:/home/mitls-fstar#  make -C .fstar/src/ocaml-output   
    root@3077c4233e59:/home/mitls-fstar#  make -C src/tls all-ver -k -j 2   

The Docker images should save you a good amount of time to setup and compile this project. Look out for updates in the future to support more development environments. 