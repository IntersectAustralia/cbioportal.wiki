# Server Requirements

## Hardware requirements
We recommend a server with a minimum of 2 CPUs, 6 GB RAM and 30GB HDD. 
Ports 22, 80 and 443 should also be opened up within the server firewall.  

## Software requirements
It is expected that the server cBioPortal will be deployed to is running Centos 7 (64 bit) and contains a user account on it named "devel" with sudo privileges.

The following steps describe how to add a new devel user account to a Centos server. These steps have been adapted from [this tutorial about creating a sudo user on Centos](https://www.digitalocean.com/community/tutorials/how-to-create-a-sudo-user-on-centos-quickstart).

1. Log in to your server as the root user. 
```local$ ssh root@server_ip_address```
2. Add the devel user to the system, allocate a password and grant sudo access.
  1. Add the devel user to the system using the adduser command. 
  ```# adduser devel```
  2. Use the passwd command to update the new user's password. 
  ```# passwd devel```
  3. Use the usermod command to add the user to the wheel group, so that it has sudo access. 
  ```# usermod -aG wheel devel```
3. Test the new devel account.
  1. Use the su command to switch to the new user account.
  ```# su - devel```
  2. Verify that you can use sudo by prepending "sudo" to a command that you want to run with superuser privileges. For example, you can list the contents of the /root directory, which is normally only accessible to the root user.
  ```devel$ sudo ls -la /root```
  3. The first time you use sudo in a session, you will be prompted for the password of the user account. Enter the password to proceed.
  ```[sudo] password for devel:```

If your user is in the proper group and you entered the password correctly, the command that you issued with sudo should run with root privileges.


# Deploying cBioPortal
Ansible scripts have been created to automatically deploy and configure cBioPortal on a Centos environment. To run these scripts you will need to download and install Ansible on a control machine, clone the cBioPortal repo within the control machine and run the deployment script against the target machine.

## Control Machine Requirements
The control machine is the machine from which the deployment script is run, such as a desktop computer or a laptop.

Ansible can be run from any machine with Python 2.6 or 2.7 installed (Windows isn’t supported for the control machine). This includes Red Hat, Debian, CentOS, OS X, any of the BSDs, and so on.

## Installing Ansible
Ansible 2.0.1.0 or greater is required in order for the deployment script to run as intended. The following environment specific instructions for installing Ansible have been adapted from the [official Ansible installation guide](http://docs.ansible.com/ansible/intro_installation.html). Follow the installation instructions that are applicable to the environment you deploying from.

### Installing on CentOS/Redhat
RPMs are available from yum for [EPEL](http://fedoraproject.org/wiki/EPEL) 6, 7, and currently supported Fedora distributions. 
Fedora users can install Ansible directly.
```
$ sudo yum install ansible
```
However if you are using RHEL or CentOS and have not already done so, you will also need to configure EPEL.
```
$ sudo yum -y install epel-release
$ sudo yum install ansible
```

### Installing on Ubuntu
Ubuntu builds are available [in a PPA here](https://launchpad.net/~ansible/+archive/ansible). 
To configure the PPA on your machine and install ansible run these commands:
```
$ sudo apt-get install software-properties-common
$ sudo apt-add-repository ppa:ansible/ansible
$ sudo apt-get update
$ sudo apt-get install ansible
```

### Installing on Mac OSX
The preferred way to install ansible on a Mac is via pip, the Python package manager. If ‘pip’ isn’t already available in your version of Python, you can get pip by:
```
$ sudo easy_install pip
```
Then install Ansible with 
```
$ sudo pip install ansible
```
**Note:** When attempting to install Ansible on Mac OSX via pip you may receive a prompt to install some additional dependencies, such as command line developer tools or cctools. If this occurs, follow the prompts to install the required dependencies and then re-run the command to install Ansible via pip.

## Target Machine Requirements
The target machine is the machine that the deployment script is targeting, for this project the target machine would be the cBioPortal server. 

The target machine requires a way to communicate, normally ssh. By default this uses sftp, if not available you can switch to scp in ansible.cfg. Python 2.7.5 or greater will also need to be installed on the target machine.

## Deploying with Ansible
The Ansible deployment scripts are located within this repository. To run them you will need to clone [the repository](https://github.com/IntersectAustralia/cbioportal) on the control machine.

### Installing Git
The following steps to install git have been adapted from the [Git installation instructions](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git).

#### Installing on Linux
If you want to install the basic Git tools on Linux via a binary installer, you can generally do so through the basic package-management tool that comes with your distribution. If you’re on Fedora for example, you can use yum:
```
$ sudo yum install git-all
```
If you’re on a Debian-based distribution like Ubuntu, try apt-get:
```
$ sudo apt-get install git-all
```
For more options, there are instructions for installing on several different Unix flavors on the Git website, at http://git-scm.com/download/linux.

#### Installing on Mac
There are several ways to install Git on a Mac. The easiest is probably to install the Xcode Command Line Tools. On Mavericks (10.9) or above you can do this simply by trying to run git from the Terminal the very first time. If you don’t have it installed already, it will prompt you to install it.

If you want a more up to date version, you can also install it via a binary installer. An OSX Git installer is maintained and available for download at the Git website, at http://git-scm.com/download/mac.

### Cloning cBioPortal
To clone cBioPortal you can run the following command, which will copy the repository contents into a new folder named cbioportal within your current working directory.
```
$ git clone https://github.com/IntersectAustralia/cbioportal
```

### Modify the target server
Once the repository has been cloned you will need to change the address of the target deployment server. To do this modify the file cbioportal/scripts/ansible/hosts-cbioportal-production so that it contains the location of the target server for deployment. For example,
```
[cbioportal]
cbioportal.westmeadinstitute.org.au
```

### Running the deployment script
To run the deployment script using Ansible, first navigate to the ansible scripts directory within the cloned repo
```
$ cd cbioportal/scripts/ansible/
```

**Note:** The following commands assume that password authentication is required to access the server. If you are using SSH keys to access the server, replace the argument `--ask-pass` with `--private-key /path/to/key/file` instead.

To perform an initial deployment run the command
```
$ ansible-playbook site-cbioportal.yml -i hosts-cbioportal-production --ask-pass --ask-sudo-pass -v
```

To perform an initial deployment and load the sample study run the command
```
$ ansible-playbook site-cbioportal.yml -i hosts-cbioportal-production --ask-pass --ask-sudo-pass -v --extra-vars "load_sample_study=true"
```

To perform an update or redeploy run the command
```
$ ansible-playbook site-cbioportal.yml -i hosts-cbioportal-production --ask-pass --ask-sudo-pass -v --skip-tags clean
```

#### Troubleshooting

When performing a deployment from Mac OSX you might receive the following error.
```
PLAY [cbioportal] **************************************************************

TASK [setup] *******************************************************************
An exception occurred during task execution. To see the full traceback, use -vvv. The error was: VersionConflict: (setuptools 1.1.6 (/System/Library/Frameworks/Python.framework/Versions/2.7/Extras/lib/python), Requirement.parse('setuptools>=11.3'))
fatal: [cbioportal-test.intersect.org.au]: FAILED! => {"failed": true, "msg": "Unexpected failure during module execution.", "stdout": ""}
```
This error can be resolved by upgrading the version of setup tools installed, using the following command.
```
$ pip install --upgrade setuptools --user python
```

You might also obtain the following error.
```
AttributeError: 'EntryPoint' object has no attribute 'resolve'

fatal: [cbioportal-test.intersect.org.au]: FAILED! => {"failed": true, "msg": "Unexpected failure during module execution.", "stdout": ""}
```
If this is the case, this error may be resolved by downgrading the installed version of the cryptography package.
```
$ pip install cryptography==1.2.1
```
