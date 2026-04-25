# Lab Ansible
## Lab Description:
In this lab, we installed Ansible to manage both Linux and Windows VMs, managing features and playbooks.

## Useful Commands:

* `sudo apt install ansible sshpass python3-paramiko`: Allows the installation of Ansible
- `ansible --version`: Shows the current version of Ansible installed
- `ssh-keygen -t rsa`: Creates an SSH key for use
- `ssh-copy-id [USERNAME]@[IP ADDRESS]`: Copies over an SSH key to another computer to allow for passwordless SSH
- `ansible all -m ping -i [INVENTORY.TXT FILE]`: Pings all IP addresses listed in the inventory text file to test for connectivity to prepare for Ansible use
- `ansible all -a id -i [INVENTORY.TXT FILE]`: Shows the ID of the deployer user for Ansible
- `ansible-galaxy role install Avery-Luther.rockywebmin -p [PATH/FOR/ANSIBLE PLAYBOOK]`: Installs Webmin for Ansible
- `ansible-playbook -i [INVENTORY.TXT FILE] [PATH/TO/ANSIBLE PLAYBOOK TXT.YAML]`: Runs the ansible playbook created
- `Set-ItemProperty "HKLM:\Software\Microsoft\Powershell\1\ShellIds" -Name ConsolePrompting -Value $true` and `New-ItemProperty -Path HKLM:\SOFTWARE\OpenSSH -Name DefaultShell -Value "C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe" -PropertyType String -Force`: Sets Powershell to be the default shell for SSH
- `ssh [USERNAME]@[DOMAIN NAME]@[HOST NAME]`: SSH into a Windows device

## Issues Encountered:
I encountered a few issues at the start of the lab regarding SSH from the controller to the two Ansible Linux VMS. When sending the SSH keys from the controller to ansible02, it still wouldn't allow me to SSH without a password. Eventually after resending keys a few times, I was able to perform a passwordless SSH into ansible02 from the controller. Later on in the lab while I was preparing MGMT01 for Windows Ansible, I could no longer use PuTTY to access the controller. This turned into a larger problem as I couldn't SSH from the outside from any VM into the controller. Because of this, it prevented me from going further into the lab than what I would have liked. I believe that through trying to fix SSH for ansible02 with the keys, I somehow prevented SSH from any other VM. Had this not have occurred, I would have been able to prepare MGMT01 for Ansible work and would have created a playbook for it.