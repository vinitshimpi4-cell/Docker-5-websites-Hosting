# docker-5-websites 🐳
**Cloud Messenger** · #cloudmessanger · *Learn • Build • Deploy • Grow*

## 1. Overview
An interactive 10-step visualization showing how five websites run on ONE AWS EC2 instance using Docker + NGINX (no Docker Compose, no Kubernetes).

## 2. Architecture
Browser → Security Group (ports 8081-8085) → EC2 host port → Docker container (port 80, NGINX) → index.html.
Story: EC2 = shopping complex · Docker = shops · Image = blueprint · Container = running shop · NGINX = web server · Port mapping = entrance numbers · Dockerfile = build instructions · Security Group = main gate.

## 3. Websites (original demo content)
| Website | Container | Host port | Container port |
|---|---|---:|---:|
| Swiggy-style food delivery | swiggy | 8081 | 80 |
| Uber-style cab booking | uber | 8082 | 80 |
| SonyLIV-style streaming | sonyliv | 8083 | 80 |
| Apple TV-style streaming | appletv | 8084 | 80 |
| Netflix-style streaming | netflix | 8085 | 80 |

## 4. Directory structure
```
docker-5-websites/
├── index.html  ├── css/style.css  ├── js/app.js
├── websites/{swiggy,uber,sonyliv,appletv,netflix}/{index.html,Dockerfile}
├── .nojekyll  ├── LICENSE  └── README.md
```

## 5. EC2 setup
Launch an Amazon Linux EC2 instance, then `ssh -i key.pem ec2-user@EC2-PUBLIC-IP`.

## 6. Install Docker
```
sudo yum update -y
sudo yum install docker -y
sudo systemctl start docker
sudo systemctl enable docker
sudo usermod -aG docker ec2-user   # re-login afterwards, or prefix docker with sudo
docker --version
docker pull nginx && docker images
```

## 7. Create the websites
Copy this project's `websites/` folder to the EC2 instance (`scp -i key.pem -r websites ec2-user@EC2-PUBLIC-IP:~`) or create it by hand:
```
mkdir websites && cd websites
mkdir swiggy uber sonyliv appletv netflix
```

## 8. Dockerfile explained
```
FROM nginx:latest                                   # start from the NGINX image
COPY index.html /usr/share/nginx/html/index.html    # put our page in NGINX's web root
EXPOSE 80                                           # container listens on port 80
```

## 9. Build images
```
docker build -t swiggy ./swiggy
docker build -t uber ./uber
docker build -t sonyliv ./sonyliv
docker build -t appletv ./appletv
docker build -t netflix ./netflix
docker images
```

## 10. Run containers
```
docker run -d --name swiggy -p 8081:80 swiggy
docker run -d --name uber -p 8082:80 uber
docker run -d --name sonyliv -p 8083:80 sonyliv
docker run -d --name appletv -p 8084:80 appletv
docker run -d --name netflix -p 8085:80 netflix
docker ps
```

## 11. Port mapping
`-p HOST:CONTAINER`. Every container uses port 80 inside; the EC2 host needs a unique port per site (8081-8085), and Docker forwards traffic.

## 12. Security Group
Inbound rules, type Custom TCP: 8081 Swiggy, 8082 Uber, 8083 SonyLIV, 8084 Apple TV, 8085 Netflix. Set Source to a trusted IP (e.g. My IP) wherever practical; avoid 0.0.0.0/0 for anything private.

## 13. Access URLs
`http://EC2-PUBLIC-IP:8081` … `:8085`

## 14. Troubleshooting
| Problem | Fix |
|---|---|
| Docker service not running (`Cannot connect to the Docker daemon`) | `sudo systemctl start docker` |
| Image build failure | Run from `websites/`; check `index.html` and `Dockerfile` exist in the folder |
| Container name already in use | `docker rm -f swiggy`, run again |
| Port already allocated | `docker ps`, `sudo ss -tlnp \| grep 8081`; remove the old container or pick another port |
| Container exited | `docker ps -a`, `docker logs NAME`, `docker start NAME` |
| Website not loading | `curl localhost:8081` on EC2; if that works, check the Security Group |
| Security Group blocking | Add inbound TCP 8081-8085; browser timeouts are the sign |

## 15. Run locally
Open `index.html` in a browser, or `python3 -m http.server 8000` and visit http://localhost:8000. Each site also opens directly from `websites/<name>/index.html`.

## 16. GitHub Pages
1. Push this folder to a GitHub repository.
2. Settings → Pages → Source: *Deploy from a branch* → `main` / root.
3. Open `https://<user>.github.io/docker-5-websites/`.

License: MIT
