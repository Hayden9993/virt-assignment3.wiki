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
  
### Step 2: Set Up Flask Application

1. **Flask Application Code**:
    - The Flask application will be designed to track the number of requests using Redis.
    - The application will retrieve and display configuration values (such as version and environment) from a Kubernetes ConfigMap.
    - The application will also display its container ID, which will be useful for identifying which instance of the application is handling the request.

2. **Dynamic HTML Template**:
    - A dynamic HTML page will be created that displays:
        - The request count from Redis.
        - The container ID.
        - Application configuration data (version, environment, feature toggle).

### Step 3: Create Kubernetes Resources

1. **Nginx Deployment YAML**:
    - A Kubernetes YAML file will define a DaemonSet and Service for Nginx.
    - The DaemonSet ensures that an Nginx pod is deployed on every node of the Kubernetes cluster.

2. **Flask Deployment and Service YAML**:
    - A Kubernetes YAML file will define a Deployment and Service for the Flask application.
    - The Service will expose the Flask app to Nginx, which acts as a reverse proxy.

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

