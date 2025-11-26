# Docker Monitoring Stack 🚀

A complete monitoring setup using **Prometheus, Grafana, and cAdvisor** deployed with **Docker Compose** and automated using **Ansible**.

## 📌 Project Overview
This project deploys a real-time monitoring stack on an AWS EC2 instance to collect and visualize container and system metrics.

## 🛠️ Technologies Used
- Docker
- Docker Compose
- Prometheus
- Grafana
- cAdvisor
- Ansible
- AWS EC2 (Ubuntu)

## 📁 Project Structure
docker-monitoring-stack/
├── docker-compose.yml
├── prometheus.yml
├── install-docker.sh
├── setup-monitoring.yml
├── inventory
├── dashboards/
├── grafana/
└── README.md

2. Install Docker

```
chmod +x install-docker.sh
./install-docker.sh
```

3. Deploy using Docker Compose

```
docker-compose up -d
```

4. Access the Services

Service	URL

Prometheus	
```
http://<EC2-IP>:9090
```

Grafana	
```
http://<EC2-IP>:3000
```

- Login to Grafana:

```
Username: admin
Password: admin
```

## 📷 Screenshot

✅ Assignment Requirements Covered

Docker and Docker Compose installation

Prometheus configured to scrape cAdvisor

Grafana dashboards auto-provisioned

Metrics verification via UI

## 📌 Author

Jay Parmar

