There are two components for running Krypted Authentication.
* Web `python3 manage.py runserver 0.0.0.0:8999`
* Celery `celery -A app worker --loglevel=info`

RabbitMQ must be installed. `brew install rabbitmq` or `apt-get install rabbitmq-server`

