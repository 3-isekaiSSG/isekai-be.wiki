# ⚠️ 이슈

![image](https://github.com/3-isekaiSSG/isekai-be/assets/49335804/020356ea-2b12-449d-9444-5d9da59be133)

Jenkins 용량이 꽉 찼다 !!!!!! 빌드가 안 됨

![image](https://github.com/3-isekaiSSG/isekai-be/assets/49335804/9b363b7b-7f44-4152-bf1c-21a7a4dd099b)

Jenkins 서버에서 확인해보니, jenkins_home이 98%로 용량을 거의 다 쓰고있다..

---

# 💡 해결

## 1트 : 빌드 기록 지우기

![image](https://github.com/3-isekaiSSG/isekai-be/assets/49335804/971a7639-4e64-441d-8d9b-6cac4c8f5dc9)

build 파일이 저장되어있는 폴더를 찾아서 `rm -rf` 해주었다.

→ 결과 : 변화없음

## 2트 : docker 쓰지 않는 이미지 지우기

→ 결과 : 변화없음

## 3트 : docker 빌드 캐시를 지움

![image](https://github.com/3-isekaiSSG/isekai-be/assets/49335804/22938bc9-aa59-4ee7-bacb-a49a2b04c0cd)

빌드 캐시가 상당히 쌓여있었다…

`docker builder prune` 로 지워주었다.

→ 결과

![image](https://github.com/3-isekaiSSG/isekai-be/assets/49335804/99ad56df-6692-48ed-93d4-2a4cb6dde976)

98% → 31%로 정리!

자동으로 정리할 수 있는 방법은 없는지 찾아봐야겠다.

## 참조

[[Jenkins] 디스크 공간 확보하기](https://velog.io/@cid-yoon/Jenkins-디스크-공간-확보하기)

[[Docker] 이미지를 깨끗하게 재빌드하는 방법](https://kimjingo.tistory.com/228)