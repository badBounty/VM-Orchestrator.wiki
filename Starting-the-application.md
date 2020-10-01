The applocation has several components with some being optional and some not.

The structure is based on a `Django` application working in conjunction with a task manager (`Celery`) and a message broker `RabbitMQ`.

Some of this start automatically when the system turns on but some need to be activated

### Elasticsearch
`sudo /etc/init.d/elasticsearch start`

### Kibaba
`cd kibana-7.8.0-linux-x86_64`  
`./bin/kibana --allow-root serve <IP>:5601`

### MongoDB
`sudo mongod`

The only component that is NEEDED for the application to work from the previous ones is our MongoDB instance.


***

***


Now, how do we actually start the Orchestrator? We need 2 screens or consoles running the following (From within VM_Orchestrator folder).  
Remember to add `pipenv run` at te beginning if using `pipenv`

### Django application
`python3 manage.py runserver <IP>:<PORT>`

### Celery
`celery -A VM_Orchestrator worker -B --loglevel=warning -f logfile -Q slow_queue,fast_queue,acunetix_queue,burp_queue`
***

***
