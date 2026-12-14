# IoT Public Repository

> This repository is related to the **Inception of Things (IoT)** project.

It contains the Kubernetes application developed for the Inception of Things
P3 exercise. It serves a static HTML page from a lightweight Alpine Linux
container on port `8080`.

## Project structure

```text
.
├── app/
│   ├── Dockerfile
│   └── index.html
└── manifest/
    └── app.yaml
```

- `app/index.html` contains the web page served by the container.
- `app/Dockerfile` builds an Alpine-based BusyBox HTTP server image.
- `manifest/app.yaml` creates the Kubernetes namespace, deployment, and service.

## Requirements

- Docker
- A Kubernetes cluster
- `kubectl` configured to access the cluster
- Docker Hub or another container registry (for publishing the image)

## Build the container image

Run the build from the repository root:

```bash
docker build -t mickramah/iot-image:v2 ./app
```

Test it locally:

```bash
docker run --rm -p 8080:8080 mickramah/iot-image:v2
```

Open `http://localhost:8080`. Stop the container with `Ctrl+C`.

## Publish the image

```bash
docker login
docker push mickramah/iot-image:v2
```

When using a different image name or tag, update the `image` field in
`manifest/app.yaml` before deploying.

```example
    image: mickramah/iot-image:v2 => mickramah/iot-image:v1

```

## Deploy to Kubernetes

Apply the manifest:

### Manual deployment

```bash
kubectl apply -f manifest/app.yaml
```

### automatisation with argocd in Inception Of Things Project

```bash
make
```

This creates or updates:

- Namespace: `dev`
- Deployment: `application`
- Service: `application`

The deployment runs one replica and uses the image
`mickramah/iot-image:v2`.

Check the deployment:

```bash
kubectl get namespace dev
kubectl get deployments,pods,services -n dev
kubectl rollout status deployment/application -n dev
```

View the application logs:

```bash
kubectl logs -n dev deployment/application
```

## Access the application

The Kubernetes service uses `NodePort` and exposes the application on port
`30080`.

```bash
kubectl get service application -n dev
```

Then open `http://<node-ip>:30080` in a browser, replacing `<node-ip>` with the
IP address of a Kubernetes node.

For a local cluster, this commonly resolves to:

- `http://localhost:30080`
- `http://127.0.0.1:30080`

## Update and redeploy

After changing the page or Docker configuration:

```bash
docker build -t mickramah/iot-image:v2 ./app
docker push mickramah/iot-image:v2
kubectl rollout restart deployment/application -n dev
kubectl rollout status deployment/application -n dev
```

For a permanent new release, choose a new image tag and update the manifest
before applying it:

```bash
kubectl apply -f manifest/app.yaml
```

## Remove the deployment

```bash
kubectl delete -f manifest/app.yaml
```
