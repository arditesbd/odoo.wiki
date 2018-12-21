[Main thread link](https://linuxize.com/post/how-to-deploy-odoo-12-on-ubuntu-18-04/)
# Before you begin
Login to you Ubuntu machine as a sudo user and update the system to the latest packages:

`sudo apt update && sudo apt upgrade`

Install Git, Pip, Node.js and the tools required to build Odoo dependencies:

`sudo apt install git python3-pip build-essential wget python3-dev python3-venv python3-wheel libxslt-dev libzip-dev libldap2-dev libsasl2-dev python3-setuptools node-less`

## Create Odoo user
Create a new system user for Odoo named odoo12 with home directory /opt/odoo12 using the following command:

`sudo useradd -m -d /opt/odoo12 -U -r -s /bin/bash odoo12`

## Install and Configure PostgreSQL
Install the PostgreSQL package from the Ubuntu’s default repositories:

`sudo apt-get install postgresql`

Once the installation is completed, create a PostgreSQL user with the same name as the previously created system user, in our case that is odoo12:

`sudo su - postgres -c "createuser -s odoo12"`

## Install Wkhtmltopdf
The wkhtmltox package provides a set of open source command line tools which can render HTML into PDF and various image formats. In order to print PDF reports, you will need the wkhtmltopdf tool. The recommended version for Odoo is 0.12.1 which is not available in the official Ubuntu 18.04 repositories.

Download the package using the following wget command:

`wget https://builds.wkhtmltopdf.org/0.12.1.3/wkhtmltox_0.12.1.3-1~bionic_amd64.deb`

Once the download is completed install the package by typing:

`sudo apt install ./wkhtmltox_0.12.1.3-1~bionic_amd64.deb`

## Install and Configure Odoo
We will install Odoo from the GitHub repository inside an isolated Python virtual environment.

Before starting with the installation process, switch to odoo12 user:

`sudo su - odoo12`

Start by cloning the Odoo 12 source code from the GitHub repository:

`git clone https://www.github.com/odoo/odoo --depth 1 --branch 12.0 /opt/odoo12/odoo`

Once the source code is downloaded, create a new Python virtual environment for the Odoo 12 installation:

`cd /opt/odoo12        
python3 -m venv odoo-venv`

Next, activate the environment with the following command:

`source odoo-venv/bin/activate`

Install all required Python modules with pip3:

`pip3 install wheel    \n
pip3 install -r odoo/requirements.txt`

Deactivate the environment using the following command:

`deactivate`

Create a new directory for the custom addons:

`mkdir /opt/odoo12/odoo-custom-addons`

Switch back to your sudo user:

`exit`

Next, create a configuration file, by copying the included sample configuration file:

`sudo cp /opt/odoo12/odoo/debian/odoo.conf /etc/odoo12.conf`

Open the file and edit it as follows:

`sudo nano /etc/odoo12.conf`

Paste the code:

`[options]
; This is the password that allows database operations:
admin_passwd = my_admin_passwd
db_host = False
db_port = False
db_user = odoo12
db_password = False
addons_path = /opt/odoo12/odoo/addons,/opt/odoo12/odoo-custom-addons` 

## Create a Systemd Unit File
To run Odoo as a service we need to create a service unit file in the /etc/systemd/system/ directory.

Open your text editor and paste the following configuration:

`sudo nano /etc/systemd/system/odoo12.service`

Paste the code:

`[Unit]

Description=Odoo12

Requires=postgresql.service

After=network.target postgresql.service

[Service]

Type=simple

SyslogIdentifier=odoo12

PermissionsStartOnly=true

User=odoo12

Group=odoo12

ExecStart=/opt/odoo12/odoo-venv/bin/python3 /opt/odoo12/odoo/odoo-bin -c /etc/odoo12.conf

StandardOutput=journal+console


[Install]

WantedBy=multi-user.target`

Notify systemd that a new unit file exist and start the Odoo service by running:

`sudo systemctl daemon-reload

sudo systemctl start odoo12`