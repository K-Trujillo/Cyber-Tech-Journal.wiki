# Lab 04
## Lab Description:
In this lab, we installed and configured Docker and imported images for it. Finally, we created a WordPress page using Docker.

## Useful Commands:

* `etc/netplan/50-cloud-init.yaml`: File used to configure Ubuntu connectivity
* `etc/cloud/cloud.cfg`: File used to configure Ubuntu such as hostname and SSH
* `etc/hosts`: File used to add hosts
* `etc/resolv.conf`: File used to add named servers and gateways
* `docker run hello-world`: Installs hello-world Docker image, you can use this to see if your Docker is working properly
* `docker search [SEARCH TERM]`: Searches for images of the same name from Docker Hub
* `systemctl status docker`: Shows the up status of Docker
* `docker version`: Shows the current version of Docker installed
* `docker images`: Shows all downloaded images
* `docker run -it [IMAGE NAME]`: Runs the Docker image
* `docker run -d -P docker/getting-started`: Downloads the getting started image along with its dependencies
* `docker ps`: Shows all running Docker images as well as the ports they are on and other information on them
* `docker stop [IMAGE NAME]`: Stops the specified image
* `docker compose up -d`: Deploys the newly created Docker compose file
* `docker compose down`: Stops and removes the container
* `docker compose down -v`: Deletes all data and named volumes from the container

## Commands to Install Docker:

* `sudo apt install ca-certificates curl gnupg`
* `sudo install -m 0755 -d /etc/apt/keyrings`
* `curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg`
* `sudo chmod a+r /etc/apt/keyrings/docker.gpg`
* `echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/ubuntu $(. /etc/os-release && echo "$VERSION_CODENAME") stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null`
* `sudo apt update`
* `apt-cache policy docker-ce`
* `sudo apt install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin`
* `sudo systemctl status docker`
* `sudo usermod -aG docker [USERNAME]`: Use this to allow a user to use Docker without needing to prefix it with sudo
* `sudo usermod -aG docker [USERNAME]`: Explicitly adds a user to the Docker group

## Commands to install Docker Compose

* `sudo curl -L "https://github.com/docker/compose/releases/download/[RELEASE VERSION]/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose`
* `sudo chmod +x /usr/local/bin/docker-compose`
* `docker compose --version`

## Issues Encountered:
I had to install nslookup and tcpdump on nmon01 and web01 respectively as they were not installed natively on those VMs. As well, web01's connectivity went down one evening over the weekend where it could not ping outside of the domain, and wks01's firewall prevented web01 from pinging it.

### Tip:
* Ensure your VMs are properly added to the network by checking the Ethernet connections.

## Setup Notes:

* When setting up remote management, go to the Windows VM you want to manage and enable remote management on it (command shown above).
* If you're having issues with nslookup not showing the correct DNS information after changing it on a different machine, remember to flush the DNS cache