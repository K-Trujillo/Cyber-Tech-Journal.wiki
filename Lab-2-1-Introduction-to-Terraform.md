# Class Introduction to Terraform
## Lab Description:
In this lab, we learned the basics of Terraform and instead of using the command line to run our KVMs and Docker images, we used Terraform's .tf files to manage them instead.

## Screenshots:

#### Docker:
- Docker was the easier of the two to complete. It required us to make a `main.tf` HCL file and run it using `terraform apply`. I did have to use `sudo` to run Terraform and have it execute properly.
<img width="957" height="627" alt="deliverable1a" src="https://github.com/user-attachments/assets/11050dab-3dc7-4f08-8f3e-da2b6745eab6" />
<img width="1301" height="170" alt="deliverable1b" src="https://github.com/user-attachments/assets/92b3c411-03d0-418f-8210-55ba0484f3d2" />
<img width="1526" height="292" alt="deliverable1d" src="https://github.com/user-attachments/assets/458ea676-1e10-4e1c-ae1f-bf2617322b0f" />

- HCL script
```hcl
# Need
variable "student_name" {
  type        = string
  description = "Your student identifier (e.g., jsmith, mgarcia)"

  validation {
    condition     = can(regex("^[a-z]{2,10}$", var.student_name))
    error_message = "Student name must be 2-10 lowercase letters."
  }
}

variable "host_port" {
  description = "Port on the host"
  type        = number
  default     = 8080
}

# Baby's first Terraform config
terraform {
  required_providers {
    docker = {
      source  = "kreuzwerker/docker"
      version = "~> 3.0"
    }
  }
}

provider "docker" {}

resource "docker_image" "nginx" {
  name = "nginx:latest"
}

resource "docker_network" "lan" {
  name = "${var.student_name}-sys350-lan"
}

resource "docker_container" "web_server" {
  name  = "${var.student_name}-web-server"
  image = docker_image.nginx.image_id

  ports {
    internal = 80
    external = var.host_port
  }

  networks_advanced {
    name = docker_network.lan.name
  }

  volumes {
    volume_name    = docker_volume.web_data.name
    container_path = "/usr/share/nginx/html"
    read_only      = false
  }
}

resource "docker_volume" "web_data" {
  name = "${var.student_name}-ngnix-html"
}

output "container_ip" {
  value = docker_container.web_server.network_data[0].ip_address
}
```

#### KVM:
- libvirt was the harder one of the two to complete. It required us to make a `main.tf` HCL file and run it using `terraform apply`. I had to use `sudo` to run it, although I ran into a couple issues trying to get it to work. Eventually I got it to run properly and produce the results below.
<img width="997" height="635" alt="deliverable2a" src="https://github.com/user-attachments/assets/2894d604-0005-4e27-87ad-d5df004e6afa" />
<img width="1316" height="435" alt="deliverable2a-working" src="https://github.com/user-attachments/assets/30d23224-f196-4a64-abaa-72a5cbd573fb" />
<img width="940" height="247" alt="deliverable2b-working" src="https://github.com/user-attachments/assets/2a60ccb2-5939-49c8-83d7-bb52726f0dd5" />

- HCL Script
```hcl
# Need
variable "student_name" {
  type        = string
  description = "Your student identifier (e.g., jsmith, mgarcia)"

  validation {
    condition     = can(regex("^[a-z]{2,10}$", var.student_name))
    error_message = "Student name must be 2-10 lowercase letters."
  }
}

variable "vm_memory" {
  description = "VM memory in KiB"
  type        = number
  default     = 1048576 # 1 GB
}

variable "vm_vcpu" {
  description = "Number of virtual CPUs"
  type        = number
  default     = 4
}

# KVM Setup
terraform {
  required_providers {
    libvirt = {
      source  = "dmacvicar/libvirt"
      version = "~> 0.9"
    }
  }
}

provider "libvirt" {
  uri = "qemu:///system"
}

resource "libvirt_network" "lan" {
  name      = "${var.student_name}-lan"
  autostart = true

  forward = {
    mode = "nat"
  }

  ips = [{
    address = "192.168.100.1"
    prefix  = 24
    family  = "ipv4"

    dhcp = {
      ranges = [{
        start = "192.168.100.100"
        end   = "192.168.100.254"
      }]
    }
  }]
}

# Took from HTML because I am having 500 issues <3
resource "libvirt_pool" "default" {
  name = "${var.student_name}-default"
  type = "dir"

  target = {
    path = "/var/lib/libvirt/images"
    permissions = {
      owner = 64055
      group = 64055
      mode  = "0750"
    }
  }
}

resource "libvirt_volume" "ubuntu_base" {
  name = "ubuntu-base.qcow2"
  pool = "${var.student_name}-default"
  target = {
    format = {
      type = "qcow2"
    }
  }

  create = {
    content = {
      url = "https://cloud-images.ubuntu.com/noble/current/noble-server-cloudimg-amd64.img"
    }
  }

  depends_on = [libvirt_pool.default]
}

resource "libvirt_volume" "ubuntu_disk" {
  name     = "${var.student_name}-ubuntu-server.qcow2"
  pool     = libvirt_pool.default.name
  capacity = 42949672960

  target = {
    format = {
      type = "qcow2"
    }
  }

  backing_store = {
    path = libvirt_volume.ubuntu_base.path
    format = {
      type = "qcow2"
    }
  }
}

resource "libvirt_domain" "ubuntu_server" {
  name   = "${var.student_name}-ubuntu-server"
  memory = var.vm_memory
  vcpu   = var.vm_vcpu
  type   = "kvm"

  os = {
    type         = "hvm"
    type_arch    = "x86_64"
    type_machine = "q35"
  }

  devices = {
    disks = [{
      source = {
        volume = {
          pool   = "${var.student_name}-default"
          volume = libvirt_volume.ubuntu_disk.name
        }
      }
      target = {
        bus = "virtio"
        dev = "vda"
      }
      driver = {
        type = "qcow2"
      }
    }]

    interfaces = [{
      type  = "network"
      model = { type = "virtio" }
      source = {
        network = {
          network = libvirt_network.lan.name
        }
      }
    }]

    graphics = [{
      vnc = {
        auto_port = true
        listen    = "127.0.0.1"
      }
    }]
  }

  running = true
}

output "network_address" {
  value = "Network '${libvirt_network.lan.name}' CIDR: 192.168.100.0/24, Gateway: 192.168.100.1"
}

output "vm_name" {
  value = libvirt_domain.ubuntu_server.name
}
```

#### Github:
- I created a GitHub repository to house the scripts. However, while I made a .gitignore, I didn't realize that there would be another file produced that contains hashes and even though I added the file to the gitignore afterwards, the file still appears in the commit history.
<img width="1185" height="281" alt="deliverable3" src="https://github.com/user-attachments/assets/4b2a0804-2d63-42d5-93fd-3562bfc5765a" />
<img width="412" height="342" alt="image" src="https://github.com/user-attachments/assets/a749482a-ea8d-4218-b344-3fec39a67d7f" />


## Reflection

This lab took me longer than I thought it would as I was figuring out how to use Terraform while also trying to do the steps in the lab as well. I decided to write most of the scripts by hand and only copied and pasted a few things. Doing it by hand helped me to figure out how HCL scripts worked as I encountered a lot of errors when running `terraform init` to validate the files. Most of the mistakes ended up being missing quotation marks or brackets and were easy fixes. I did encounter an issue with the libvirt part of the lab. Before I started the lab, I accidentally deleted the `/var/lib/libvert/images` directory attempting to remove my previous images. This caused an issue when I initially tried applying the configuration file. After remaking it, I had to go on a journey trying to figure out how to fix the permissions in order to get it to work. Unfortunately I didn't read below until about an hour and a half into debugging that said to disable a specific configuration in the `/etc/libvirt/qemu.conf` file, which immediately fixed my problems after I ran it. I also had issues with setting up the repository as even though I made a gitignore file, a singular file slipped through and I had to update and remove the file by hand in the repository and push the changes. The GitHub repo is set up, I just have it private as I am unsure if the hashes are safe to view at all.