## Task 1

`sudo nano ~/.aws/credentials`

<img width="618" height="118" alt="image" src="https://github.com/user-attachments/assets/7481d95e-574f-4c45-804b-3c2c2a738aef" />


## Task 2: Create the key pair and apply the Terraform configuration

```bash
cd flask-microservices/terraform
ssh-keygen -t rsa -f micro-key
terraform init
terraform apply -var="username=mapuhn1"
```

<img width="391" height="138" alt="image" src="https://github.com/user-attachments/assets/9f81602f-3ccc-4d85-a1bb-819dbbc3b25b" />

Node public IP and URL

app_url = "http://100.57.89.44:30080"
node_private_ip = "172.31.12.187"
node_public_ip = "100.57.89.44"



## Task 3: Connect to the node

<img width="206" height="85" alt="image" src="https://github.com/user-attachments/assets/222495df-98ed-4540-b09f-213f6c6ffa2c" />

## Task 4: Install Docker and MicroK8s

```bash
sudo snap install docker
sudo addgroup --system docker
sudo adduser $USER docker
newgrp docker
sudo snap install microk8s --classic
sudo usermod -a -G microk8s $USER
sudo chown -f -R $USER ~/.kube
newgrp microk8s
microk8s status --wait-ready
```

<img width="237" height="79" alt="image" src="https://github.com/user-attachments/assets/ace770d7-618e-4eb4-aa20-59743278f224" />


## Task 5: Enable DNS and the image registry

--still need to finish this off

```bash
microk8s enable dns
microk8s enable registry
microk8s status --wait-ready
```

## Task 6: Create the build context

```bash
mkdir -p ~/k8s-app/deployment ~/k8s-app/templates
cd ~/k8s-app
```




