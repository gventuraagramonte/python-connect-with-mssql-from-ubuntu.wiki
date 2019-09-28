Welcome to the python-connect-with-mssql-from-ubuntu wiki!

This repository help to connect python to mssql server 2017 from ubuntu 18.04

## Install mssql in ubuntu 18.04
$ sudo su

$ sudo apt-get update

$ sudo apt-get upgrade

$ sudo reboot

--> You need restart your pc. ...
$ sudo su

$ curl https://packages.microsoft.com/keys/microsoft.asc | sudo apt-key add -

$ curl curl https://packages.microsoft.com/config/ubuntu/16.04/mssql-server-2017.list | sudo tee /etc/apt/sources.list.d/mssql-server.list

$ sudo apt-get update

$ sudo apt-get install -y mssql-server

$ sudo /opt/mssql/bin/sqlservr-setup

## 2. If you want verified the installation, you can use the next command:

$ systemctl status mssql-server.service

### This image is reference!

![](https://raw.githubusercontent.com/gventuraagramonte/python-connect-with-mssql-from-ubuntu/master/1.PNG)

##3. Install MS SQL tools and unixODBC plugin

$ curl https://packages.microsoft.com/config/ubuntu/16.04/prod.list | sudo tee etc/apt/sources.list.d/msprod.list

$ sudo apt-get update

$ sudo ACCEPT_EULA=Y apt-get -y install mssql-tools

$ sudo apt-get install unixodbc-dev

$ echo 'export PATH="$PATH:/opt/mssql-tools/bin"' >> ~/.bash_profile

$ echo 'export PATH="$PATH:/opt/mssql-tools/bin"' >> ~/.bashrc

$ source ~/.bashrc

$ sqlcmd -S 127.0.0.1 -U SA 

If you present the next error:

![error](https://github.com/gventuraagramonte/python-connect-with-mssql-from-ubuntu/blob/master/2.PNG?raw=true)