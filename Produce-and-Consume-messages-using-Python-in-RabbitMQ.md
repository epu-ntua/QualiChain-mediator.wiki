This wiki demonstrates how to send and receive messages using Python 3x and Pika Python library. Also you must have installed Rabbit MQ, to **install RabbitMQ** visit this [link](https://github.com/epu-ntua/QualiChain-mediator/wiki/Install-RabbitMQ-using-docker-&-docker-compose).

The rabbitmq credentials are `user: rabbitmq`,`password: rabbitmq`

1. Install Pika Library: `pip install pika`

2. Create consumer.py

```python
import pika

credentials = pika.PlainCredentials('rabbitmq', 'rabbitmq')

connection = pika.BlockingConnection(
    pika.ConnectionParameters(host='localhost', port=5672, virtual_host='/', credentials=credentials))
channel = connection.channel()

channel.queue_declare(queue='hello')


def callback(ch, method, properties, body):
    print(" [x] Received %r" % body)


channel.basic_consume(
    queue='hello', on_message_callback=callback, auto_ack=True)

print(' [*] Waiting for messages. To exit press CTRL+C')
channel.start_consuming()
```

3. Create producer script

```python
import pika

credentials = pika.PlainCredentials('rabbitmq', 'rabbitmq')

connection = pika.BlockingConnection(
    pika.ConnectionParameters(host='localhost', port=5672, virtual_host='/', credentials=credentials))
    
channel = connection.channel()

channel.queue_declare(queue='hello')

channel.basic_publish(exchange='', routing_key='hello', body='Hello World!')
print(" [x] Sent 'Hello World!'")
connection.close()
```

4. Run consumer script

```bash
python consumer.py
```

5. Run producer script

```python
python producer.py
```
