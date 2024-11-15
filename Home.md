# Assignment 3 Documentation

## Creating Docker Images

1. **Nginx Docker Image**: 
    - the following Dockerfile ```Dockerfile.nginx``` was created to configure Nginx as a reverse proxy for routing incoming traffic to the Flask application.
  
```
FROM nginx:alpine
RUN rm /etc/nginx/conf.d/default.conf
COPY deployment/nginx.conf /etc/nginx/conf.d/default.conf
```
  
The configuration for this ```nginx.conf``` is:
  
```
server {
  listen 80 default_server;

  location / {
    # Forwarding requests to the Kubernetes service ’web’ on port 5000
    proxy_pass http://web:5000;
    # Ensure the original headers are passed proxy_set_header Host $host; proxy_set_header X-Real-IP $remote_addr;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header X-Forwarded-Proto $scheme;
  }
}
```
  
2. **Web Docker Image**:
    - The following Dockerfile ```Dockerfile.web``` was created to package the flask web application:
  
```
# Use Python 3.6 alpine as the base image
FROM python:3.6-alpine
# Set environment variables to avoid buffering
ENV PYTHONUNBUFFERED=1
# Set the working directory
WORKDIR /app
# Install system dependencies required for Python packages
RUN apk add --no-cache --virtual .build-deps gcc musl-dev libffi-dev
# Copy Python dependencies first to leverage Docker cache
COPY requirements.txt /app
# Install Python dependencies
RUN pip install --no-cache-dir -r requirements.txt
# Copy the rest of the application code
COPY . /app
# Expose the application port (if applicable)
EXPOSE 5000
# Command to run the application
CMD ["gunicorn", "--bind", "0.0.0.0:5000", "wsgi:app"]
```
  
Both of these docker images were then tagged and then uploaded to docker hub to be pulled down and used by our kubernetes resources.
  
## Setting Up Flask Web Application
  
The Flask application below was designed to track the number of requests using Redis and display the container_id using socket as well as retrieve configuration values (such as version and environment) using the OS package. 

```
import socket
import os
from flask import Flask, render_template
from redis import Redis, ConnectionError

# Create the Flask application
app = Flask(__name__)

# Initialize Redis connection
try:
    redis = Redis(host='redis')
    # Set 'num_requests' to 0 if it doesn’t exist
    redis.setnx('num_requests', 0)
except ConnectionError:
    redis = None

# Get the container’s hostname (Docker container ID)
container_id = socket.gethostname()

@app.route('/')
def home():
    # Handle Redis increment if the connection is successful
    num_requests = 0
    if redis:
        redis.incr('num_requests')
    num_requests = int(redis.get('num_requests'))

    # Get environment variables to display
    app_version = os.getenv('APP_VERSION', 'unknown')
    environment = os.getenv('ENVIRONMENT', 'unknown')
    feature_toggle = os.getenv('FEATURE_TOGGLE', 'disabled')

    # Render the home page with container info and request count
    return render_template(
        'home.html',
        container_id=container_id,
        num_requests=num_requests,
        app_version=app_version,
        environment=environment,
        feature_toggle=feature_toggle
    )

if __name__ == '__main__':
    # Run the application in debug mode on all available interfaces
    app.run(debug=True, host='0.0.0.0')
```

After the flask application was created, in order to display the data on a front end html page I utilized chatgpt to handle some css and basic html layout which I then went over and filled in with the 5 different datapoints that I needed to display from the flask app.

## Creating Kubernetes Resources
  
The Kubernetes deployment yaml below is for the flask web app and defines a deployment that carries all the environment variables from the configMap and secret that are also created.
  
```web-deployment.yaml```
```
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web
spec:
  replicas: 2
  selector:
    matchLabels:
      app: web
  template:
    metadata:
      labels:
        app: web
    spec:
      containers:
        - name: web
          image: smitht7/flask-demo-web:latest
          command: ["gunicorn", "--bind", "0.0.0.0:5000", "wsgi:app"]
          env:
            - name: DB_PASSWORD
              valueFrom:
                secretKeyRef:
                  name: db-password
                  key: db_password
            - name: APP_VERSION
              valueFrom:
                configMapKeyRef:
                  name: web-config
                  key: APP_VERSION
            - name: ENVIRONMENT
              valueFrom:
                configMapKeyRef:
                  name: web-config
                  key: ENVIRONMENT
            - name: FEATURE_TOGGLE
              valueFrom:
                configMapKeyRef:
                  name: web-config
                  key: FEATURE_TOGGLE
          volumeMounts:
            - name: db-password
              mountPath: /run/secrets/db_password
              subPath: db_password  # Mount only the specific key
              readOnly: true
      volumes:
        - name: db-password
          secret:
            secretName: db-password

---
apiVersion: v1
kind: Service
metadata:
  name: web
spec:
  selector:
    app: web
  ports:
    - protocol: TCP
      port: 5000
      targetPort: 5000
  type: ClusterIP
```
  
The Kubernetes deployment yaml file below defines a nginx DaemonSet so that It can run an Ingress controller node on every pod for future scaling.
  
```nginx-deployment.yaml```
```
apiVersion: apps/v1
kind: DaemonSet
metadata:
  name: nginx
spec:
  selector:
    matchLabels:
      app: nginx
  template:
    metadata:
      labels:
        app: nginx
    spec:
      containers:
        - name: nginx
          image: smitht7/flask-demo-nginx:latest
          ports:
            - containerPort: 80

---
apiVersion: v1
kind: Service
metadata:
  name: nginx
spec:
  selector:
    app: nginx
  ports:
    - protocol: TCP
      port: 8000
      targetPort: 80
  type: NodePort
```
  
The Kubernetes deployment yaml file below defines a simple redis deployment from the redis docker image

```redis-deployment.yaml```
```
apiVersion: apps/v1
kind: Deployment
metadata:
  name: redis
spec:
  replicas: 1
  selector:
    matchLabels:
      app: redis
  template:
    metadata:
      labels:
        app: redis
    spec:
      containers:
        - name: redis
          image: redis
      nodeSelector:
        kubernetes.io/role: "master"

---
apiVersion: v1
kind: Service
metadata:
  name: redis
spec:
  selector:
    app: redis
  ports:
    - protocol: TCP
      port: 6379
      targetPort: 6379
  type: ClusterIP
```
  
The Kubernetes secret yaml file below defines a secret with the name db-password that stores the redis database password
  
```secrets.yaml```
```
apiVersion: v1
kind: Secret
metadata:
  name: db-password
type: Opaque
data:
  db_password: bXlzZWNyZXRwYXNzd29yZA==
```
  
The Kubernetes configMap yaml file below defines the APP_VERSION, ENVIRONMENT and FEATURE_TOGGLE data.
  
```web-config.yaml```
```
apiVersion: v1
kind: ConfigMap
metadata:
  name: web-config
data:
  APP_VERSION: "1.0.0"
  ENVIRONMENT: "production"
  FEATURE_TOGGLE: "enabled"
```

## Executing the deployment
  
In order to deploy these created configurations into actual resources the following commands were used:
  
### Applying the Secret 
  
```
microk8s.kubectl apply -f secret.yaml
```
  
### Applying the Redis deployment and service 
  
```
microk8s.kubectl apply -f redis-deployment.yaml
```
  
### Applying the Nginx deployment and service 
  
```
microk8s.kubectl apply -f nginx-deployment.yaml
```
  
### Applying the Web application deployment and service 
  
```
microk8s.kubectl apply -f web-deployment.yaml
```
  
before connecting to the web application I had to expose the port 31785 on the azure nsg
  
This is the flask app in operation:
  
![](https://github.com/user-attachments/assets/4b77f6ad-8099-4f0e-a7d8-e33918894351)
  
## installing helm, prometheus and graphana
  
in order to deploy prometheus and graphana to kubernetes I used helm as described in lab 12.
  
I used the following commands to get the helm installer and execute it
  
```
curl -fsSL -o get_helm.sh https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3 
chmod 700 get_helm.sh
./get_helm.sh
```
  
I then added the prometheus and graphana helm repositories.
  
```
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo add grafana https://grafana.github.io/helm-charts
helm repo update
```
  
Before creating a prometheus and grafana pod I made the namespace monitoring to seperate out the resources
  
```microk8s kubectl create namespace monitoring```
  
Then I installed the prometheus pod and exposed the service using the following commands:
  
```
microk8s helm upgrade prometheus prometheus-community/prometheus --namespace monitoring --set server.persistentVolume.enabled=false
microk8s kubectl expose service prometheus-server --type=NodePort --target-port=9090 --name=prometheus-server-ext -n monitoring
```
  
Then I installed the graphana pod, stored aside the admin password ```OQrtltyRrE9lkodamLRcdnmSODlW18Ub6ybkLC3U``` and exposed the service using the following commands:
  
```
helm install grafana grafana/grafana --namespace monitoring
microk8s kubectl get secret --namespace monitoring grafana -o jsonpath="{.data.admin-password}" | base64 --decode ; echo
microk8s kubectl expose service grafana --type=NodePort --target-port=3000 --name=grafana-ext -n monitoring
```
  
In order to access either of these pods I had to add a firewall rule for the two exposed ports ```31765``` and ```31222```
  
The two pods were now accessible externally as shown below:
  
![](https://github.com/user-attachments/assets/463485e4-29e8-41b2-a69f-e2b96cff43cd)
  
![](https://github.com/user-attachments/assets/1a95b602-67c1-4395-8d68-651a90533f45)
  
## Graphana Dashboard
  
I didn't get all the requested metrics on the graphana dashboard as I was not able to configure prometheus scrape_configs for the nginx and the flask servers. I was however able to showcase some of the power of graphana by showing system resource utilization of those pods with some custom dials using variables for the redis, nginx and web servers
  
![](https://github.com/user-attachments/assets/9e7cb195-650b-44ca-91f5-6a4d59ff8d5a)
  
This is the PromQL statement I used to generate one of these dials
  
![](https://github.com/user-attachments/assets/fba382c5-1c86-4706-bad8-e7334134764a)
  
I used the $instance variable I created to repeat rows based on each instance with both dials
  
![image](https://github.com/user-attachments/assets/d62ee2ad-2a7c-430b-ad11-a24d6e0dbd59)
  


  






