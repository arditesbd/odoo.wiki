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