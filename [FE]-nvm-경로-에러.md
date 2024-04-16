# ⚠️ 이슈

집 노트북에 node 버전을 맞추려고 nvm 설치를 했는데 오류 발생

![image](https://github.com/3-isekaiSSG/isekai-be/assets/49335804/f87e641f-9708-4ffa-9816-3ae4917c82f0)

노트북 사용자 명이 한글이었고, 한글이 깨져서 경로가 제대로 설정되지 않은 것

---

# 💡해결

```bash
# 경로 변경
$ nvm root {변경할 경로}
```

- 위 명령어로 nvm이 설치된 경로를 수정했다.

![image](https://github.com/3-isekaiSSG/isekai-be/assets/49335804/b708753c-889c-4239-83fa-e91a6cbaa9bc)

- 깨진 경로가 한글로 바꼈다

![image](https://github.com/3-isekaiSSG/isekai-be/assets/49335804/90914961-1945-4d0a-82a7-25ac0db752e5)

- 이제 잘 됨

---

## 사용자 명은 영어로 지정하도록 하자