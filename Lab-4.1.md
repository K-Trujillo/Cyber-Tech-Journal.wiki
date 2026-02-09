# Lab 4.1
## Lab Description:
Wazuh Installation

## Useful Commands:

**Ubuntu:**
* `curl -sO https://packages.wazuh.com/4.3/wazuh-install.sh && sudo bash ./wazuh-install.sh -a -i`: Installs Wazuh on the Ubuntu machine

**Rocky:**
* `sudo dnf install chkconfig`: Installs chkconfig on the machine
* `sudo WAZUH_MANAGER='[IP ADDRESS OF WAZUH MANAGER]' WAZUH_AGENT_GROUP='[AGENT GROUP]' yum install https://packages.wazuh.com/4.x/yum/wazuh-agent-4.3.11-1.x86_64.rpm`: Deploys the Wazuh agent on the Rocky/CentOS device (when installing the agent, the interface will give you the command to copy and paste, same with the commands below)
* `sudo systemctl daemon-reload`: Reloads the daemon
* `sudo systemctl enable wazuh-agent`: Enables the agent
* `sudo systemctl start wazuh-agent`: Starts the wazuh agent on the machine

**Tips:**
* Make sure to remember the password generated! Like she said, it's very long and you need to type it in correctly
* To access the interface, type in `https://<wazuh-dashboard-ip>` (It HAS to be https!)
* Make sure to reload the interface after setting up the new agent!

## Issues Encountered:
Encountered an issue installing Wazuh through an SSH session from MGMT01. I had to go to the Wazuh machine itself to install Wazuh properly.