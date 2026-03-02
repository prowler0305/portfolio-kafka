# Kafka + ZooKeeper Local Setup

This is a step-by-step guide for setting up Docker, ZooKeeper, and Kafka on a local WSL2 Ubuntu environment using Docker containers. It also includes essential Kafka CLI commands to interact with topics.

---

## Install Docker on WSL2 Ubuntu

1. Update your package list:
```bash
sudo apt update
sudo apt upgrade -y
```
2. Install Pre-Requisies:
```bash
sudo apt install -y \
    apt-transport-https \
    ca-certificates \
    curl \
    software-properties-common
```
3. Add Docker's Official GPG Key:
```bash
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /usr/share/keyrings/docker-archive-keyring.gpg
```
4. Add Docker Repository:
```bash
echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/docker-archive-keyring.gpg] https://download.docker.com/linux/ubuntu \
  $(lsb_release -cs) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
```
5. Install Docker Engine:
```bash
sudo apt update
sudo apt install -y docker-ce docker-ce-cli containerd.io
```
6. Verify Docker installation:
```bash
docker --version
docker info
```
7. Add user to the Docker group (optional)
** Only if wanting to run docker without the need for sudo **
```bash
sudo usermod -aG docker $USER
newgrp docker
```
