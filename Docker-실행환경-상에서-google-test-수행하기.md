# 💖 Docker 개발환경 구축
https://github.com/G1tHubTea/INHA_OSAP_001_GitHubTea/wiki/ubuntu-%EC%83%81%EC%97%90%EC%84%9C-Docker-%EA%B0%9C%EB%B0%9C%ED%99%98%EA%B2%BD-%EA%B5%AC%EC%B6%95%ED%95%98%EA%B8%B0

# 💖 Docker를 이용한 통합 테스트 환경

## 1. Docker image pull

```bash
docker pull eeeemune/googletest_avl_tree
```

- 현재 디렉토리 내에 있는 Dockerfile을 image로 만들어 주세요.

## 2. Docker container 실행

```bash
docker run eeeemune/googletest_avl_tree
```

`eeeemune/googletest_avl_tree` 이라는 image를 container로 만들고 그 container를 실행해 주세요

### (실행 결과)

테스트가 정상적으로 실행되는 모습

![image](https://github.com/user-attachments/assets/97788570-1320-4e97-aea4-3f4382592df9)
