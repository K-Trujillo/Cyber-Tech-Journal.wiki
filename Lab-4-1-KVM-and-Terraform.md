# KVM and Terraform
## Lab Description:
In this lab, we used Terraform to create a new Windows Server.

## Useful Commands
- `terraform init`
- `terraform plan -var ["VARS=VAR"]`
- `terraform apply -var ["VARS=VAR"]`
- `terraform destroy -var ["VARS=VAR"]`
- `virsh vncdisplay [SERVER NAME]`
- `virsh domifaddr [SERVER NAME]`

## Screenshots:
#### Windows Server
- Successful application of the HCL script:
<img width="1142" height="317" alt="deliverable1" src="https://github.com/user-attachments/assets/870350ee-9bcc-42ee-9bd6-d8cd469923d6" />

- Showing the VNC port & IP. I did have issues with Spice & VNC, so instead I used Cockpit to access the VMs.
<img width="947" height="410" alt="deliverable2" src="https://github.com/user-attachments/assets/06c4fa65-200a-40c0-bf6e-010704c69ec7" />

- Displaying the Windows Server in Cockpit, accessed with the default credentials and enabling RDP on the device.
<img width="1592" height="705" alt="deliverable3" src="https://github.com/user-attachments/assets/6ab8a91b-9016-4416-ac27-7bd5468c8db5" />

- Destroying the server using Terraform
<img width="1367" height="257" alt="deliverable5" src="https://github.com/user-attachments/assets/f9691da8-316c-4f26-869c-ac70f74eb6c5" />

- All of the HCL files and the var file for Terraform
<img width="971" height="242" alt="deliverable4" src="https://github.com/user-attachments/assets/ce75114b-6111-4344-be28-7368c461eeb8" />

#### HCL Script
```hcl
# Header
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

# Necessary Vars - transferred to dedicated HCL file
#variable "student_name" {
#  type        = string
#  description = "Your student identifier (e.g., jsmith, mgarcia)"
#  validation {
#    condition     = can(regex("^[a-z]{2,10}$", var.student_name))
#    error_message = "Student name must be 2-10 lowercase letters."
#  }
#}

#variable "cpu_cores" {
#  description = "Number of CPU cores"
#  type        = number
#  default     = 4
#}

#variable "ram_size" {
#  description = "RAM in KiB (2097152 = 2 GB)"
#  type        = number
#  default     = 2097152
#}

#variable "image_path" {
#  description = "URL or path to the qcow2 base image"
#  type        = string
#  default     = "/opt/images/win2k25.qcow2"
#}

#variable "vm_name" {
#  description = "Name of the virtual machine"
#  type        = string
#  default     = "dc1"
#}

# HCL itself
resource "terraform_data" "disk" {
  input = {
    name  = "${var.student_name}-${var.vm_name}"
    image = var.image_path
  }

  provisioner "local-exec" {
    command = "sudo cp ${var.image_path} /var/lib/libvirt/images/${var.student_name}-${var.vm_name}.qcow2"
  }

  provisioner "local-exec" {
    when    = destroy
    command = "sudo rm -f /var/lib/libvirt/images/${self.input.name}.qcow2"
  }
}

resource "libvirt_domain" "windows_server" {
  name        = "${var.student_name}-${var.vm_name}"
  memory      = var.ram_size
  memory_unit = "KiB"
  vcpu        = var.cpu_cores
  type        = "kvm"
  autostart   = true

  cpu = {
    mode = "host-passthrough"
  }

  os = {
    type         = "hvm"
    type_arch    = "x86_64"
    type_machine = "q35"
    boot_devices = [{ dev = "hd" }]
  }

  features = {
    acpi = true
    apic = {}
  }

  devices = {
    disks = [
      {
        source = {
          file = {
            file = "/var/lib/libvirt/images/${var.student_name}-${var.vm_name}.qcow2"
          }
        }
        driver = {
          type = "qcow2"
        }
        target = {
          dev = "sda"
          bus = "sata"
        }
      }
    ]

    interfaces = [
      {
        source = {
          network = {
            network = "default"
          }
        }
        model = {
          type = "e1000e"
        }
      }
    ]

    graphics = [
      {
        spice = {
          auto_port = true
          listen    = "0.0.0.0"
        }
      }
    ]
   
    serials = [
      {
        type = "pty"
      }
    ]

    consoles = [
      {
        type = "pty"
        target = {
          type = "serial"
          port = 0
        }
      }
    ]
  }

  depends_on = [
    terraform_data.disk
  ]

  running = true
}

# Outputs - transferred to dedicated HCL file
#output "vm_name" {
#  value = "${var.student_name}-${var.vm_name}"
#}
#output "vnc_display" {
#  value = "virsh vncdisplay ${var.student_name}-${var.vm_name}"
#}
```

## Reflection
1. What did you like the most about this exercise?
   - What I enjoyed most about this lab was both getting more experience working with Terraform, and creating a new server that I can interact with. I enjoy creating scripts as they remind me of coding, which I also enjoy. It's fun being able to create a file and run it, producing a fully functioning server in roughly an hour or two.
2. What did you like the least about this exercise?
   - What I liked least about the lab was the waiting. It took roughly an hour each time to build the VM using Terraform, which was inconvenient as there were times that I needed to leave my laptop to do something else. I couldn't let my laptop screen turn off otherwise it would kick me out of the session and I would have to restart it all over. I also had a lot of issues regarding debugging my script which was stressful at first and I was stuck on certain steps for a while.

## Repository
Repo - https://github.com/K-Trujillo/sys350/tree/master/KVM/windows-server