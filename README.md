# Student Management with EKS

Two-tier Student Attendance app (frontend + MySQL) on Amazon EKS.

**Repo:** [https://github.com/Hazrat16/student-management-with-eks](https://github.com/Hazrat16/student-management-with-eks)

**Blog:** [I deployed my first app on EKS. Then I terminated the EC2s and AWS kept charging me.](https://www.linkedin.com/pulse/i-deployed-my-first-app-eks-terminated-ec2s-aws-kept-charging-ali-qdr2c/)

---

## Setup guide

Step-by-step commands to install tools, create an EKS cluster, deploy the app, and tear everything down so AWS stops charging.

This stack bills for more than EC2. The control plane, NAT Gateway, load balancer, volumes, and CloudFormation-owned VPC keep running until you delete the cluster — not just the instances.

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

This starts billing for the EKS control plane, worker nodes, NAT Gateway, and later the app load balancer. Tear it down the same day using section 10 — do not only terminate EC2 instances.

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

---

## 9. Costing pitfall (do not only terminate EC2)

Terminating worker nodes or the jump host does **not** stop the bill.

`eksctl create cluster` also creates:

- EKS control plane (bills even with **zero** nodes)
- VPC, NAT Gateway, and Elastic IP
- CloudFormation stacks (they own that networking)
- A LoadBalancer service = a real AWS ELB

Your jump host (`eks-cp-machine`, if you used one) is separate. Cluster delete will not remove it.

---

## 10. Tear down (this is what actually stops charges)

Do this **before** you click Terminate on the nodes.

### Delete the app (removes the load balancer)

```bash
kubectl delete namespace two-tier-ns
```

Wait until **EC2 → Load Balancers** is empty. A leftover ELB can block VPC deletion.

### Delete the cluster

```bash
eksctl delete cluster --name full-stack-cluster --region us-east-1 --wait
```

Wait until both `eksctl-full-stack-cluster-*` CloudFormation stacks are **deleted**, not just `DELETE_IN_PROGRESS`. That removes the control plane, node group, VPC, NAT Gateway, and NAT Elastic IP.

### Terminate the jump host yourself

If you used a separate EC2 box for kubectl/eksctl, terminate it in the console. `eksctl` did not create it.

### Sweep leftovers in `us-east-1`

Confirm these are empty/gone:

1. EC2 → Load Balancers
2. VPC → NAT Gateways (wait until **Deleted**)
3. EC2 → Elastic IPs (release unused ones)
4. EC2 → Volumes with status `available`
5. EKS → Clusters
6. CloudFormation → no `eksctl-full-stack-cluster-*` stacks
7. VPC → no `eksctl-…` VPC (keep the default VPC)

```bash
export AWS_DEFAULT_REGION=us-east-1

aws eks list-clusters
aws ec2 describe-nat-gateways \
  --filter Name=state,Values=available,pending,deleting \
  --query 'NatGateways[].NatGatewayId'
aws ec2 describe-addresses --query 'Addresses[].PublicIp'
aws elbv2 describe-load-balancers --query 'LoadBalancers[].LoadBalancerName'
aws ec2 describe-volumes --filters Name=status,Values=available \
  --query 'Volumes[].VolumeId'
aws cloudformation list-stacks \
  --stack-status-filter CREATE_COMPLETE UPDATE_COMPLETE DELETE_FAILED \
  --query 'StackSummaries[?contains(StackName, `eksctl`)].StackName'
```

If anything still prints, AWS is still charging for it.
