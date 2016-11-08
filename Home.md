Welcome to the MichiganHackers wiki!

# Ubuntu Linux 16.04
### Install
`git clone https://github.com/r-x-c/MichiganHackers`

`sudo apt-key adv --keyserver hkp://keyserver.ubuntu.com:80 --recv EA312927`

`echo "deb http://repo.mongodb.com/apt/ubuntu xenial/mongodb-enterprise/3.2 multiverse" | sudo tee /etc/apt/sources.list.d/mongodb-enterprise.list`

`sudo apt-get update`

`sudo apt-get install -y mongodb-enterprise`

`sudo apt-get install -y mongodb-enterprise=3.2.10 mongodb-enterprise-server=3.2.10 mongodb-enterprise-shell=3.2.10 mongodb-enterprise-mongos=3.2.10 mongodb-enterprise-tools=3.2.10`

`echo "mongodb-enterprise hold" | sudo dpkg --set-selections
echo "mongodb-enterprise-server hold" | sudo dpkg --set-selections
echo "mongodb-enterprise-shell hold" | sudo dpkg --set-selections
echo "mongodb-enterprise-mongos hold" | sudo dpkg --set-selections
echo "mongodb-enterprise-tools hold" | sudo dpkg --set-selections`

`sudo apt-get install libgssapi-krb5-2 libsasl2-2 libssl1.0.0 libstdc++6 snmp`

`sudo service mongod start`

`sudo nano /etc/systemd/system/mongodb.service`

--Save File

`sudo systemctl start mongodb
sudo systemctl status mongodb`

`systemctl daemon-reload`


### Run Shell
`sudo mongo`

