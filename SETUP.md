# Student Management with EKS — Setup Guide

Step-by-step commands to install tools, create an EKS cluster, and deploy the two-tier app.

---

## 1. Install AWS CLI

```bash
curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "awscliv2.zip"
sudo apt install unzip
unzip awscliv2.zip
sudo ./aws/install
aws --version
aws configure
```

---

## 2. Install eksctl

```bash
ARCH=amd64
PLATFORM=$(uname -s)_$ARCH
curl -sLO "https://github.com/eksctl-io/eksctl/releases/latest/download/eksctl_$PLATFORM.tar.gz"
curl -sL "https://github.com/eksctl-io/eksctl/releases/latest/download/eksctl_checksums.txt" | grep $PLATFORM | sha256sum --check
tar -xzf eksctl_$PLATFORM.tar.gz -C /tmp && rm eksctl_$PLATFORM.tar.gz
sudo install -m 0755 /tmp/eksctl /usr/local/bin && rm /tmp/eksctl
eksctl version
```

---

## 3. Install kubectl

```bash
curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"
curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl.sha256"
echo "$(cat kubectl.sha256)  kubectl" | sha256sum --check
sudo install -o root -g root -m 0755 kubectl /usr/local/bin/kubectl
kubectl version --client
```

---

## 4. Create the EKS cluster

```bash
eksctl create cluster --name full-stack-cluster --region us-east-1 --node-type t3.small --nodes-min 2 --nodes-max 3
```

Verify the cluster:

```bash
eksctl get cluster
kubectl get nodes
kubectl get namespace
```

---

## 5. Clone the repo and deploy

```bash
git clone https://github.com/Hazrat16/student-management-with-eks.git
cd student-management-with-eks/
```

Apply manifests in order:

```bash
kubectl apply -f namespace.yaml
kubectl apply -f mysql-secrets.yml
kubectl apply -f mysql-configmap.yml
kubectl apply -f mysql-deployment.yml
kubectl apply -f mysql-svc.yml
kubectl apply -f two-tier-app-deployment.yml
kubectl apply -f two-tier-app-svc.yml
```

---

## 6. Check status

```bash
kubectl get pods -n two-tier-ns
kubectl get svc -n two-tier-ns
kubectl get all -n two-tier-ns
```

---

## 7. Troubleshoot pods (optional)

Replace the pod name with yours from `kubectl get pods -n two-tier-ns`:

```bash
kubectl describe pod/<pod-name> -n two-tier-ns
kubectl describe pod/<pod-name> -n two-tier-ns | grep "error"
```

Example:

```bash
kubectl describe pod/mysql-57c9cd64c6-wdbsw -n two-tier-ns
kubectl describe pod/two-tier-app-6dd99c787f-svt6q -n two-tier-ns
```

---

## 8. Redeploy from scratch (if needed)

Delete all resources in the current directory, then re-apply:

```bash
kubectl delete -f .
kubectl apply -f namespace.yaml -f mysql-secrets.yml
kubectl apply -f mysql-configmap.yml
kubectl apply -f mysql-deployment.yml
kubectl apply -f mysql-svc.yml
kubectl apply -f two-tier-app-deployment.yml
kubectl apply -f two-tier-app-svc.yml
kubectl get pods -n two-tier-ns
kubectl get svc -n two-tier-ns
kubectl get all -n two-tier-ns
```
