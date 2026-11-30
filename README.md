
# 🐳 Docker – 5 Websites Hosting on One AWS EC2 Instance

**Cloud Messenger** · #cloudmessanger · *Learn • Build • Deploy • Grow*

## 🚀 Project Overview

This project demonstrates how I hosted five different website demo applications on a **single AWS EC2 instance** using Docker and NGINX.

Instead of using five separate servers, I used Docker containers to run multiple websites independently on one EC2 instance.

The project helped me gain practical experience in Linux server administration, Docker containerization, NGINX, port mapping, and AWS networking.

## 🌐 Websites Hosted

| Website | Container Name | Host Port | Container Port |
|---|---|---:|---:|
| Apple TV | appletv | 8081 | 80 |
| Blinkit | blinkit | 8082 | 80 |
| Myntra | myntra | 8083 | 80 |
| SonyLIV | sonyliv | 8084 | 80 |
| Zomato | zomato | 8085 | 80 |

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| AWS EC2 | Cloud server |
| Docker | Containerization |
| NGINX | Web server |
| Linux | Server administration |
| HTML & CSS | Website content |
| Git & GitHub | Source code management |

## 🏗️ Project Architecture

**Request Flow:**

Browser → AWS Security Group → EC2 Instance → Docker Port Mapping → Docker Container → NGINX → Website

### Understanding the Architecture

- **EC2:** Cloud server where all containers run.
- **Docker:** Runs each website in an isolated container.
- **Docker Image:** Blueprint used to create containers.
- **Container:** Running instance of a Docker image.
- **NGINX:** Serves the website content.
- **Port Mapping:** Connects different EC2 host ports to container port 80.
- **Security Group:** Controls incoming network traffic.

## 🔌 Port Mapping

Each website uses a unique host port between 8081 and 8085.

| Website | Host Port | Container Port |
|---|---:|---:|
| Apple TV | 8081 | 80 |
| Blinkit | 8082 | 80 |
| Myntra | 8083 | 80 |
| SonyLIV | 8084 | 80 |
| Zomato | 8085 | 80 |

Docker port mapping follows this format:

```bash
-p HOST_PORT:CONTAINER_PORT
```

All five containers can use port 80 internally because each container has its own isolated network environment.

## 📂 Repository Structure

```text
Docker-5-websites-Hosting/
│
├── Documentation/
│   └── Deploying 5 Websites on a Single AWS EC2 Instance Using Docker and NGINX - n.pdf
│
├── Websites-Code/
│   ├── Apple-TV-code.txt
│   ├── Blinkit-code.txt
│   ├── Myntra-code.txt
│   ├── SonyLIV-code.txt
│   └── Zomato-code.txt
│
├── websites/
│   ├── appletv/
│   │   ├── Dockerfile
│   │   └── index.html
│   ├── blinkit/
│   │   ├── Dockerfile
│   │   └── index.html
│   ├── myntra/
│   │   ├── Dockerfile
│   │   └── index.html
│   ├── sonyliv/
│   │   ├── Dockerfile
│   │   └── index.html
│   └── zomato/
│       ├── Dockerfile
│       └── index.html
│
├── css/
├── js/
├── index.html
├── README.md
└── LICENSE
```

## 📘 Implementation Documentation

The complete implementation process is available in the Documentation folder.

**Documentation covers:**

- AWS EC2 setup
- Docker installation
- NGINX configuration
- Docker image creation
- Container deployment
- Port mapping
- Security Group configuration
- Website access and troubleshooting

📄 **[Explore Implementation Documentation](<Documentation/Deploying 5 Websites on a Single AWS EC2 Instance Using Docker and NGINX - n.pdf>)**

## 💻 Website Source Code

The source code for all five website demonstrations is available in the `Websites-Code` folder.

- Apple TV
- Blinkit
- Myntra
- SonyLIV
- Zomato

📁 **[Explore Website Source Code](Websites-Code/)**

## 🐳 Dockerfile

Each website has its own Dockerfile.

Example:

```dockerfile
FROM nginx:latest

COPY index.html /usr/share/nginx/html/index.html

EXPOSE 80

CMD ["nginx", "-g", "daemon off;"]
```

### Dockerfile Explanation

| Instruction | Purpose |
|---|---|
| FROM | Uses the NGINX base image |
| COPY | Copies website HTML into the NGINX web directory |
| EXPOSE | Documents the container listening port |
| CMD | Starts NGINX in the foreground |

## ⚙️ Docker Commands Used

### Build Docker Images

```bash
docker build -t appletv ./websites/appletv
docker build -t blinkit ./websites/blinkit
docker build -t myntra ./websites/myntra
docker build -t sonyliv ./websites/sonyliv
docker build -t zomato ./websites/zomato
```

### Check Docker Images

```bash
docker images
```

### Run Docker Containers

```bash
docker run -d --name appletv -p 8081:80 appletv
docker run -d --name blinkit -p 8082:80 blinkit
docker run -d --name myntra -p 8083:80 myntra
docker run -d --name sonyliv -p 8084:80 sonyliv
docker run -d --name zomato -p 8085:80 zomato
```

### Verify Running Containers

```bash
docker ps
```

*These commands document the deployment configuration used in the project.*

## 🔐 AWS Security Group Configuration

The EC2 Security Group was configured to allow website traffic through the required TCP ports.

| Protocol | Port | Purpose |
|---|---:|---|
| TCP | 8081 | Apple TV |
| TCP | 8082 | Blinkit |
| TCP | 8083 | Myntra |
| TCP | 8084 | SonyLIV |
| TCP | 8085 | Zomato |

## 🌍 Website Access

While the EC2 instance was running, the websites could be accessed using:

```text
http://EC2-PUBLIC-IP:8081
http://EC2-PUBLIC-IP:8082
http://EC2-PUBLIC-IP:8083
http://EC2-PUBLIC-IP:8084
http://EC2-PUBLIC-IP:8085
```

**Note:** The EC2 instance used for this hands-on project has since been terminated. These URLs show the access pattern and are not currently live.

## 🧠 Key Learnings

Through this project, I gained practical experience in:

- Launching and managing AWS EC2 instances.
- Installing and configuring Docker on Linux.
- Creating Docker images using Dockerfiles.
- Running multiple independent containers on one EC2 instance.
- Understanding Docker port mapping.
- Using NGINX to serve static websites.
- Configuring AWS Security Groups.
- Managing project files using Git and GitHub.
- Understanding how containerization helps optimize server resources.

## 🎯 Project Outcome

Successfully demonstrated how five different website applications can be hosted independently on a single AWS EC2 instance using Docker and NGINX.

This project strengthened my understanding of cloud infrastructure, Linux, containerization, and practical DevOps workflows.

## 👨‍💻 Project Credits

**Created by:** Vinit M. Shimpi

**Project Brand:** Cloud Messenger

- GitHub: [vinitshimpi4-cell](https://github.com/vinitshimpi4-cell)
- LinkedIn: [Vinit Shimpi](https://www.linkedin.com/in/vinit-shimpi-7a432b436/)

**#BuildWithVinit #CloudMessenger #AWS #Docker #NGINX #Linux #DevOps #CloudComputing**

---

⭐ If you find this project useful, feel free to explore the repository!
