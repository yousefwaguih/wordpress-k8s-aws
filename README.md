# 🚀 WordPress on Kubernetes — AWS EBS + EFS (Self-Managed Cluster)

![Kubernetes](https://img.shields.io/badge/Kubernetes-kubeadm-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-8.0-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![WordPress](https://img.shields.io/badge/WordPress-php8.2-21759B?style=for-the-badge&logo=wordpress&logoColor=white)
![AWS EBS](https://img.shields.io/badge/AWS-EBS-FF9900?style=for-the-badge&logo=amazonaws&logoColor=white)
![AWS EFS](https://img.shields.io/badge/AWS-EFS-FF9900?style=for-the-badge&logo=amazonaws&logoColor=white)

> A production-style, highly available **WordPress** deployment on a **self-managed Kubernetes cluster** (kubeadm), backed by **AWS EBS** for MySQL persistent storage and **AWS EFS** for WordPress shared storage — exposed externally via an **AWS Load Balancer**.

---

## 📐 Architecture

![Architecture Diagram](docs/architecture%20diagram.png)

### Flow Overview

| Traffic Path | Description |
|---|---|
| Internet → AWS Load Balancer | External users hit the LoadBalancer DNS |
| LoadBalancer → `wordpress-svc` | Routes to WordPress pods on port 80 |
| WordPress → `mysql-svc` | Internal ClusterIP connection on port 3306 |
| MySQL → EBS Volume | Persistent DB storage (ReadWriteOnce) |
| WordPress → EFS Volume | Shared file storage (ReadWriteMany) |
| Both apps → `mysql-pass` Secret | Shared Kubernetes Secret for DB credentials |

---

## 🛠️ Tech Stack

| Layer | Technology | Details |
|---|---|---|
| Container Orchestration | Kubernetes (kubeadm) | Self-managed cluster |
| Database | MySQL 8.0 | Single-replica Deployment |
| Application | WordPress php8.2-apache | Multi-replica ready |
| MySQL Storage | AWS EBS | Dynamic provisioning via EBS CSI Driver |
| WordPress Storage | AWS EFS | Static PV, ReadWriteMany |
| Secret Management | Kubernetes Secrets | Password encoded via OpenSSL |
| External Access | AWS Load Balancer | LoadBalancer-type Service, port 80 |
| IAM | AWS IAM User | Least-privilege: EBS + EFS only |

---

## ✅ Prerequisites

Make sure the following are ready before deploying:

- A running **kubeadm Kubernetes cluster** (control-plane + at least one worker node)
- **AWS EBS CSI Driver** installed on the cluster
- **AWS EFS CSI Driver** installed on the cluster
- An **EFS file system** provisioned on AWS with:
  - A valid Filesystem ID (e.g., `fs-xxxxxxxx`)
  - An Access Point ID (e.g., `fsap-xxxxxxxx`)
- An **IAM user** created with scoped permissions for EBS and EFS
- `kubectl` configured and pointing to your cluster
- Basic familiarity with `kubectl apply`

---

## 🚀 Deployment Steps

### Step 1 — Clone the Repository

```bash
git clone https://github.com/yousefwaguih/wordpress-k8s-aws.git
cd wordpress-k8s-aws
```

---

### Step 2 — Create the Kubernetes Secret

> ⚠️ The `secret.yaml` in this repo is a **template only** — no real credentials are stored.

Generate your own base64-encoded password:

```bash
echo -n 'your-strong-password' | base64
```

Edit `manifests/mysql/secret.yaml` and replace `<BASE64_ENCODED_PASSWORD>` with the output, then apply:

```bash
kubectl apply -f manifests/mysql/secret.yaml
```

Verify the secret was created:

```bash
kubectl get secret mysql-pass
```

---

### Step 3 — Deploy MySQL

Apply in this exact order:

```bash
kubectl apply -f manifests/mysql/storageclass.yaml
kubectl apply -f manifests/mysql/pvc.yaml
kubectl apply -f manifests/mysql/deployment.yaml
kubectl apply -f manifests/mysql/service.yaml
```

Wait for the MySQL pod to be Running before proceeding:

```bash
kubectl get pods -l tier=mysql -w
```

---

### Step 4 — Deploy WordPress

```bash
kubectl apply -f manifests/wordpress/storageclass.yaml
kubectl apply -f manifests/wordpress/pv-efs.yaml
kubectl apply -f manifests/wordpress/pvc.yaml
kubectl apply -f manifests/wordpress/deployment.yaml
kubectl apply -f manifests/wordpress/service.yaml
```

---

### Step 5 — Verify the Deployment

```bash
# All nodes healthy
kubectl get nodes -o wide

# All pods running
kubectl get pods -o wide

# PV and PVC bound
kubectl get pv,pvc

# Services — grab the LoadBalancer EXTERNAL-IP
kubectl get svc
```

Expected output for services:

```
NAME            TYPE           CLUSTER-IP     EXTERNAL-IP        PORT(S)
mysql-svc       ClusterIP      10.96.x.x      <none>             3306/TCP
wordpress-svc   LoadBalancer   10.96.x.x      <your-lb-dns>      80:xxxxx/TCP
```

---

### Step 6 — Access WordPress

Copy the `EXTERNAL-IP` from `wordpress-svc` and open it in your browser:

```
http://<EXTERNAL-IP>
```

Complete the WordPress installation wizard and you're live! 🎉

---

## 🔐 Security Notes

- **Kubernetes Secrets** are used to store MySQL credentials — never hardcoded in Deployment manifests.
- The database password was encoded using **OpenSSL** before being added to the cluster.
- A dedicated **IAM user** was created with **least-privilege permissions** scoped only to EBS and EFS — no root AWS credentials were used.
- The `secret.yaml` committed to this repository contains a **placeholder only** — no real credentials are exposed.
- `.gitignore` is configured to prevent accidental commits of files containing real secret values.
- MySQL is accessible **only internally** via ClusterIP — it is never exposed to the internet.

---

## 🔧 Troubleshooting

### PVC stuck in `Pending` state

```bash
kubectl describe pvc <pvc-name>
```

**MySQL PVC (EBS):** Make sure the EBS CSI Driver is installed and the node is running — EBS uses `WaitForFirstConsumer` so the PVC won't bind until a pod is scheduled.

**WordPress PVC (EFS):** Verify the `volumeHandle` in `pv-efs.yaml` matches your actual EFS Filesystem ID and Access Point ID.

---

### Pod stuck in `CrashLoopBackOff`

```bash
kubectl logs <pod-name>
```

Common causes:
- Wrong password in the Secret (mismatch between MySQL and WordPress env vars)
- MySQL pod not ready yet when WordPress starts — wait and let Kubernetes retry

---

### WordPress can't connect to MySQL

```bash
kubectl exec -it <wordpress-pod> -- env | grep WORDPRESS_DB
```

Make sure `WORDPRESS_DB_HOST` is set to `mysql-svc` and the MySQL pod is Running and Ready.

---

### LoadBalancer EXTERNAL-IP stuck in `<pending>`

This usually means the AWS Load Balancer Controller is not installed or the IAM permissions for the node are missing. Verify with:

```bash
kubectl describe svc wordpress-svc
```

---

## 📁 Repository Structure

```
wordpress-k8s-aws/
│
├── README.md
├── .gitignore
│
├── manifests/
│   ├── mysql/
│   │   ├── deployment.yaml        # MySQL Deployment (mysql:8.0)
│   │   ├── service.yaml           # ClusterIP Service — port 3306
│   │   ├── secret.yaml            # Secret template (no real credentials)
│   │   ├── pvc.yaml               # PVC — 5Gi ReadWriteOnce
│   │   └── storageclass.yaml      # StorageClass — ebs.csi.aws.com
│   │
│   └── wordpress/
│       ├── deployment.yaml        # WordPress Deployment (php8.2-apache)
│       ├── service.yaml           # LoadBalancer Service — port 80
│       ├── pvc.yaml               # PVC — 5Gi ReadWriteMany
│       ├── pv-efs.yaml            # Static PV — EFS volumeHandle
│       └── storageclass.yaml      # StorageClass — efs.csi.aws.com
│
├── docs/
│   └── architecture diagram.png   # Full architecture diagram
│
└── screenshots/
    ├── 1-nodes-ready.png
    ├── 2-pods-running.png
    ├── 3-pv-pvc-bound.png
    ├── 4-services.png
    ├── 5-wordpress-ui(1).png
    ├── 5-wordpress-ui(2).png
    ├── 6-aws-ebs.png
    └── 7-aws-efs.png
```

---

## 📸 Screenshots

### Cluster Nodes Ready
![Nodes](screenshots/1-nodes-ready.png)

### All Pods Running
![Pods](screenshots/2-pods-running.png)

### PV & PVC Bound
![Storage](screenshots/3-pv-pvc-bound.png)

### Services
![Services](screenshots/4-services.png)

### WordPress UI — Admin Dashboard
![WordPress Admin](screenshots/5-wordpress-ui(1).png)

### WordPress UI — Live Site
![WordPress Site](screenshots/5-wordpress-ui(2).png)

### AWS EBS Volume
![EBS](screenshots/6-aws-ebs.png)

### AWS EFS File System
![EFS](screenshots/7-aws-efs.png)

---

## 👤 Author

**Yousef Waguih Hosny**  
*DevOps & Cloud Engineer*

[![GitHub](https://img.shields.io/badge/GitHub-yousefwaguih-181717?style=flat-square&logo=github)](https://github.com/yousefwaguih)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=flat-square&logo=linkedin)](https://linkedin.com/in/<your-linkedin>)
[![Email](https://img.shields.io/badge/Email-Contact-D14836?style=flat-square&logo=gmail)](mailto:<your-email>)

---

## 📄 License

This project is open source and available under the [MIT License](LICENSE).
