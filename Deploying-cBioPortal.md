# Server Requirements

## Hardware requirements
For hardware requirements see the following specification from the cBioPortal requirements documentation.
> Hardware requirements will vary depending on the volume of users you anticipate will access your cBioPortal instance. As a guideline, we run cbioportal.org on an Intel Xeon 2.60GHz/8-core processor with 64GB of RAM. The public database consumes ~11 GB of disk space.

As a reference, during testing and staging we have used a server with a minimum of 2 CPUs, 6 GB RAM and 30GB HDD. Ports 22, 80 and 443 were also be opened up within the server firewall.  

## Software requirements
It is expected that the server cBioPortal will be deployed to is running Centos 7 (64 bit Minimal version) and contains a user account on it named "devel" with sudo privileges. The hostname of the server also needs to be configured and SSL certificates need to be added to the server. The server also needs to have a NTP client configured so that the time remains synchronised. 

### Adding a devel user
The following steps describe how to add a new devel user account to a Centos server. These steps have been adapted from [this tutorial about creating a sudo user on Centos](https://www.digitalocean.com/community/tutorials/how-to-create-a-sudo-user-on-centos-quickstart).

1. Log in to your server as the root user. 

    ```
    local$ ssh root@server_ip_address
    ```

2. Add the devel user to the system, allocate a password and grant sudo access.
  1. Add the devel user to the system using the adduser command. 
  
        ```c
        # adduser devel
        ```

  2. Use the passwd command to update the new user's password. 
  
        ```c
        # passwd devel
        ```

  3. Use the usermod command to add the user to the wheel group, so that it has sudo access. 
  
        ```c
        # usermod -aG wheel devel
        ```

3. Test the new devel account.
  1. Use the su command to switch to the new user account.
  
       ```c
       # su - devel
       ```

  2. Verify that you can use sudo by prepending "sudo" to a command that you want to run with superuser privileges. For example, you can list the contents of the /root directory, which is normally only accessible to the root user.
  
    ```
    devel$ sudo ls -la /root
    ```

  3. The first time you use sudo in a session, you will be prompted for the password of the user account. Enter the password to proceed.
  
    ```
    [sudo] password for devel:
    ```

If your user is in the proper group and you entered the password correctly, the command that you issued with sudo should run with root privileges.

### Setting the server hostname
The following steps describe how to set the hostname of the server. This is required for the deployment script to be able to properly configure the Apache config file for the application. These steps have adapted from [this tutorial on changing a Centos server hostname](http://www.cyberciti.biz/faq/rhel-redhat-centos-7-change-hostname-command/).

1. Set the hostname to your Fully Qualified Domain Name (FQDN) hostname.

   ```
   $ sudo hostnamectl set-hostname westmead-cbioportal.intersect.org.au
   ```

2. Inspect the hostname to see that it has been changed.

   ```
   $ hostnamectl status
   Static hostname: westmead-cbioportal.intersect.org.au
         Icon name: computer
           Chassis: n/a
        Machine ID: b5470b10ccfd49ed8e4a3b0e953a53c3
           Boot ID: f79de79e2dac4670bddfe528e826b61f
    Virtualization: oracle
    Operating System: CentOS Linux 7 (Core)
       CPE OS Name: cpe:/o:centos:centos:7
            Kernel: Linux 3.10.0-229.1.2.el7.x86_64
      Architecture: x86_64
   ```

### Setting up SSL certificates
This guide assumes that a set of SSL certificates have already been obtained from some certificate authority. You should have a `.crt` file (the signed certificate), a `.key` file (the private key to the certificate) and a `.ca-bundle` file (root and intermediate certificates).

These files will need to be copied to some location on the server, which can be performed with the `scp` command to copy the files from a local machine to the server.
```
$ scp ~/Desktop/star_westmead_org_au.crt devel@westmead-cbioportal.intersect.org.au:/path/to/star_westmead_org_au.crt
$ scp ~/Desktop/star_westmead_org_au.key devel@westmead-cbioportal.intersect.org.au:/path/to/star_westmead_org_au.key
$ scp ~/Desktop/star_westmead_org_au.ca-bundle devel@westmead-cbioportal.intersect.org.au:/path/to/star_westmead_org_au.ca-bundle
```
Note the location of these files as they will have to be provided as arguments when running the deployment script later on.

### Configuring NTP
The following steps describe how to set up a NTP client on CentOS 7 and have been adapted from this [online guide](http://blog.zwiegnet.com/linux-server/configure-ntp-client-on-centos-7/).

   1. Install the ntp package
      ```
      $ sudo yum -y install ntp
      ```

   2. Issue the ntpdate command to sync with an external time source
      ```
      $ sudo ntpdate pool.ntp.org
      ```

   3. Edit the ntp.conf so Linux knows what time servers to sync with on startup
      ```
      $ sudo  vi /etc/ntp.conf
      ```

      so that it contains the following line
      ```
      server pool.ntp.org iburst
      ```

   4. Set the service to run on startup
      ```
      $ sudo chkconfig ntpd on
      ```

   5. Start the service
      ```
      $ sudo service ntpd start
      ```

# Registering the application with AAF Rapid Connect
In order to enable user authentication through AAF, the application will have to be registered as a service with AAF Rapid Connect. To do this access the AAF Rapid Connect website in the [production federation](https://rapid.aaf.edu.au/) or [test federation](https://rapid.test.aaf.edu.au/) and click on the button for "Register a service" which is on the right hand side in a blue colour under the current version information. At that point you will be asked to select your Identity Provider and authenticate. Once this process is complete you will be returned to the service registration page.

To complete registration please provide:

* Organisation - The AAF subscribed organisation which is sponsoring this service.
* Name - A descriptive name for your service. For example, `Westmead cBioPortal`.
* URL - The primary URL of your application which users would enter in the browser to visit your application. For example, `https://westmead-cbioportal.intersect.org.au/cbioportal`.
* Callback URL - The secure URL within your application that AAF Rapid Connect should POST completed responses to. For cBioPortal this should be the index page of the application. For example, `https://westmead-cbioportal.intersect.org.au/cbioportal/index.do`.
* Secret - Must be random. This value should never be publicly disclosed and is used by the service to verify signed tokens from AAF Rapid Connect. **Note:** The secret key **must be 32 characters** long and should **only consist of alphanumerical characters** (as some punctuation characters such as "\" and "<" get misinterpreted as escape characters at run time).
   The recommended secret generation method on *nix hosts, 32 characters long is the following command:

    ```
    LC_CTYPE=C tr -dc '[:alnum:]' < /dev/urandom | head -c32 ;echo
    ```

Note the value of the primary URL and the shared secret as these will be required when deploying later on.

Once the registration has been completed and submitted:
* If you're registering in the production federation, once submitted the AAF will review and contact you with any questions. You should expect a response via email within 2 business days which will include a unique URL within AAF Rapid Connect for cBioPortal to initiate login authentication.
* If you're registering in the test federation the application will be automatically approved. The completion screen will show the unique URL for cBioPortal to initiate login.

Also note the value of the unique login initiation URL as it will be required later on when deploying.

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
Once the repository has been cloned you will need to change the address of the target deployment server. To do this modify the file `cbioportal/scripts/ansible/hosts-cbioportal-production` so that it contains the location of the target server for deployment. For example,
```
[cbioportal]
cbioportal.westmeadinstitute.org.au
```

### Create a YAML file with the deployment options
When the deployment script is run some extra variables will need to be provided, such as the path to the certificate files and the AAF login initiation URL. As the values for these variable may be quite long, the easiest way to specify them is within a YAML file, which can then get passed to the deployment script.

An explanation of the extra variables can be found within the [Ansible playbook readme](https://github.com/IntersectAustralia/cbioportal/tree/master/scripts/ansible/roles/cbioportal).

For example, a YAML file `extra_variables.yml` could be created with the following contents:
```
--- 
SSLCACertificateFile: /path/to/star_westmead_org_au.ca-bundle
SSLCertificateFile: /path/to/star_westmead_org_au.crt
SSLCertificateKeyFile: /path/to/star_westmead_org_au.key
service_login_initiation_url: "https://rapid.test.aaf.edu.au/jwt/authnrequest/research/wPNguTMx4NZ8UykLa5EVsd"
service_primary_url: "https://westmead-cbioportal.intersect.org.au/cbioportal"
service_issuer: "https://rapid.test.aaf.edu.au"
service_shared_secret: "BqXOXZ3v8hqJrwC3i1jadl6zvgDnh75O"
```
**Note:** 
* The provided path to the SSL certificate files needs to correspond to the location of the SSL certificates on the server. Unless the files have been explicitly moved, this path should be the same as specified earlier when copying the files to the server using the scp command.

* The `service_login_initiation_url` needs to be set to the unique login URL provided by AAF Rapid Connect after service registration was approved.

* The `service_primary_url` should match the primary URL specified when registering the service with AAF Rapid Connect.

* The `service_issuer` should be `https://rapid.aaf.edu.au` if the service was registered with the AAF Rapid Connect production environment, or `https://rapid.test.aaf.edu.au` if the service was registered with the AAF Rapid Connect test environment.

* Any backslashes `\` within the shared secret **must** be escaped with another backslash `\\` otherwise they will be silently dropped when loaded within cBioPortal and AAF authentication will fail.

* In order for cBioPortal to be able to serve internal pathology reports it needs to know what the pathology report root directory is, in which all pathology reports are stored. This is done by adding the following line to the extra variables YAML file, with the appropriate path substituted in. If the specified directory doesn't exist on the server prior to running the deployment script then it will be automatically created as part of the deployment process. Ensure that you remember this path as it will required to be able to remotely copy pathology report files to the server.
   ```
   internal_path_report_root: "/data/pathology_reports"
   ```

* Similar to the internal pathology reports, in order for cBioPortal to be able to service internal CA125 plots it needs to know where the CA125 plot root directory is. This is done by adding the following line to the extra variables YAML file, with the appropriate path substituted in. If the specified directory doesn't exist on the server prior to running the deployment script then it will be automatically created as part of the deployment process. Ensure that you remember this path as it will required to be able to remotely copy ca125 plot files to the server.
   ```
   internal_ca125_plot_root: "/data/ca125_plots"
   ```

* As cBioPortal must contain some data study in order to be usable, the sample study included with cBioPortal can be loaded when deploying by adding the following line to the extra variables YAML file before running the deployment script.
   ```
   load_sample_study: true
   ```

### Running the deployment script
To run the deployment script using Ansible, first navigate to the ansible scripts directory within the cloned repo
```
$ cd cbioportal/scripts/ansible/
```

**Note:** The following commands assume that password authentication is required to access the server. If you are using SSH keys to access the server, replace the argument `--ask-pass` with `--private-key /path/to/key/file` instead.

To perform an initial deployment run the following command, substituting the appropriate path to the extra variables YAML file created earlier.
```
$ ansible-playbook site-cbioportal.yml -i hosts-cbioportal-production --ask-pass --ask-sudo-pass -v --extra-vars "@/path/to/extra_variables.yml"
```

To perform an update or redeploy run the command. Please **DO NOT** forget the "skip-tags clean" otherwise you will lose all your data.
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
$ sudo pip install cryptography==1.2.1
```

Another error 
```
Requirement.parse('pyasn1>=0.1.7'), set(['paramiko']))
In this case you need to upgrade the package
$sudo pip install pyasn1 --upgrade

```