# Project Documentation for Flask, Nginx, and Prometheus/Grafana Kubernetes Application

## Table of Contents
1. [Introduction](#introduction)
2. [Workflow and Execution](#workflow-and-execution)
3. [Component Descriptions](#component-descriptions)
4. [Testing Procedures](#testing-procedures)
5. [Monitoring and Validation](#monitoring-and-validation)
6. [Conclusion](#conclusion)

---

## 1. Introduction

This document outlines the design, implementation, and testing process for a web application deployed on a Kubernetes cluster. The application uses **Flask**, **Nginx**, **Redis**, **Prometheus**, and **Grafana** to track requests, display metrics, and manage configurations in a Kubernetes environment. 

The project consists of the following key components:
- **Flask Application**: A basic web service that integrates Redis for request counting and serves dynamic HTML pages.
- **Nginx Reverse Proxy**: A container running Nginx as a reverse proxy to route traffic to the Flask application.
- **Kubernetes**: Orchestrates and manages the deployment of the Flask and Nginx containers, along with the configuration of Kubernetes Secrets and ConfigMaps.
- **Prometheus and Grafana**: Used for monitoring the health and performance metrics of the application.

---

## 2. Workflow and Execution

### Step 1: Create Docker Images

1. **Nginx Docker Image**: 
    - A Dockerfile is created to configure Nginx as a reverse proxy for routing incoming traffic to the Flask application.
    - The image will be built and deployed within a Kubernetes pod.

2. **Flask Docker Image**:
    - A Dockerfile is created to package the Flask application, ensuring that all dependencies are installed and the application is correctly configured to run within a container.
    - This image will be deployed within Kubernetes as a Flask service.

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

## 3. Component Descriptions

### 3.1 Flask Application
The Flask application is a web service that tracks incoming requests, retrieves configuration from the ConfigMap, and serves a dynamic HTML page with the following:
- Request count (from Redis).
- Container ID (to identify which pod is handling the request).
- Configuration data (application version, environment, feature toggle) from ConfigMap.

### 3.2 Nginx Reverse Proxy
Nginx acts as a reverse proxy to route incoming HTTP requests to the appropriate Flask container. It ensures that the traffic is distributed correctly and can be scaled across multiple pods in a Kubernetes environment.

### 3.3 Redis
Redis is used as an in-memory data store to keep track of the total number of requests received by the Flask application. It stores the request count, which is incremented each time the web page is accessed.

### 3.4 Kubernetes Secrets
Kubernetes Secrets are used to securely store sensitive information, such as database credentials or passwords. These secrets are made available to the Flask application as environment variables or mounted as files.

### 3.5 Kubernetes ConfigMap
Kubernetes ConfigMap is used to store non-sensitive configuration values, such as the application environment, version, and feature toggles. These values are injected into the Flask application at runtime.

### 3.6 Prometheus
Prometheus is used to monitor the health and performance of the Flask and Nginx services. It collects metrics like request rates, error rates, and resource utilization (CPU, memory) from the pods.

### 3.7 Grafana
Grafana is used to visualize the metrics collected by Prometheus. Custom dashboards will be created to monitor key performance indicators such as:
- Request rates.
- Response times.
- Error rates.
- Resource utilization (CPU, memory).
- Redis cache hits/misses.

---

## 4. Testing Procedures

### 4.1 Flask Application Test
- Test if the Flask app correctly increments the request count in Redis on each page load.
- Test if the application retrieves and displays the container ID and configuration data (from the ConfigMap).

### 4.2 Kubernetes Resource Validation
- Use `kubectl get pods` to ensure that the Flask and Nginx pods are deployed and running.
- Use `kubectl describe` to inspect the Kubernetes resources (Pods, Deployments, Services) and ensure they are correctly configured.

### 4.3 Prometheus and Grafana Validation
- Verify that Prometheus is correctly scraping metrics from the Flask and Nginx pods.
- Ensure that Grafana dashboards display the expected metrics, including request rates, error rates, and resource utilization.

---

## 5. Monitoring and Validation

### 5.1 Prometheus Setup
- Prometheus will be configured to scrape metrics from the Flask and Nginx containers using Prometheus exporters.
- It will collect metrics such as request rates, response times, error rates, and resource utilization.

### 5.2 Grafana Dashboard Creation
- A Grafana dashboard will be created to display the following metrics:
    - Request rates for both Nginx and Flask.
    - Average response times for both services.
    - HTTP error rates (4xx and 5xx).
    - Resource utilization (CPU, memory).
    - Redis cache hits and misses.

### 5.3 Alert Configuration in Prometheus
- Alerts will be set up in Prometheus to notify when specific thresholds are exceeded, such as:
    - High CPU or memory usage.
    - High error rates or failed health checks.

---

## 6. Conclusion

This project demonstrates how to deploy and monitor a multi-component application using Kubernetes. By integrating Flask, Nginx, Redis, and Prometheus/Grafana, the application not only tracks requests and displays dynamic content but also provides a robust monitoring system for observing performance and health in real-time. 

The project also emphasizes the importance of secure configuration management using Kubernetes Secrets and ConfigMap, and the flexibility of managing configurations externally from the application container. This setup allows for easy updates and scalable deployments in a Kubernetes environment.

---

