# RabbitMQ Setup and Verification

I configured RabbitMQ on `rmq01` (`192.168.56.13`) and verified that the application VM, `app01` (`192.168.56.12`), could reach the broker on TCP port `5672`.

## Service startup and recovery

RabbitMQ initially failed to start. The system journal showed a syntax error in the legacy `/etc/rabbitmq/rabbitmq.config` file. I renamed it to `rabbitmq.config.bak` and restarted the service so RabbitMQ could load `rabbitmq.conf`. I then confirmed the service was `active (running)`.

![RabbitMQ service running on rmq01](../screenshots/33-rabbitmq-service-status.png)

## AMQP listener

I ran `rabbitmq-diagnostics listeners` and confirmed the AMQP listener was active on port `5672`.

![RabbitMQ AMQP listener on port 5672](../screenshots/34-rabbitmq-amqp-listener.png)

## Application user permissions

I granted the `test` user configure, write, and read permissions on the `/` virtual host and verified them with `rabbitmqctl list_permissions -p /`.

![RabbitMQ test user permissions](../screenshots/35-rabbitmq-user-permissions.png)

## Firewall and connectivity

The first connection test from `app01` returned `No route to host`. I verified hostname resolution and the private-network route, then added a firewall rule on `rmq01` allowing TCP `5672` from `192.168.56.12/32`. The second test connected successfully, and I saved the firewall rule permanently.

```bash
nc -vz rmq01 5672
```

![Successful TCP connection from app01 to RabbitMQ](../screenshots/36-rabbitmq-connectivity-from-app01.png)
