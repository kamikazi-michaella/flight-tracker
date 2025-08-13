[![Watch the video](https://cdn.loom.com/sessions/thumbnails/19fe272fb50f4bd988741d55381666b8-with-play.gif)](https://www.loom.com/share/19fe272fb50f4bd988741d55381666b8)

🛫 Flight Tracker Lab Setup

This project uses Docker Compose to deploy a lightweight lab environment consisting of two web servers and a load balancer on a custom bridge network.
📦 Stack Overview

The setup includes the following services:
Service	Image	IP Address	Exposed Ports	Description
web-01	michaella2024/flight-tracker:web01-latest	172.20.0.11	2211:22, 8080:80	Web server 1 (Nginx)
web-02	michaella2024/flight-tracker:web02-latest	172.20.0.12	2212:22, 8081:80	Web server 2 (Nginx)
lb-01	michaella2024/flight-tracker:lb01-latest	172.20.0.10	2210:22, 8082:80	Load balancer (HAProxy)

All containers communicate over a custom bridge network called lablan with a fixed subnet: 172.20.0.0/24.
🚀 Getting Started
1. Prerequisites

Ensure you have the following installed:

    Docker

    Docker Compose

2. Clone the Repository

git clone https://github.com/kamikazi-michaella/flight-tracker.git
cd Docker

3. Start the Environment

Run the following command to bring up the containers:

docker-compose up -d

This will:

    Create the lablan network with static IPs

    Start all three services

    Keep nginx and haproxy running in the foreground

🔍 Accessing Services
Service	URL	Description
Web-01	http://localhost:8080	Access web server 1
Web-02	http://localhost:8081	Access web server 2
Load Balancer	http://localhost:8082	Access the load balancer frontend

You can also SSH into the containers using the mapped ports:

ssh root@localhost -p 2211  # web-01
ssh root@localhost -p 2212  # web-02
ssh root@localhost -p 2210  # lb-01

🛑 Stopping the Environment

To stop and remove all containers:

docker-compose down

🛠️ Customization

    HAProxy Configuration is located in /etc/haproxy/haproxy.cfg inside the lb-01 container.

    Modify the port mappings or IP addresses in the docker-compose.yml if needed.

📁 File Structure

.
├── docker-compose.yml
└── README.md

📚 References

    HAProxy Documentation

    Nginx Documentation

    Docker Networking
