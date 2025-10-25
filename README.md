# MSES602_ansible

## Lab #2: Automation Using Ansible

### Preparation
Complete the assigned readings prior to beginning this lab.  
The article provides background on **Infrastructure as Code (IaC)** and how it fits into **DevOps**.  

Make sure you have your **Ubuntu 20.04 Virtual Machine** working.

---

### Introduction
In this lab, you will experience the use of automation for creating and maintaining a build environment using **Ansible**, a popular open-source automation tool (Infrastructure as Code).  

The environment you create here will be used for a **Continuous Integration** lab in Week 5.

> From the official [Ansible documentation](https://docs.ansible.com/):
>
> “Ansible is an IT automation tool. It can configure systems, deploy software, and orchestrate more advanced IT tasks such as continuous deployments or zero downtime rolling updates.
>
> Ansible’s main goals are simplicity and ease-of-use. It also has a strong focus on security and reliability, featuring a minimum of moving parts, usage of OpenSSH for transport (with other transports and pull modes as alternatives), and a language that is designed around auditability by humans–even those not familiar with the program.”

---

### Requirements
This lab was developed using **Ubuntu 20.04**.  
Do not use anything earlier. If you use a different version and encounter issues, post in your class discussion to troubleshoot.  

>  Hint: If a command doesn’t work the first time, try executing it as `sudo`.  
> Collaboration is a key goal of DevOps.

For this lab, research any unfamiliar commands and include what you learn in your **lab analysis**.

---

### Background Reading
Review the following resources before proceeding:

- [Getting Started with Ansible](https://docs.ansible.com/ansible/latest/getting_started/index.html)
- [Creating a Playbook — Ansible Documentation](https://docs.ansible.com/ansible/latest/playbook_guide/playbooks_intro.html)
- [A Beginner’s Guide to SSH for Remote Connection on Linux](https://opensource.com/article/20/9/ssh-keygen)  
  *(Kenlon, S., Red Hat, September 7, 2020)*

If you find other good tutorials on SSH or security protocols, share them in the class discussion.

---

### Create a Build Environment

### 1. Login to Your VM
Default credentials:
```bash
username: [see lab 2 doc]
password: [see lab 2 doc]
```

### 2. Install and test Ansible

Open a terminal window (Right-click on an empty part of the desktop) and run:
```bash
# Update package list
sudo apt-get update

# Install pip for Python 3 if not already installed
sudo apt-get install -y python3-pip

# Install Ansible using pip
python3 -m pip install --user ansible
```
Note: The `--user` flag installs Ansible for your local user only, inside `~/.local/bin`.
You’ll need to add this directory to your `PATH`

Add it to your PATH:

```bash
# Add the following line at the end of the file:
export PATH=$PATH:~/.local/bin
```
*Press `Ctrl+X` to exit nano. It will prompt if you to save: Press `Y` for yes*

Since you made changes to the `.bashrc` file you need to source it:

```bash
source ~/.bashrc
```

### 3. Edit /etc/ansible/hosts

```bash
# Create the ansible directory
sudo mkdir -p /etc/ansible

# Create and edit the hosts file
sudo nano /etc/ansible/hosts
```
Add the following lines:

```bash
# localhost
127.0.0.1
```

*Press `Ctrl+X` to exit nano. It will prompt if you to save: Press `Y` for yes*

Test the installation:

```bash
ansible all --list-hosts
```

### 4. Test SSH Connectivity

```bash
ansible 127.0.0.1 -k -m ping
```
*`127.0.0.1` - the host/ip to connect to (localhost in this case)*

*`-k` - Ask for SSH password*

*`-m ping` Use the "ping" module*

You should see an authentication error — this is expected.

### 5. Install sshpass

```bash
# Install sshpass
sudo apt-get -y install sshpass

# Test SSH connectivity to Ansible again
ansible 127.0.0.1 -k -m ping
```

### 6. Configure SSH Keys

To allow Ansible to connect without passwords, generate and copy SSH keys:

```bash
# Generate ssh-keygen (you can hit enter through the prompts to leave them as defaults)
ssh-keygen -t rsa

# Copy SSH to localhost
ssh-copy-id -i localhost
```

Then test again:

```bash
ansible 127.0.0.1 -m ping
```


### Using Ansible Galaxy

Ansible Galaxy is Ansible’s community hub for sharing prepackaged content known as roles.

Visit [Ansible Galaxy](https://galaxy.ansible.com/)
.

Add a few roles to your local repository:

```bash
# Install ansible role
ansible-galaxy install lean_delivery.jenkins
```

Role documentation: [lean_delivery.jenkins](https://galaxy.ansible.com/lean_delivery/jenkins)

### Configure Ansible for Continuous Integration

1. Download the Playbook Repository
    ```bash
    # Change directory to your home directory
    cd ~

    # Go into your projects directory
    cd Projects

    # Clone the course repo
    git clone https://github.com/RegisUniversity/MSES602_ansible.git
    ```
2. Run the CI Playbook
    ```bash
    # Change directory into the playbooks directory
    cd ~/Projects/MSES602_ansible/playbooks

    # List services in the playbooks directory
    ls
    ```

    *The `ls` output should show these files: `ci-infrastructure.yml`  `commands.txt`  `jenkins-geerlingguy.yml`  `sonar`  `sonarqube.yml`  `sonar.service`*

  
    Locate the file ci-infrastructure.yml, then execute:
    ```bash
    ansible-playbook ci-infrastructure.yml --ask-become-pass
    ```
    *`ansible-playbook` -run a playbook instead of a single ad-hoc command*

    *`ci-infrastructure.yml` - The playbook file to execute (this file already exists in the `playbooks` directory of the repo - see you `ls` command output)*

    *`--ask-become-pass` - Ask for sudo password*


    
### Verify Jenkins Installation

1. Confirm Jenkins Is Running
    ```bash
    ps -ef | grep jenkins
    ```
    *`ps -ef` - List all running process in full format*

    *`|` - Pipe passes the output of `ps -ef` to the next command*

    *`grep jenkins` - Search/filter the output to only show lines containing the word "jenkins"*


2. Open Jenkins Web Interface
    
    In your VM, open a browser and navigate to `http://localhost:8080`

    You'll see a message showing that the Jenkins password has been written to the log `/var/lib/jenkins/secrets/initialAdminPassword`

    Retrieve the Jenkins password in your terminal
    ```bash
    sudo cat /var/lib/jenkins/secrets/initalAdminPassword
    ```

    Copy the password string and paste it in your Jenkins login page in the browser.


   Click to install the suggested plugins to continue.


3. Review Installed Plugins

    * From the Jenkins dashboard, go to Manage Jenkins → Manage Plugins → Installed tab.

    * Review the list of installed and enabled plugins.

    * Reflection: Which plugins seem useful or          unnecessary based on your experience?
      
      Example: Blue Ocean might be specialized; Code Pipeline could be worth exploring.

### Post-Installation Discussion


* Reflect on the following in your lab write-up:

* How does this exercise relate to DevOps concepts such as automation, integration, and collaboration?

* How does Ansible compare to using Python for automation?

* Does one approach feel more intuitive or complex based on your background?

Integrate this discussion into your abstract, introduction, and conclusion.

### Post and Submit

* Post your lab discussion in this week’s discussion area.
Clearly identify your name and subject.

* Submit your Lab #2 write-up to the Assignments Dropbox by the due date specified by your instructor.

### References

[Ansible Introduction — Latest User Guide](https://docs.ansible.com/)

[How to SSH to localhost without password?](https://www.ssh.com/academy/ssh/copy-id)

[An Ansible Tutorial](https://www.digitalocean.com/community/tutorial-series/getting-started-with-ansible)

[Ansible Quick Start](https://docs.ansible.com/ansible/latest/user_guide/quickstart.html)