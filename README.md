# 🚀 DevOps Interview Coding Practice – Hands-on README

**Technologies:** Kubernetes | Terraform | Docker | Jenkins | GitHub Actions

**Level:** Beginner to Intermediate  
**Target Audience:** DevOps Engineers (0–5 Years Experience)

---

# 1. Kubernetes – Manifest File Coding

## Question 1: Create a Kubernetes Pod

**Interviewer Question:**

Write a Kubernetes YAML manifest to create an Nginx Pod with the following requirements:

1. Pod name should be `nginx-pod`.
2. Container name should be `nginx-container`.
3. Use the `nginx` image.
4. Expose container port `80`.
5. Add a label `app: nginx`.

**Expected Answer:**

File: `pod.yaml`

```yaml
apiVersion: v1
kind: Pod

metadata:
  name: nginx-pod
  labels:
    app: nginx

spec:
  containers:
    - name: nginx-container
      image: nginx:1.27
      ports:
        - containerPort: 80
```

**Execute:**

```bash
kubectl apply -f pod.yaml

kubectl get pods

kubectl describe pod nginx-pod
```

**Expected Output:**

```text
NAME        READY   STATUS    RESTARTS
nginx-pod   1/1     Running   0
```

**Follow-up Interview Questions:**

1. What is the difference between a Pod and a container?
2. Can we run multiple containers inside one Pod?
3. What happens if a standalone Pod gets deleted?
4. What is the purpose of labels?

---

## Question 2: Create a Kubernetes Deployment

**Interviewer Question:**

Write a Kubernetes Deployment manifest with the following requirements:

1. Deployment name should be `nginx-deployment`.
2. Create 3 replicas.
3. Use the `nginx` image.
4. Container port should be `80`.
5. Add the label `app: nginx`.

**Expected Answer:**

File: `deployment.yaml`

```yaml
apiVersion: apps/v1
kind: Deployment

metadata:
  name: nginx-deployment

spec:
  replicas: 3

  selector:
    matchLabels:
      app: nginx

  template:
    metadata:
      labels:
        app: nginx

    spec:
      containers:
        - name: nginx-container
          image: nginx:1.27

          ports:
            - containerPort: 80
```

**Execute:**

```bash
kubectl apply -f deployment.yaml

kubectl get deployments

kubectl get pods
```

**Expected Output:**

```text
NAME               READY   UP-TO-DATE   AVAILABLE
nginx-deployment   3/3     3            3
```

**Follow-up Interview Questions:**

1. What is a ReplicaSet?
2. What is the purpose of `replicas: 3`?
3. What happens if one Pod gets deleted?
4. How do you scale a Deployment?

```bash
kubectl scale deployment nginx-deployment --replicas=5
```

---

# 2. Terraform – Infrastructure as Code

## Question 1: Create an EC2 Instance Using Terraform

**Interviewer Question:**

Write Terraform code to create an EC2 instance in AWS with the following requirements:

1. AWS region should be `us-east-1`.
2. Use Amazon Linux 2023 AMI.
3. Instance type should be `t2.micro`.
4. Assign the instance name `DevOps-Server`.
5. Display the public IP address as output.

**Expected Answer:**

File: `main.tf`

```hcl
terraform {
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 5.0"
    }
  }
}

provider "aws" {
  region = "us-east-1"
}

data "aws_ami" "amazon_linux" {
  most_recent = true
  owners      = ["amazon"]

  filter {
    name   = "name"
    values = ["al2023-ami-2023.*-x86_64"]
  }
}

resource "aws_instance" "web" {
  ami           = data.aws_ami.amazon_linux.id
  instance_type = "t2.micro"

  tags = {
    Name = "DevOps-Server"
  }
}

output "instance_public_ip" {
  value = aws_instance.web.public_ip
}
```

**Execute:**

```bash
terraform init

terraform fmt

terraform validate

terraform plan

terraform apply
```

**Expected Output:**

```text
Apply complete! Resources: 1 added,
0 changed, 0 destroyed.

instance_public_ip = "54.x.x.x"
```

**Follow-up Interview Questions:**

1. What is Terraform state?
2. What is the difference between `terraform plan` and `terraform apply`?
3. What is a Terraform provider?
4. What is a data source?
5. How do you destroy the EC2 instance?

```bash
terraform destroy
```

---

## Question 2: Create a VPC Using Terraform

**Interviewer Question:**

Write Terraform code to create an AWS VPC with the following requirements:

1. VPC CIDR should be `10.0.0.0/16`.
2. Create one public subnet.
3. Public subnet CIDR should be `10.0.1.0/24`.
4. Create an Internet Gateway.
5. Associate a route table with the public subnet.
6. Configure internet access through the Internet Gateway.

**Expected Answer:**

File: `vpc.tf`

```hcl
provider "aws" {
  region = "us-east-1"
}

resource "aws_vpc" "main" {
  cidr_block = "10.0.0.0/16"

  tags = {
    Name = "DevOps-VPC"
  }
}

resource "aws_subnet" "public" {
  vpc_id                  = aws_vpc.main.id
  cidr_block              = "10.0.1.0/24"
  map_public_ip_on_launch = true

  tags = {
    Name = "Public-Subnet"
  }
}

resource "aws_internet_gateway" "igw" {
  vpc_id = aws_vpc.main.id

  tags = {
    Name = "DevOps-IGW"
  }
}

resource "aws_route_table" "public" {
  vpc_id = aws_vpc.main.id

  route {
    cidr_block = "0.0.0.0/0"
    gateway_id = aws_internet_gateway.igw.id
  }

  tags = {
    Name = "Public-Route-Table"
  }
}

resource "aws_route_table_association" "public" {
  subnet_id      = aws_subnet.public.id
  route_table_id = aws_route_table.public.id
}
```

**Execute:**

```bash
terraform init

terraform validate

terraform plan

terraform apply
```

**Expected Result:**

```text
VPC Created
Public Subnet Created
Internet Gateway Created
Route Table Created
Subnet Association Completed
```

**Follow-up Interview Questions:**

1. What is a VPC?
2. What is the difference between public and private subnets?
3. What is an Internet Gateway?
4. What is a NAT Gateway?
5. What is the purpose of a route table?

---

## Question 3: Create an S3 Bucket Using Terraform

**Interviewer Question:**

Write Terraform code to create an S3 bucket with the following requirements:

1. Bucket name should be unique.
2. Enable versioning.
3. Block public access.
4. Display the bucket name as output.

**Expected Answer:**

File: `s3.tf`

```hcl
provider "aws" {
  region = "us-east-1"
}

resource "random_id" "suffix" {
  byte_length = 4
}

resource "aws_s3_bucket" "demo" {
  bucket = "devops-interview-${random_id.suffix.hex}"

  tags = {
    Name = "DevOps-Interview-Bucket"
  }
}

resource "aws_s3_bucket_versioning" "versioning" {
  bucket = aws_s3_bucket.demo.id

  versioning_configuration {
    status = "Enabled"
  }
}

resource "aws_s3_bucket_public_access_block" "public_block" {
  bucket = aws_s3_bucket.demo.id

  block_public_acls       = true
  block_public_policy     = true
  ignore_public_acls      = true
  restrict_public_buckets = true
}

output "bucket_name" {
  value = aws_s3_bucket.demo.bucket
}
```

Add the random provider to the required providers block:

```hcl
terraform {
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 5.0"
    }

    random = {
      source  = "hashicorp/random"
      version = "~> 3.0"
    }
  }
}
```

**Execute:**

```bash
terraform init

terraform validate

terraform plan

terraform apply

terraform output bucket_name
```

**Follow-up Interview Questions:**

1. What is S3 bucket versioning?
2. What is the purpose of a bucket policy?
3. How do you enable encryption in S3?
4. What is the difference between S3 and EBS?

---

# 3. Docker – Dockerfile Coding

## Question 1: Create a Docker Image for a Node.js Application

**Interviewer Question:**

Write a basic Node.js application and Dockerfile with the following requirements:

1. Use Node.js as the base image.
2. Set the working directory to `/app`.
3. Copy application files.
4. Install dependencies.
5. Expose port `3000`.
6. Start the Node.js application.

**Expected Answer:**

Directory structure:

```text
node-app/
│
├── Dockerfile
├── package.json
└── app.js
```

File: `app.js`

```javascript
const http = require("http");

const server = http.createServer((req, res) => {
    res.writeHead(200, {
        "Content-Type": "text/plain"
    });

    res.end("Welcome to Node.js Docker Application!");
});

server.listen(3000, "0.0.0.0", () => {
    console.log("Server running on port 3000");
});
```

File: `package.json`

```json
{
  "name": "node-docker-app",
  "version": "1.0.0",
  "description": "Basic Node.js Docker application",
  "main": "app.js",
  "scripts": {
    "start": "node app.js"
  }
}
```

File: `Dockerfile`

```dockerfile
FROM node:22-alpine

WORKDIR /app

COPY package.json .

RUN npm install

COPY . .

EXPOSE 3000

CMD ["npm", "start"]
```

**Build Image:**

```bash
docker build -t node-app .
```

**Run Container:**

```bash
docker run -d \
  --name node-container \
  -p 3000:3000 \
  node-app
```

**Verify:**

```bash
docker ps

curl http://localhost:3000
```

**Expected Output:**

```text
Welcome to Node.js Docker Application!
```

**Follow-up Interview Questions:**

1. What is the difference between CMD and ENTRYPOINT?
2. What is the purpose of WORKDIR?
3. What is the difference between COPY and ADD?
4. What is the purpose of EXPOSE?
5. How do you reduce Docker image size?

---

## Question 2: Create a Docker Image for a Python Application

**Interviewer Question:**

Write a basic Python application and Dockerfile with the following requirements:

1. Use Python as the base image.
2. Set the working directory to `/app`.
3. Copy the application file.
4. Expose port `5000`.
5. Run the Python application inside the container.

**Expected Answer:**

Directory structure:

```text
python-app/
│
├── Dockerfile
└── app.py
```

File: `app.py`

```python
from http.server import BaseHTTPRequestHandler, HTTPServer

class MyHandler(BaseHTTPRequestHandler):

    def do_GET(self):
        self.send_response(200)
        self.send_header("Content-type", "text/plain")
        self.end_headers()

        self.wfile.write(
            b"Welcome to Python Docker Application!"
        )

server = HTTPServer(("0.0.0.0", 5000), MyHandler)

print("Python server running on port 5000")

server.serve_forever()
```

File: `Dockerfile`

```dockerfile
FROM python:3.12-slim

WORKDIR /app

COPY app.py .

EXPOSE 5000

CMD ["python", "app.py"]
```

**Build Image:**

```bash
docker build -t python-app .
```

**Run Container:**

```bash
docker run -d \
  --name python-container \
  -p 5000:5000 \
  python-app
```

**Verify:**

```bash
docker ps

curl http://localhost:5000
```

**Expected Output:**

```text
Welcome to Python Docker Application!
```

**Follow-up Interview Questions:**

1. What is the difference between an image and a container?
2. What is a Dockerfile?
3. What is a Docker volume?
4. What is the difference between COPY and ADD?
5. How do you check container logs?

```bash
docker logs python-container
```

---

# 4. Jenkins – Pipeline Coding

## Question 1: Write a Basic Jenkins Declarative Pipeline

**Interviewer Question:**

Write a Jenkins Declarative Pipeline with three stages:

1. Build
2. Test
3. Deploy

Use simple shell commands or echo statements to demonstrate each stage.

**Expected Answer:**

File: `Jenkinsfile`

```groovy
pipeline {

    agent any

    stages {

        stage('Build') {
            steps {
                echo 'Building Application'

                sh 'echo Build Completed'
            }
        }

        stage('Test') {
            steps {
                echo 'Testing Application'

                sh 'echo Test Completed'
            }
        }

        stage('Deploy') {
            steps {
                echo 'Deploying Application'

                sh 'echo Deployment Completed'
            }
        }
    }

    post {

        success {
            echo 'Pipeline Executed Successfully'
        }

        failure {
            echo 'Pipeline Failed'
        }
    }
}
```

**Expected Console Output:**

```text
[Pipeline] Start

[Stage: Build]
Building Application
Build Completed

[Stage: Test]
Testing Application
Test Completed

[Stage: Deploy]
Deploying Application
Deployment Completed

Pipeline Executed Successfully

Finished: SUCCESS
```

**Follow-up Interview Questions:**

1. What is a Jenkinsfile?
2. What is the difference between Declarative and Scripted Pipeline?
3. What is the purpose of `agent any`?
4. What is the purpose of the `post` block?
5. What happens if the Build stage fails?

---

# 5. GitHub Actions – Workflow Coding

## Question 1: Write a Basic GitHub Actions Workflow

**Interviewer Question:**

Write a GitHub Actions workflow with the following requirements:

1. Trigger the workflow whenever code is pushed to the `main` branch.
2. Use an Ubuntu runner.
3. Create three steps:
   - Build
   - Test
   - Deploy
4. Display a message after each stage.

**Expected Answer:**

File: `.github/workflows/ci.yml`

```yaml
name: DevOps CI Pipeline

on:
  push:
    branches:
      - main

jobs:

  build-test-deploy:

    runs-on: ubuntu-latest

    steps:

      - name: Checkout Code
        uses: actions/checkout@v4

      - name: Build
        run: |
          echo "Building Application"
          echo "Build Completed"

      - name: Test
        run: |
          echo "Testing Application"
          echo "Test Completed"

      - name: Deploy
        run: |
          echo "Deploying Application"
          echo "Deployment Completed"
```

**Expected Workflow Execution:**

```text
Workflow Triggered

Checkout Code - Success

Build - Success

Test - Success

Deploy - Success

Workflow Completed Successfully
```

**Follow-up Interview Questions:**

1. What is GitHub Actions?
2. What is a workflow?
3. What is a job?
4. What is a step?
5. What is the difference between `push` and `pull_request`?
6. How do you store secrets in GitHub Actions?

---

# 6. Final Interview Practice – Answerable Playbook

Try writing the following code without looking at the solutions.

| No. | Interview Question | Expected Time |
|---|---|---:|
| 1 | Write a Kubernetes Pod manifest using Nginx. | 5 min |
| 2 | Write a Kubernetes Deployment with 3 replicas. | 7 min |
| 3 | Create an EC2 instance using Terraform. | 10 min |
| 4 | Create a VPC with a public subnet using Terraform. | 10 min |
| 5 | Create an S3 bucket using Terraform. | 7 min |
| 6 | Write a Node.js Dockerfile. | 7 min |
| 7 | Write a Python Dockerfile. | 7 min |
| 8 | Write a Jenkins Build-Test-Deploy pipeline. | 7 min |
| 9 | Write a GitHub Actions Build-Test-Deploy workflow. | 7 min |

**Total Practice Time: 67 Minutes**

## Quick Revision – What Should You Remember?

| Technology | Important syntax to remember |
|---|---|
| Kubernetes | `apiVersion`, `kind`, `metadata`, `spec`, `containers` |
| Terraform | `provider`, `resource`, `data`, `variable`, `output` |
| Docker | `FROM`, `WORKDIR`, `COPY`, `RUN`, `EXPOSE`, `CMD` |
| Jenkins | `pipeline`, `agent`, `stages`, `stage`, `steps`, `post` |
| GitHub Actions | `name`, `on`, `jobs`, `runs-on`, `steps`, `run` |

## Interview Preparation Tip

Don't just memorize the code.

Practice writing every example from scratch, explain each important line, and understand how to validate the result.

**A DevOps Engineer should be able to write the code, execute it, verify the output, and troubleshoot failures.**

---

**End of DevOps Interview Coding Practice README**
