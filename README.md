# k8s-applications

Kubernetes manifests and the Jenkins pipeline for my DEPI DevOps graduation project: two Node.js apps deployed to AWS EKS behind an Nginx load balancer, built and released by Jenkins running inside the cluster.

Part of a three-repo project:

| Repo | Role |
|---|---|
| [eks-terraform-infra](https://github.com/workytip/eks-terraform-infra) | Terraform: VPC, EKS cluster, node group, IAM |
| [sample-node-apps](https://github.com/workytip/sample-node-apps) | The two Express apps and their Dockerfiles |
| **k8s-applications** (this repo) | Kubernetes manifests and the CI/CD pipeline |

Project docs: https://k8s-ci-cd-blueprint.lovable.app

## How it works

```
git push ─► Jenkins (pod in EKS)
              ├─ Kaniko builds app1 and app2 images (no Docker daemon needed) ─► Docker Hub
              └─ kubectl apply manifests, rollout restart, wait for rollout status
                                   │
Internet ─► LoadBalancer ─► Nginx (2 replicas) ─► app1-service / app2-service (ClusterIP, port 3000)
```

## Screenshots

| Pipeline in Jenkins (running on EKS) | A build: Kaniko and kubectl agents provisioned as a pod |
|---|---|
| ![Jenkins pipeline](docs/jenkins-pipeline.png) | ![Jenkins build](docs/jenkins-build.png) |

## Layout

| Folder | What |
|---|---|
| `1-jenkins/` | Jenkins namespace, deployment, service, PVC for its data, and a service account with cluster permissions so pipelines can deploy |
| `2-applications/` | `app` namespace, app1 and app2 deployments and ClusterIP services, Nginx deployment with its config as a ConfigMap, exposed through a LoadBalancer service |
| `3-ci-cd/Jenkinsfile` | Pipeline: Kubernetes pod agent with Kaniko and kubectl containers; checkout, build and push images, apply manifests, rolling restart |
| `4-storage/` | StorageClasses for gp3 EBS volumes (EBS CSI driver) |

## Deploy

```bash
# after the cluster from eks-terraform-infra is up
aws eks update-kubeconfig --name <cluster-name> --region <region>
kubectl apply -f 4-storage/ -f 1-jenkins/
kubectl apply -R -f 2-applications/
kubectl get svc -n app        # the Nginx LoadBalancer address
```

In Jenkins, add Docker Hub credentials with the id `dockerhub-credentials` and create a pipeline from `3-ci-cd/Jenkinsfile`.

## What I would improve for production

- Tag images with the commit SHA instead of `latest`, so a rollout always pulls the exact build and rollbacks are possible
- Replace `kubectl apply` from the pipeline with GitOps (Argo CD or Flux)
- Readiness and liveness probes, resource requests and limits, and an Ingress controller with TLS instead of a raw LoadBalancer
