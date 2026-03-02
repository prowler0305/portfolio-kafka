# Kafka + ZooKeeper Local Setup

This is a step-by-step guide for setting up Kafka on a local WSL2 Ubuntu environment using Docker containers one using a legacy separate container of Zookeeper and the other with latest KRaft mode. It also includes essential Kafka CLI commands to interact with topics.

---

[Install Docker](#install-docker-on-wsl2-ubuntu)

---

## Kafka with Zookeeper

[Create Docker Network](#create-a-docker-network)

[Create and Start Zookeeper](#start-zookeeper-container)

[Create and Start Kafka Broker](#start-kafka-broker)

---

## Kafka with KRaft

[Create KRaft Kafka Broker docker Network](#create-kraft-docker-network)
[Generate KRaft Cluster ID](#generate-kraft-cluster-id)
[Start Kafka in KRaft Mode](#start-kafka-in-kraft-mode-auto-formatting-enabled)

---

# CLI Commands
[Access Command Shell](#access-kafka-container-shell)

[Create Topic](#create-topic)

[List Topic](#list-topic)

[Describe Topic](#describe-topic)

[Produce Messages](#produce-messages)

[Consume Messages](#consume-messages-from-beginning)

[Produce/Consume from Specific Partition](#produceconsume-from-specific-partition)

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

# Kafka with Zookeeper

## Create a Docker Network
Create a custom Docker network for Kafka and Zookeeper containers:
```bash
docker network create kafka-network
```

## Start Zookeeper Container

1. Pull the Confluent zookeeper image (optional if not already downloaded and exists in image repo)
```bash
docker pull confluentinc/cp-zookeeper:7.5.0
```

2. Start Zookeeper container (Confluent Image)
```bash
docker run -d --name zookeeper --network kafka-net -e ZOO_MY_ID=1 -e ZOO_PORT=2181 zookeeper:3.8
```
2a. Verify it's Running
```bash
docker ps
docker logs zookeeper --tail 20
```

## Start Kafka Broker

1. Pull the confluent kafka image (optional if not already downloaded and exists in image repo)
```bash
docker pull confluentinc/cp-kafka:7.5.0
```

2. Start Kafka
```bash
docker run -d --name kafka --network kafka-net -p 9092:9092 -e KAFKA_BROKER_ID=1 \
  -e KAFKA_ZOOKEEPER_CONNECT=zookeeper:2181 \
  -e KAFKA_LISTENERS= PLAINTEXT://0.0.0.0:9092 \
  -e KAFKA_ADVERTISED_LISTENERS=PLAINTEXT://localhost:9092 \
  -e KAFKA_OFFSETS_TOPIC_REPLICATION_FACTOR=1 \
  confluent/cp-kafka:7.5.0
```

3. Verify Broker Started
```bash
docker ps
docker logs kafka --tail 30
```
Expected log patterns:
* Controller started
* Connected to Zookeeper
* Automatic leader election messages
---
# Kafka with KRaft

### Create KRaft Docker Network
```bash
docker network create kafka-kraft-net
```

### Pull Kafka Image
Can use the same `dcoker pull` for [kafka in the zookeeper instructions](#start-kafka-broker)

### Generate KRaft Cluster ID
Kafka in KRaft mode requires a cluster ID before formatting storage. The UUID is tied to the internal metadata log
(stored in KAFKA_LOGS_DIRS) which identifies the cluster even if the broker is restarted. If that log directory
is deleted and the Kafka broker restarted without a `CLUSTER_ID` to do formatting with it will fail.
```bash
docker run --rm confluentinc/cp-kafka:7.5.0 kafka-storage random-uuid
```
**It will output a UUID which is needed for the next step so copy that value**

### Start Kafka in KRaft Mode (Auto-Formatting Enabled)
This deploys Kafka in KRaft mode with no zookeeper required using internal metadata in a Raft quorum. Its a single node but
conceptually is extendable to a multi-node cluster.
```bash
docker run -d \
  --name kafka-kraft \
  --network kafka-kraft-net \
  -p 9092:9092 \
  -e KAFKA_PROCESS_ROLES=broker,controller \
  -e KAFKA_NODE_ID=1 \
  -e KAFKA_CONTROLLER_QUORUM_VOTERS=1@kafka-kraft:9093 \
  -e KAFKA_LISTENERS=PLAINTEXT://0.0.0.0:9092,CONTROLLER://0.0.0.0:9093 \
  -e KAFKA_ADVERTISED_LISTENERS=PLAINTEXT://localhost:9092 \
  -e KAFKA_LISTENER_SECURITY_PROTOCOL_MAP=CONTROLLER:PLAINTEXT,PLAINTEXT:PLAINTEXT \
  -e KAFKA_CONTROLLER_LISTENER_NAMES=CONTROLLER \
  -e KAFKA_LOG_DIRS=/var/lib/kafka/data \
  -e CLUSTER_ID=<YOUR_CLUSTER_ID> \
  -e KAFKA_OFFSETS_TOPIC_REPLICATION_FACTOR=1 \
  confluentinc/cp-kafka:7.5.0
```

### Verify Kafka Started Correctly
Check logs `docker logs kafka-kraft --tail 50`

Should see:
* Controller started
* Kafka Server started
* No Zookeeper connection attempts
* No repeated failures



# Common Kafka CLI Commands
**Note: commands executed with either `docker exec -it` or via shell inside kafka container**

## Access Kafka Container Shell
```bash
docker exec -it kafka bash
```

### Create Topic
```bash
kafka-topics --create --topic <topic_name> --boostrap-server localhost:9092 --partitions 3 --replication-factor 1
```

### List Topic
```bash
kafka-topics --list --bootstrap-server localhost:9092
```

### Describe Topic
```bash
kafka-topics --describe --topic <topic_name> --bootstrap-server localhost:9092
```

### Produce Messages
```bash
kafka-console-producer --topic <topic_name> --bootstrap-server localhost:9092
```
This will give a stdin prompt, type your messages and press Enter.
Press `Ctrl + C` to exit.

### Consume Messages (From Beginning)
```bash
kafka-console-consumer --topic <topic_name> --from-beginning --bootstrap-server localhost:9092
```
Press `Ctrl + C` to exit.

### Produce/Consume from Specific Partition

#### Produce to partition 0
```bash
kafka-console-producer --topic <topic_name> --bootstrap-server localhost:9092 --partition 0
```

#### Consume from partition 0
```bash
kafka-console-consumer --topic <topic_name> --bootstrap-server localhost:9092 --partition 0 --from-beginning
```
