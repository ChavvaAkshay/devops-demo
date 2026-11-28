# DevOps Demo: CI/CD Pipeline with Jenkins, Docker, Kubernetes and Helm

A Spring Boot application with a complete CI/CD pipeline running on an AWS EC2 instance. A `git push` automatically builds the app, creates a versioned Docker image, publishes it to Docker Hub and rolls it out to Kubernetes using a Helm chart.

## Architecture

```
Developer
   |  git push
   v
GitHub (source code, Dockerfile, Jenkinsfile, Helm chart)
   |  Jenkins polls for changes
   v
Jenkins (on AWS EC2)
   1. Build jar          (Maven wrapper)
   2. Build image        (Docker, tagged with the build number)
   3. Push image         (Docker Hub, credentials stored in Jenkins)
   4. Deploy             (helm upgrade --install)
   v
Kubernetes (kind cluster on the same EC2 instance)
   Deployment: 2 replicas, rolling updates
   Service: ClusterIP on port 80 -> container port 8080
```

## Tech stack

| Area | Tool |
|---|---|
| Cloud | AWS EC2 (Ubuntu) |
| Application | Java 17, Spring Boot, Maven |
| Containers | Docker, Docker Hub |
| CI/CD | Jenkins (declarative pipeline, Poll SCM) |
| Orchestration | Kubernetes (kind), kubectl |
| Packaging | Helm |
| Source control | Git, GitHub |

## Repository layout

```
.
├── src/                  Spring Boot application
├── Dockerfile            Builds the container image from the jar
├── Jenkinsfile           Pipeline definition (build, image, push, deploy)
├── devops-chart/         Helm chart (Deployment, Service, values)
└── k8s/                  Plain Kubernetes manifests (used before Helm)
```

## Pipeline stages

1. **Build jar**: `./mvnw clean package` creates the application jar.
2. **Build image**: `docker build` creates `akshaychavva/devops-demo:<BUILD_NUMBER>`, so every build is traceable.
3. **Push image**: logs in to Docker Hub with a Jenkins credential (`dockerhub-creds`) and pushes the image. No secret is stored in the code.
4. **Deploy**: `helm upgrade --install` rolls out the new image tag with 2 replicas and waits until the rollout succeeds.

## Run it yourself

Prerequisites on the server: Docker, Java 21 (for Jenkins), Jenkins, kind, kubectl and Helm.

```bash
# Create the cluster
kind create cluster --name devops

# Deploy the chart manually
helm upgrade --install devops-demo devops-chart \
  --set fullnameOverride=devops-demo \
  --set image.tag=<TAG> --wait

# Test it
kubectl port-forward svc/devops-demo 8083:80 &
curl localhost:8083
```

In Jenkins:
1. Add a **Username with password** credential with the ID `dockerhub-creds` (Docker Hub username and access token).
2. Create a **Pipeline** job using *Pipeline script from SCM*, pointing at this repository, branch `main`, script path `Jenkinsfile`.
3. Enable **Poll SCM** with the schedule `* * * * *` so every push starts a build.

## What I learned

- Containerizing a Spring Boot app and exposing it with a port mapping.
- Versioning images by build number and publishing them to a registry.
- Keeping secrets in the CI tool's credential store instead of the repository.
- Writing a declarative Jenkinsfile and giving the Jenkins user access to Docker and the cluster.
- Rolling updates and self-healing in Kubernetes (deleting a pod brings a new one up).
- Packaging manifests as a Helm chart and moving from `kubectl apply` to `helm upgrade --install`.

## Possible improvements

- Replace Poll SCM with a GitHub webhook.
- Add unit tests and a code-quality stage.
- Add monitoring with Prometheus and Grafana.
- Move from kind to Amazon EKS.
- Provision the EC2 instance with Terraform.
