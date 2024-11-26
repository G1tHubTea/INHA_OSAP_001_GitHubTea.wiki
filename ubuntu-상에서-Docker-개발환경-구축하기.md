<aside>

# 💖 Docker 개발환경 구축

</aside>

## Docker Desktop 설치

[[Docker Desktop: The #1 Containerization Tool for Developers | Docker](https://www.docker.com/products/docker-desktop/)](https://www.docker.com/products/docker-desktop/)

## ubuntu 환경에 docker 설치

### **1. apt 패키지 업데이트**

```bash
sudo apt update -y
```

### **2. Docker 설치 전 필수 패키지 설치**

```bash
sudo apt install -y apt-transport-https ca-certificates curl software-properties-common
```

### 3. **Docker 설치**

```bash
sudo apt install -y docker-ce docker-ce-cli containerd.io
```

### 4. (WSL의 경우) Docker Deamon 실행하기

```bash
sudo apt-get install cgroupfs-mount
sudo cgroupfs-mount
sudo service docker start
```