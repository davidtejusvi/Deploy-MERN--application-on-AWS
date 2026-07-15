# Deploy-MERN--application-on-AWS
Deploy-MERN -application on AWS
# Architecture

```
Developer
    |
    v
GitHub Repository
    |
    v
GitHub Actions
    |
    +--> Build Docker Image
    |
    +--> Push Image to DockerHub
    |
    v
Self-Hosted Runner (EC2)
    |
    +--> Pull Latest Docker Image
    +--> Stop Old Container
    +--> Run New Container
    |
    v
AWS EC2
    |
    +--> Node.js Backend
    +--> React Frontend
    |
    v
Nginx Reverse Proxy
    |
    v
SSL (Let's Encrypt)
    |
    v
HTTPS Domain
```

---
# Phase 1: Create AWS EC2

### Launch Instance
- AMI: Ubuntu 22.04
- Instance Type: t2.micro
- Storage: 20 GB
- Security Group:

|Port|Purpose|
|---|---|
|22|SSH|
|80|HTTP|
|443|HTTPS|
|3000|React (optional)|
|5000|Node API (optional)|

---
# Phase 2: Connect EC2

```
ssh -i mykey.pem ubuntu@<public-ip>
```

---
# Phase 3: Install Docker

```
sudo apt-get update

sudo apt-get install docker.io -y

sudo systemctl start docker

sudo systemctl enable docker

sudo chmod 666 /var/run/docker.sock

docker --version
```

Verify:

```
docker ps
```

---

# Phase 4: Create Self Hosted Runner

EC2:

```
mkdir actions-runnercd actions-runner
```

Download Runner:

```
curl -o actions-runner-linux-x64.tar.gz -L \
https://github.com/actions/runner/releases/latest/download/actions-runner-linux-x64.tar.gz
```

Extract:

```
tar xzf actions-runner-linux-x64.tar.gz
```

Configure:

```
./config.sh
```

GitHub:

```
Repository → Settings → Actions → Runners → New Self Hosted Runner
```

Copy URL and token.

```
./config.sh \--url https://github.com/<owner>/<repo> \--token <token>
```

Start:

```
./run.sh
```

---

# Phase 5: Configure Runner as Service

```
sudo ./svc.sh installsudo ./svc.sh start
```

Check:

```
sudo ./svc.sh status
```

---

# Phase 6: MongoDB Atlas

Create:

- Cluster
- Database User
- Password

Allow Access:

```
0.0.0.0/0
```

Get:

```
mongodb+srv://user:password@cluster.mongodb.net/dbname
```

---

# Phase 7: GitHub Secrets

Repository →

```
Settings → Secrets and Variables → Actions
```

Add:

```
MONGO_URIMONGO_PASSWORDDOCKER_USERNAMEDOCKER_PASSWORD
```

---

# Phase 8: DockerHub Setup

Create repositories:

```
myapp-backendmyapp-frontend
```

Generate DockerHub credentials.

Store in GitHub Secrets.

---

# Phase 9: Backend Dockerfile

```
FROM node:20

WORKDIR /app

COPY package*.json ./

RUN npm install

COPY . .

EXPOSE 5000

CMD ["npm","start"]
```

---

# Phase 10: Backend GitHub Actions

```
name: Deploy Backend

on:
  push:
    branches:
      - main

jobs:

  build:
    runs-on: ubuntu-latest

    steps:

    - uses: actions/checkout@v4

    - name: Docker Login
      run: |
        docker login \
        -u ${{ secrets.DOCKER_USERNAME }} \
        -p ${{ secrets.DOCKER_PASSWORD }}

    - name: Build Image
      run: |
        docker build \
        -t username/backend .

    - name: Push Image
      run: |
        docker push username/backend:latest

  deploy:

    needs: build

    runs-on: self-hosted

    steps:

    - name: Pull Image
      run: docker pull username/backend:latest

    - name: Remove Old Container
      run: docker rm -f backend || true

    - name: Run Container
      run: |
        docker run -d \
        -p 5000:5000 \
        --name backend \
        username/backend:latest
```

---

# Phase 11: Verify Backend

Browser:

```
http://EC2-IP:5000
```

Test:

```
curl http://localhost:5000
```

---

# Phase 12: React Dockerfile

```
FROM node:20 AS build

WORKDIR /app

COPY package*.json ./

RUN npm install

COPY . .

RUN npm run build

FROM nginx

COPY --from=build /app/dist /usr/share/nginx/html

EXPOSE 80

CMD ["nginx","-g","daemon off;"]
```

---

# Phase 13: React GitHub Actions

Same flow:

```
Checkout
Build Docker Image
Push to DockerHub
Self Hosted Runner
Pull Latest Image
Delete Old Container
Run Container
```

Container:

```
docker run -d \
-p 3000:80 \
--name frontend \
username/frontend:latest
```

---

# Phase 14: Domain Configuration

At domain provider:

```
A Record
```

Point:

```
yourdomain.com      ↓EC2 Public IP
```

Wait for DNS propagation.

---

# Phase 15: Install Nginx

```
sudo apt update

sudo apt install nginx -y

sudo systemctl enable nginx

sudo systemctl start nginx
```

---

# Phase 16: Nginx Reverse Proxy

```
sudo nano /etc/nginx/sites-available/default
```

Example:

```
server {

    server_name yourdomain.com;

    location / {

        proxy_pass http://localhost:3000;
    }

    location /api {

        proxy_pass http://localhost:5000;
    }
}
```

Test:

```
sudo nginx -t
```

Reload:

```
sudo systemctl reload nginx
```

---

# Phase 17: SSL Setup

Install:

```
sudo apt install certbot python3-certbot-nginx -y
```

Generate SSL:

```
sudo certbot --nginx
```

Choose:

```
yourdomain.com
```

Certbot automatically updates Nginx.

---

# Phase 18: Verify HTTPS

```
https://yourdomain.com
```

Check:

```
curl -I https://yourdomain.com
```

Should return:

```
HTTP/2 200
```

---

# Interview Questions

### Why Self Hosted Runner?

- Deploy directly to EC2
- Full control
- Faster deployment

### Why Docker?

- Consistent environments
- Easy rollback
- Portability

### Why DockerHub?

- Central image registry

### Why Nginx?

- Reverse proxy
- Load balancing
- SSL termination

### Why Certbot?

- Free SSL certificates
- Automatic renewal

### Complete CI/CD Flow

```
Developer Pushes Code
      ↓
GitHub Actions Trigger
      ↓
Build Docker Image
      ↓
Push Image To DockerHub
      ↓
EC2 Self Hosted Runner
      ↓
Pull Latest Image
      ↓
Replace Container
      ↓
Nginx
      ↓
HTTPS Website
```
