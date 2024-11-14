# Assignment 3 Documentation

## Workflow and Execution

### Creating Docker Images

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
  
### Set Up Flask Application
  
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

### Creating Kubernetes Resources
  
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

### Step 4: Secrets and ConfigMap Integration

1. **Secrets Configuration**:
    - Sensitive information (such as Redis passwords) will be securely managed using Kubernetes Secrets.
    - Secrets will be stored in a Kubernetes Secret resource and injected into the Flask application.

2. **ConfigMap for Application Configuration**:
    - A Kubernetes ConfigMap will be used to store non-sensitive application configuration such as environment settings, feature toggles, and application version.
    - The Flask application will retrieve this configuration from the ConfigMap at runtime.

### Step 5: Application Testing and Validation

1. **Test Flask Application**:
    - Ensure that the Flask application correctly increments the request count in Redis and serves the dynamic HTML page with the appropriate data.
    - Validate that the application can retrieve and display configuration values from the ConfigMap.

2. **Validate Kubernetes Deployment**:
    - Use `kubectl` commands to verify that the Flask and Nginx pods are deployed and running correctly.
    - Ensure that the Flask application is accessible through the Nginx reverse proxy.

---

## Component Descriptions

### Flask Application
The Flask application is a web service that tracks incoming requests, retrieves configuration from the ConfigMap, and serves a dynamic HTML page with the following:
- Request count (from Redis).
- Container ID (to identify which pod is handling the request).
- Configuration data (application version, environment, feature toggle) from ConfigMap.

### Nginx Reverse Proxy
Nginx acts as a reverse proxy to route incoming HTTP requests to the appropriate Flask container. It ensures that the traffic is distributed correctly and can be scaled across multiple pods in a Kubernetes environment.

### Redis
Redis is used as an in-memory data store to keep track of the total number of requests received by the Flask application. It stores the request count, which is incremented each time the web page is accessed.

### Kubernetes Secrets
Kubernetes Secrets are used to securely store sensitive information, such as database credentials or passwords. These secrets are made available to the Flask application as environment variables or mounted as files.

### Kubernetes ConfigMap
Kubernetes ConfigMap is used to store non-sensitive configuration values, such as the application environment, version, and feature toggles. These values are injected into the Flask application at runtime.

### Prometheus
Prometheus is used to monitor the health and performance of the Flask and Nginx services. It collects metrics like request rates, error rates, and resource utilization (CPU, memory) from the pods.

### Grafana
Grafana is used to visualize the metrics collected by Prometheus. Custom dashboards will be created to monitor key performance indicators such as:
- Request rates.
- Response times.
- Error rates.
- Resource utilization (CPU, memory).
- Redis cache hits/misses.

