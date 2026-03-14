# Python Flask Kubernetes Lab

A Kubernetes lab project that deploys a previously containerized Python Flask application into a local `kind` cluster using a Deployment and a Service.

## Objective

Deploy the Flask app into Kubernetes, expose it through a Service, verify Pod health and replica state, and access the application locally through `kubectl port-forward`.

## Components

- `Deployment` - manages 2 Flask app replicas
- `Pods` - run the Flask app container
- `Service` - provides stable access to the Pods
- `kind` - local Kubernetes cluster runtime
- `kubectl` - Kubernetes management CLI

## Project Structure

```text
python-flask-k8s-lab/
├── docs/
├── k8s/
│   ├── deployment.yaml
│   └── service.yaml
├── README.md
└── .gitignore
```

## Kubernetes Resources

### Deployment

- name: `python-flask-k8s-lab`
- replicas: `2`
- container image: `python-flask-devops-lab:v1`

### Service

- name: `python-flask-k8s-service`
- type: `NodePort`
- service port: `5000`
- targetPort: `5000`
- nodePort: `30080`

## Commands Used

```bash
kind create cluster --wait 60s
docker build -t python-flask-devops-lab:v1 .
kind load docker-image python-flask-devops-lab:v1

kubectl apply -f k8s/deployment.yaml
kubectl apply -f k8s/service.yaml

kubectl get deployments
kubectl get pods -o wide
kubectl get services

kubectl port-forward service/python-flask-k8s-service 8080:5000
```

## Verification

The application was verified through:

- `kubectl get deployments`
- `kubectl get pods -o wide`
- `kubectl get services`
- browser access through `http://127.0.0.1:8080`

## What I Learned

- how a Kubernetes Deployment manages replicas
- how a Service selects Pods through labels
- the difference between Pod IP, ClusterIP, NodePort, and localhost port-forwarding
- how to load a local Docker image into a `kind` cluster
- the distinction between control plane, node, Pod, and Service

## Related Project

This lab deploys the image built in:

- `python-flask-devops-lab`






