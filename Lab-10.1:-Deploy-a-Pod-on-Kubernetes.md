## Task 2: Write a Terraform configuration for one instance

<img width="467" height="224" alt="image" src="https://github.com/user-attachments/assets/c16e6023-bd6d-44c9-9a9f-aaed5d797e06" />

## Task 3: Apply and connect

<img width="446" height="120" alt="image" src="https://github.com/user-attachments/assets/f5d10cb9-5f5f-4adc-8ad2-732e5d3e18a0" />

## Task 4: Install Docker

```bash
sudo snap install docker
sudo addgroup --system docker
sudo adduser $USER docker
newgrp docker
```

<img width="287" height="120" alt="image" src="https://github.com/user-attachments/assets/f2b2fd36-aaf3-445a-aa87-b56946e7ac0a" />

## Task 5: Install MicroK8s

```bash
sudo snap install microk8s --classic
microk8s status --wait-ready
```

Adding myself to the microK8s

```bash
sudo usermod -a -G microk8s $USER
sudo chown -f -R $USER ~/.kube
newgrp microk8s
```

Added an alias for  microk8s as kubectl

<img width="368" height="50" alt="image" src="https://github.com/user-attachments/assets/29de201c-a6cc-4d13-a6a1-3ad4ff2f7991" />

## Task 6: Write a pod manifest

```bash
apiVersion: v1
kind: Pod
metadata:
  name: hello-pod
spec:
  containers:
    - image: docker.io/library/hello-world:latest
      name: hello-container
```

## Task 7: Deploy it

```bash
microk8s kubectl apply -f hello-pod.yml
microk8s kubectl get pods
```
<img width="373" height="107" alt="image" src="https://github.com/user-attachments/assets/4a5ddcf2-e28e-4031-8dba-f0b581075ac6" />

## Task 8: Inspect and log it

`microk8s kubectl describe pods hello-pod``

<img width="481" height="279" alt="image" src="https://github.com/user-attachments/assets/929802d5-c9fe-4dba-b07b-b4edb7a75a11" />

## Task 9: Remove the pod

<img width="332" height="44" alt="image" src="https://github.com/user-attachments/assets/eacfc76b-f4dd-494f-90a5-e151eeeecc99" />

## Task 10: Write the Flask application

```bash
from flask import Flask
app = Flask(__name__)
@app.route('/')
def hello():
    return "Hello from Flask in Kubernetes!"
if __name__ == "__main__":
    app.run(host="0.0.0.0", port=5000)
```

Requirements.txt

<img width="328" height="48" alt="image" src="https://github.com/user-attachments/assets/6e076fcc-4855-41bf-9a34-fb5cb83a04a0" />

## Task 11: Write the Dockerfile and build the image

```bash
FROM python:3.9-slim
WORKDIR /app
COPY . /app
RUN pip install --no-cache-dir -r requirements.txt
EXPOSE 5000
ENV FLASK_APP=app.py
CMD ["flask", "run", "--host=0.0.0.0"]
```
Then ran this `sudo docker build -t my-python-app:latest .`

<img width="467" height="132" alt="image" src="https://github.com/user-attachments/assets/c625a0be-6976-48f3-8deb-f9587ac3c482" />

## Task 12: Give MicroK8s access to your image, via its built-in registry

```bash
microk8s enable registry
sudo docker tag my-python-app:latest localhost:32000/my-python-app:latest
sudo docker push localhost:32000/my-python-app:latest
```
<img width="470" height="175" alt="image" src="https://github.com/user-attachments/assets/4544010d-8d85-422e-9465-136ac495a4f7" />

Ran this command to skip the registry

`sudo docker save my-python-app:latest | microk8s ctr image import -`

## Task 13: Write the Deployment manifest

```bash
apiVersion: apps/v1
kind: Deployment
metadata:
  name: python-app
spec:
  replicas: 1
  selector:
    matchLabels:
      app: python-app
  template:
    metadata:
      labels:
        app: python-app
    spec:
      containers:
        - name: python-app
          image: localhost:32000/my-python-app:latest
          ports:
            - containerPort: 5000
```

## Task 14: Write the Service manifest

```bash
apiVersion: v1
kind: Service

metadata:
  name: python-app-service

spec:
  type: NodePort

  selector:
    app: python-app

  ports:
    - protocol: TCP
      port: 5000
      targetPort: 5000
      nodePort: 30000
```

## Task 15: Apply both manifests and verify

```bash
microk8s kubectl apply -f deployment.yml
microk8s kubectl apply -f service.yml
microk8s kubectl get pods
microk8s kubectl get svc python-app-service
```

<img width="458" height="85" alt="image" src="https://github.com/user-attachments/assets/ad0cca33-ef5e-472d-9c9e-0ed7891d7349" />

## Task 16: Access the app from outside

<img width="245" height="59" alt="image" src="https://github.com/user-attachments/assets/e28c2671-17dd-4c49-b38e-04241c0bd236" />

## Task 17: Scale the deployment

```bash
microk8s kubectl scale deployment python-app --replicas=3
microk8s kubectl get pods
```

<img width="464" height="83" alt="image" src="https://github.com/user-attachments/assets/fddbe65e-dc17-435a-b679-d07d434bf77e" />

## Task 18: Remove the Kubernetes resources

```bash
microk8s kubectl delete -f service.yml
microk8s kubectl delete -f deployment.yml
microk8s disable registry
```

## Task 19: Destroy the AWS node

```bash
cd ~/terraform-k8s
terraform destroy
```

<img width="470" height="140" alt="image" src="https://github.com/user-attachments/assets/c1272906-9d6c-4c4b-ae52-6f7780dc3452" />














