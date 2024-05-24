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
* > Create a .dockerignore file
* > touch .dockerignore

##  Step 2: Create a sample HTML file and config file
When we build a Docker image for real-time projects, it includes the code and application configuration files.

For demonstration purposes, we will create a simple HTML file and a configuration file as our application code and package them using Docker. Below is an example of a basic index.html file, but feel free to create your own version if you prefer.

## cd into the files folder

* > cd files

## Create a index.html file

* > vi index.html

## Copy the following contents to the index.html and save the file.

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Kota Bakery</title>
    <style>
        /* CSS styles can be placed here or linked from an external file */
        body {
            font-family: Arial, sans-serif;
            margin: 0;
            padding: 0;
        }
        header {
            background-color: #191970;
            padding: 20px;
            text-align: center;
        }
		header h1 {
            color: white; /* Changed color to white */
        }
        nav {
            background-color: #00BFFF;
            color: #fff;
            padding: 10px;
            text-align: center;
        }
        nav a {
            color: #fff;
            text-decoration: none;
            padding: 10px;
            margin: 0 5px;
        }
        nav a:hover {
            background-color: #555;
        }
        .container {
            width: 80%;
            margin: auto;
            overflow: hidden;
        }
        .main-content {
            float: left;
            width: 70%;
            padding: 20px;
        }
        .sidebar {
            float: right;
            width: 30%;
            padding: 20px;
        }
        footer {
            background-color: #00BFFF;
            color: #fff;
            text-align: center;
            padding: 20px 0;
            clear: both;
        }
    </style>
</head>
<body>
    <header>
        <h1>Kota Bakery</h1>
    </header>
    <nav>
        <a href="#">Home</a>
        <a href="#">About Us</a>
        <a href="#">Menu</a>
        <a href="#">Contact Us</a>
    </nav>
    <div class="container">
        <div class="main-content">
            <h2>Welcome to Kota Bakery</h2>
            <p>Explore our delicious range of baked goods made with love and care.</p>
            <p>From fresh bread to mouth-watering pastries, we have something for everyone.</p>
        </div>
        <div class="sidebar">
            <h3>Opening Hours</h3>
            <p>Monday - Friday: 8am - 6pm</p>
            <p>Saturday - Sunday: 9am - 5pm</p>
        </div>
    </div>
    <footer>
        <p>&copy; 2024 Kota Bakery. All rights reserved.</p>
    </footer>
</body>
</html>

Press esc key and :wq for save and close

## Create a file name config

* > vi config

# Copy the following configurations to the config file.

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

# Push Docker Image To Docker Hub

* > docker login

* > docker tag nginx:1.0 deepakkushwah/nginx:1.0

* > docker images

* > docker push deepakkushwah/nginx:1.0

* > sudo docker ps -a --size






