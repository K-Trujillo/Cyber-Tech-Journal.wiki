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
* `usermod -aG sudo [USERNAME]`: Adds a user to the sudo group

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
I encountered issues in regards to using Docker Compose; when using Docker Compose, it no longer uses `docker-compose`, but rather `docker compose`. As well, I had trouble configuring Ubuntu for connectivity with its `50-cloud-init.yaml` file. I had to adjust the gateway and local domains I typed in, and I had to edit `cloud.cfg`, `hosts` and `resolv.conf` in order to connect to my domain. I also had to edit the `cloud.cfg` file in order for the hostname to remain the same after restarting. YAML itself gave me trouble due to its formatting.

### Tip:
* Ensure your VMs are properly added to the network by checking the Ethernet connections.
* When adding a user, always do `adduser`
* Double check your YAML indenting!

## Setup Notes:

* When setting up an Ubuntu device in CLI, ensure that you edit the following files: `etc/netplan/50-cloud-init.yaml`, `etc/cloud/cloud.cfg`, `etc/hosts`, and `etc/resolv.conf`. These are needed to ensure proper connectivity. Especially ensure that you change your hosts file with your updated IP address and hostname as once you change them, it will not automatically update the file. Here is an example of a netplan config file:

**50-cloud-init.yaml**

<img width="511" height="258" alt="netplan" src="https://github.com/user-attachments/assets/823075b4-c064-451b-8dd8-ba7de90eb076" />

**resolv.conf:**

<img width="554" height="355" alt="deliverable0a" src="https://github.com/user-attachments/assets/9a5101b2-5e67-4f55-8167-459125c5193d" />

**hosts:**

<img width="403" height="145" alt="hosts" src="https://github.com/user-attachments/assets/0aefdade-c3d2-4cfd-ba62-c0e06e0949bb" />

**cloud.cfg:**

<img width="526" height="327" alt="cloud" src="https://github.com/user-attachments/assets/655530d6-9e1b-418f-b22d-19afb52d8976" />

**Here is a Docker Compose file example for creating a WordPress image:**

<img width="441" height="393" alt="compose" src="https://github.com/user-attachments/assets/38c3cd6f-c6fd-4d85-9c11-9dcc4f666dbe" />
