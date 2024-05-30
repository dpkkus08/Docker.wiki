# ****Install Docker Engine on Ubuntu****
https://docs.docker.com/engine/install/ubuntu/

Uninstall old versions - Run the following command to uninstall all conflicting packages:(https://docs.docker.com/engine/install/ubuntu/#uninstall-old-versions)

* > for pkg in docker.io docker-doc docker-compose docker-compose-v2 podman-docker containerd runc; do sudo apt-get remove $pkg; done

****Set up Docker's apt repository.****

# Add Docker's official GPG key:
* > sudo apt-get update
* > sudo apt-get install ca-certificates curl
* > sudo install -m 0755 -d /etc/apt/keyrings
* > sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
* > sudo chmod a+r /etc/apt/keyrings/docker.asc

# Add the repository to Apt sources:
*  > echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/ubuntu \
  $(. /etc/os-release && echo "$VERSION_CODENAME") stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
* > sudo apt-get update

****Install the Docker packages.****

* > sudo apt-get install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin

****Verify that the Docker Engine installation is successful by running the hello-world image.****

* > sudo docker run hello-world

# ****Building Docker Image****

## Step 1: Create the required Files and folders
Create a folder named nginx-image and create a folder named files

* > mkdir nginx-image && cd nginx-image
* > mkdir files
# Create a .dockerignore file
* > touch .dockerignore

##  Step 2: Create a sample HTML file and config file
When we build a Docker image for real-time projects, it includes the code and application configuration files.

For demonstration purposes, we will create a simple HTML file and a configuration file as our application code and package them using Docker. Below is an example of a basic index.html file, but feel free to create your own version if you prefer.

## cd into the files folder

* > cd files

## Create a index.html file

* > vi index.html

## Copy the following contents to the index.html from bakery website.html and save the file.

# Create a file name config

server {
    listen 80 default_server;
    listen [::]:80 default_server;
    
    root /usr/share/nginx/html;
    index index.html index.htm;

    server_name _;
    location / {
        try_files $uri $uri/ =404;
    }
}

# Choose a Base Image Create the Dockerfile

* > vi Dockerfile

Here’s the simple Dockerfile content for our use case. Add the content to the Dockerfile.

FROM ubuntu:18.04  
LABEL maintainer="kushwah.dpk08@gmail.com" 
RUN  apt-get -y update && apt-get -y install nginx
COPY files/config /etc/nginx/sites-available/default
COPY files/index.html /usr/share/nginx/html/index.html
EXPOSE 80
CMD ["/usr/sbin/nginx", "-g", "daemon off;"]

# Building Docker Image
nginx-image
├── Dockerfile
└── files
    ├── config
    └── index.html

* > docker build -t nginx:1.0 .

* `> docker build -t nginx /path/to/folder` 

* > docker images

* > docker run -d -p 9090:80 --name webserver nginx:1.0 

* > docker ps

* > sudo docker exec -it a6bddba3be68 bash


# Push Docker Image To Docker Hub

* > docker login

* > docker tag nginx:1.0 deepakkushwah/nginx:1.0

* > docker images

* > docker push deepakkushwah/nginx:1.0

* > sudo docker ps -a --size


# # # # # # # # # # # # # # # # # # # # # # 

   89  docker build -t my-apache2 .
   90  sudo docker build -t my-apache2 .
   91  ocker run -d --name my-running-app -p 8080:80 my-apache2
   92  sudo docker run -d --name my-running-app -p 8080:80 my-apache2
   93  sudo docker ps -a
   94  sudo docker exec -it 312664f8d1f7 bash


server {
    listen 80 default_server;
    listen [::]:80 default_server;

    root /usr/local/apache2/htdocs;
    index index.html index.htm;

    server_name _;
    location / {
        try_files $uri $uri/ =404;
    }
}



ubuntu@docker:~$ sudo cat webapp1/dockerfile
FROM httpd:2.4

COPY files/index.html /usr/local/apache2/htdocs/
COPY files/config /etc/apache2/sites-available/000-default.conf

######################################################################









