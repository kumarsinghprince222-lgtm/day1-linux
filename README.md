# Day 1: Linux Fundamentals Task Log - Azure Cloud VM Setup

## Executed Configuration Commands

1. **Created the non-root user and granted sudo access:**
```bash
sudo adduser devops-agent
sudo usermod -aG sudo devops-agent
sudo apt install software-properties-common -y
sudo add-apt-repository ppa:deadsnakes/ppa -y
sudo apt update && sudo apt install python3.11 python3.11-venv python3-pip -y
sudo mkdir -p /opt/connectors /opt/app
sudo chown -R devops-agent:devops-agent /opt/connectors /opt/app
id devops-agent
ls -la /opt
```
