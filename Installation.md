# Installation

VM-Orchestrator works with several components, here we will explain how to install each one of them (Not all of them are needed)
We will have a docker for installation in the future :)

Create a copy of `settings_example.json` and name it `settings.json`, this will be used for starting the application. `secret_key` value can be anything you want.

***

## VM-Orchestrator

We will use httprobe  
`wget https://dl.google.com/go/go1.13.4.linux-amd64.tar.gz`  
`sudo tar -C /usr/local -xzf go1.13.4.linux-amd64.tar.gz`  
`echo "PATH=\$PATH:/usr/local/go/bin" >> ~/.bashrc`  
`go get -u github.com/tomnomnom/httprobe`  

`mkdir VM-Orchestrator-project`  
`cd /VM-Orchestrator-project`  

`sudo apt-get install screen`  
`sudo apt-get install dnsutils`  
`sudo apt-get install nmap`  
`sudo apt-get install git`  
`sudo apt-get install python3-pip`  
`sudo apt-get install rabbitmq-server`  
`Sudo apt-get install chromium`  

`sudo pip3 install pipenv`  

`git clone https://github.com/badBounty/VM-Orchestrator.git --recurse-submodules`  
`cd VM-Orchestrator/`  
`pipenv install -r requirements.txt`  
`pipenv install -r VM_Orchestrator/VM_OrchestratorApp/src/scanning/tools/CORScanner/requirements.txt`  
`cd ..`  

`sudo rabbitmqctl add_user <USER> <PASSWORD>`  
`sudo rabbitmqctl set_user_tags <USER> administrator`  
`sudo rabbitmqctl add_vhost <VHOST>`  
`sudo rabbitmqctl set_permissions -p <VHOST> <USER> ".*" ".*" ".*"`  

Add to settings.json in 'BROKER_URL'  amqp://<USERNAME>:<PASSWORD>@localhost:5672/<VHOST>  


***


## MongoDB
`wget -qO - https://www.mongodb.org/static/pgp/server-4.2.asc | sudo apt-key add -`  
`touch /etc/apt/sources.list.d/mongodb-org-4.2.list`  
`echo "deb http://repo.mongodb.org/apt/debian buster/mongodb-org/4.2 main" | sudo tee /etc/apt/sources.list.d/mongodb-org-4.2.list`  
`apt-get update`  
`apt-get install mongodb-org`  
`mkdir -p /data/db`  
`systemctl start mongod`  

Now we import our needed information into the recently installed mongodb database. For using this command as it is, we need to run the command within the `Resources` folder.  
`mongoimport --db <PROJECT_NAME> --collection observations --file observations.json --jsonArray`  
`mongoimport --db <PROJECT_NAME> --collection libraries_versions --file libraries_versions.json --jsonArray`  

Mongo settings within `settings.json` can be kept as they are, we just need to change the project name

***

## Elasticsearch
`curl -L -O https://artifacts.elastic.co/downloads/elasticsearch/elasticsearch-7.8.0-amd64.deb`  
`sudo dpkg -i elasticsearch-7.8.0-amd64.deb`  
`rm elasticsearch-7.8.0-amd64.deb`  
IF we need to serve it to an IP, enter `etc/elasticsearch/elasticsearch.yml` and modify host

***

## Kibana
We need jdk 11 for it to run  
`curl -L -O https://artifacts.elastic.co/downloads/kibana/kibana-7.8.0-linux-x86_64.tar.gz`  
`tar xzvf kibana-7.8.0-linux-x86_64.tar.gz`  
`rm kibana-7.8.0-linux-x86_64.tar.gz`  

***

## Burp API
`sudo apt-get install default-jre`  
`sudo apt-get install default-jdk`  
`git clone https://github.com/vmware/burp-rest-api`  
Get burp-rest-api.jar latest version from repository (wget)
Put a burp pro inside and activate it with online node
Add add `burp-rest-api.sh` path to `settings.json`


***

## Redmine
In case we want to use redmine as a ticketing app, we can install it with the following commands for maintaining compatibility with our Orchestrator.

### Install postgres
`docker run -d --name postgres-vm -e POSTGRES_PASSWORD=secret -e POSTGRES_USER=redmine -p 5432:5432 postgres`  
 
### Install redmine
`docker run -d --name redmine-vm -e REDMINE_DB_POSTGRES=postgres-vm -e REDMINE_DB_USERNAME=redmine -e REDMINE_DB_PASSWORD=secret -p 3000:3000 --link`   `postgres-vm:postgres redmine`  

Copy sql to redmine, this SQL file is inside a `.zip` file inside `/Resources`  
`docker cp redmine_inserts.sql postgres-vm:/redmine_inserts.sql`  
 
Config redmine  
`docker exec -it postgres-vm psql -U redmine -d redmine -a -f /redmine_inserts.sql`  