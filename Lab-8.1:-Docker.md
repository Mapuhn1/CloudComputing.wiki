## Task 1: Confirm Docker is installed, and stop needing sudo for it

```bash
sudo usermod -aG docker $USER
newgrp docker # or log out and back in
docker info # should now succeed without sudo
```

<img width="366" height="365" alt="image" src="https://github.com/user-attachments/assets/4883c90e-9bbc-40be-82ff-f3d54c97949d" />

## Task 2: Run your first container

```bash
docker run -i -t --name mapuhn1 ubuntu /bin/bash
```
<img width="569" height="123" alt="image" src="https://github.com/user-attachments/assets/ac323d35-4066-4288-aee5-1abfcd6baced" />

Installed iproute2

<img width="849" height="218" alt="image" src="https://github.com/user-attachments/assets/c4684cf7-c69f-4ae7-98c9-088602cf259d" />

## Task 3: Compare the container’s view of the system with the host’s
```bash
top
ip a
```

<img width="568" height="168" alt="image" src="https://github.com/user-attachments/assets/e8ba7984-941c-4d81-9c63-aaf3e248a65f" />

## Task 4: Exit, then inspect the stopped container

```bash
exit
docker ps -a
```

<img width="717" height="103" alt="image" src="https://github.com/user-attachments/assets/24c29c50-dcff-4261-8a8d-64b698e2d84a" />

## Task 5: Look inside the container’s metadata

`docker inspect mapuhn1`

<img width="855" height="435" alt="image" src="https://github.com/user-attachments/assets/d59e6787-3640-4be1-84ac-69ddd677b9a9" />

## Task 6: Restart and reattach

<img width="613" height="102" alt="image" src="https://github.com/user-attachments/assets/a0c64968-8aca-4b98-90aa-95691320ba06" />

## Task 7: Create a build context

<img width="236" height="49" alt="image" src="https://github.com/user-attachments/assets/344b576a-6f5b-4117-8513-8a17d5849302" />

## Task 8: Start a Dockerfile

```bash
FROM ubuntu:20.04
LABEL
org.opencontainers.image.authors="mapuhn1@student.op.ac.nz"
```

<img width="536" height="100" alt="image" src="https://github.com/user-attachments/assets/ab3f1573-0e70-4322-8e72-c4f8f6777951" />

## Task 9: Install and configure Apache

```bash
FROM ubuntu:20.04
LABEL
org.opencontainers.image.authors="mapuhn1@student.op.ac.nz"
ENV DEBIAN_FRONTEND=noninteractive
RUN apt-get update && apt-get -y install apache2
ENV APACHE_RUN_USER=www-data
ENV APACHE_RUN_GROUP=www-data
ENV APACHE_LOG_DIR=/var/log/apache2
ENV APACHE_LOCK_DIR=/var/lock/apache2
ENV APACHE_PID_FILE=/var/run/apache2/apache2.pid
ENV APACHE_RUN_DIR=/var/run/apache2
RUN mkdir -p /var/run/apache2 && chown -R www-data:www-data /var/run/apache2
RUN mkdir -p /var/lock/apache2 && chown -R www-data:www-data /var/lock/apache2
```

## Task 10: Copy in your web page

Appended the `COPY`

<img width="569" height="246" alt="image" src="https://github.com/user-attachments/assets/e79afd2c-870b-48e2-ac94-1b239a029411" />

Added a simple index.html file

```bash
<html>
<head>
    <title>My Apache Container</title>
</head>
<body>
    <h1>Hello World!</h1>
</body>
</html>
```

<img width="300" height="154" alt="image" src="https://github.com/user-attachments/assets/5a9b840c-26ae-4171-90f5-90a14dca5ec7" />

## Task 11: Expose the port and set the startup command

```bash
FROM ubuntu:20.04

LABEL org.opencontainers.image.authors="mapuhn1@student.op.ac.nz"

ENV DEBIAN_FRONTEND=noninteractive

RUN apt-get update && apt-get -y install apache2

ENV APACHE_RUN_USER=www-data
ENV APACHE_RUN_GROUP=www-data
ENV APACHE_LOG_DIR=/var/log/apache2
ENV APACHE_LOCK_DIR=/var/lock/apache2
ENV APACHE_PID_FILE=/var/run/apache2/apache2.pid
ENV APACHE_RUN_DIR=/var/run/apache2

RUN mkdir -p /var/run/apache2 && chown -R www-data:www-data /var/run/apache2

RUN mkdir -p /var/lock/apache2 && chown -R www-data:www-data /var/lock/apache2

COPY index.html /var/www/html/index.html

EXPOSE 80

ENTRYPOINT ["/usr/sbin/apache2ctl"]
CMD ["-D", "FOREGROUND"]
```
<img width="564" height="293" alt="image" src="https://github.com/user-attachments/assets/66c59f1a-1088-4c13-8d82-64eefa79c6c0" />

## Task 12: Build the image

`docker build -t mapuhn1/lab8`

<img width="684" height="293" alt="image" src="https://github.com/user-attachments/assets/fc0ebae4-1314-42ff-8f68-694dfbb9f6bf" />

## Task 13: Run it, detached, with a published port

`docker run --name mapuhn1-lab8 -d -p 8001:80 mapuhn1/lab8`

<img width="585" height="47" alt="image" src="https://github.com/user-attachments/assets/65d8280b-cc4a-4777-8249-885ae8b22b54" />


```bash
openstack security group rule create --protocol tcp --dst-port 8001 lab5-secgrp
```