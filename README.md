# kubernetes-openclaw

## Overview

This repository provides Kubernetes manifests and a comprehensive step-by-step runbook for deploying OpenClaw on a Kubernetes cluster. OpenClaw is [brief description if known, otherwise omit or placeholder].

The repository includes all necessary Kubernetes resources such as namespace, persistent volume claims, configmaps, services, and deployments to set up OpenClaw in a production-ready environment.

## Prerequisites

Before deploying OpenClaw, ensure you have the following:

- A Kubernetes cluster (version 1.19 or later recommended)
- `kubectl` installed and configured to access your cluster
- Sufficient cluster resources (CPU, memory, storage) for OpenClaw
- Persistent storage class available for PVCs

## Quick Start

To deploy OpenClaw quickly:

```bash
kubectl apply -f openclaw-namespace.yaml
kubectl apply -f openclaw-pvc.yaml
kubectl apply -f openclaw-configmap.yaml
kubectl apply -f openclaw-service.yaml
kubectl apply -f openclaw-deployment.yaml
```

## Detailed Deployment Runbook

Follow these steps in order to deploy OpenClaw systematically:

### Step 1: Create Namespace

Create the dedicated namespace for OpenClaw:

```bash
kubectl apply -f openclaw-namespace.yaml
```

Verify the namespace was created:

```bash
kubectl get namespaces | grep openclaw
```

### Step 2: Provision Persistent Storage

Apply the persistent volume claim for data persistence:

```bash
kubectl apply -f openclaw-pvc.yaml
```

Check the PVC status:

```bash
kubectl get pvc -n openclaw
```

Wait until the PVC status shows `Bound`.

### Step 3: Configure Application Settings

Apply the configmap containing OpenClaw configuration:

```bash
kubectl apply -f openclaw-configmap.yaml
```

### Step 4: Deploy Service

Create the Kubernetes service for OpenClaw:

```bash
kubectl apply -f openclaw-service.yaml
```

### Step 5: Deploy Application

Finally, deploy the OpenClaw application:

```bash
kubectl apply -f openclaw-deployment.yaml
```

### Step 6: Create the secrets

Create the required secrets:

```bash
kubectl create secret generic openclaw-secrets -n openclaw \
    --from-literal=OPENCLAW_GATEWAY_TOKEN="$OPENCLAW_GATEWAY_TOKEN" \
    --from-literal=ANTHROPIC_API_KEY="$ANTHROPIC_API_KEY" \
    --from-literal=OPENAI_API_KEY="$OPENAI_API_KEY" \
    --from-literal=GEMINI_API_KEY="$GEMINI_API_KEY" \
    --from-literal=OPENROUTER_API_KEY="$OPENROUTER_API_KEY" \
```

### Step 6: Verify Deployment

Check that all resources are running correctly:

```bash
kubectl get all -n openclaw
```

Ensure the pods are in `Running` status:

```bash
kubectl get pods -n openclaw
```

## Accessing OpenClaw

Once deployed, you can access OpenClaw through the service. First, find the service details:

```bash
kubectl get svc -n openclaw
```

For local access, you can port-forward the service:

```bash
kubectl port-forward -n openclaw svc/openclaw-service 8080:80
```

Then access OpenClaw at `http://localhost:8080`.

For production access, consider setting up an Ingress resource (not included in this repository).

## Configuration

OpenClaw is configured via the `openclaw-configmap.yaml` file. Key configuration options include:

- [List key config options if known]

To modify configuration:

1. Edit `openclaw-configmap.yaml`
2. Apply the changes: `kubectl apply -f openclaw-configmap.yaml`
3. Restart the deployment: `kubectl rollout restart deployment/openclaw-deployment -n openclaw`

## Troubleshooting

### Common Issues

1. **PVC not binding**: Ensure your cluster has a default storage class or specify one in the PVC.

2. **Pods not starting**: Check pod logs:
   ```bash
   kubectl logs -n openclaw <pod-name>
   ```

3. **Service not accessible**: Verify service ports and firewall rules.

### Logs and Monitoring

View application logs:

```bash
kubectl logs -f deployment/openclaw-deployment -n openclaw
```

## Cleanup

To remove OpenClaw from your cluster:

```bash
kubectl delete -f openclaw-deployment.yaml
kubectl delete -f openclaw-service.yaml
kubectl delete -f openclaw-configmap.yaml
kubectl delete -f openclaw-pvc.yaml
kubectl delete -f openclaw-namespace.yaml
```

Note: This will permanently delete all data in the persistent volume.

## Contributing

[Add contribution guidelines if applicable]

## License

[Add license information if applicable]


