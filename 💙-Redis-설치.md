window에는 redis가 지원되지 않는다.

따라서 wsl을 활용하여 다운 받을 수 있다.

먼저 wsl을 실행해준다.

```bash
curl -fsSL https://packages.redis.io/gpg | sudo gpg --dearmor -o /usr/share/keyrings/redis-archive-keyring.gpg

echo "deb [signed-by=/usr/share/keyrings/redis-archive-keyring.gpg] https://packages.redis.io/deb $(lsb_release -cs) main" | sudo tee /etc/apt/sources.list.d/redis.list

sudo apt-get update
sudo apt-get install redis
```

[윈도우 Redis 설치](https://velog.io/@jinyngg/Redis-%EC%9C%88%EB%8F%84%EC%9A%B0-Redis-%EC%84%A4%EC%B9%98)

# 도커 이미지로 설치

[[docker] docker-compose로 Redis 컨테이너 실행하기](https://bskyvision.com/entry/docker-docker-compose로-Redis-컨테이너-실행하기)