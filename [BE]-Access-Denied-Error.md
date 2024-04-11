# ⚠️ 이슈

### **Access Denied 에러 메시지**

**접근 권한 문제**: 해당 저장소에 대한 읽기 권한이 있는지 확인하세요. GitHub에서 비공개 저장소에 액세스하려면 해당 저장소에 대한 액세스 권한이 필요합니다.

![image](https://github.com/3-isekaiSSG/isekai-be/assets/49335804/e5d3bd87-955b-4ddb-8202-75bf2cc71491)
![image](https://github.com/3-isekaiSSG/isekai-be/assets/49335804/a1295c11-93f7-450b-9213-215e6f04687e)
![image](https://github.com/3-isekaiSSG/isekai-be/assets/49335804/b6cdcea0-15c0-484c-b568-2f3059a91f9c)


---

# 💡 해결

해결 방법과 해결된 이유에 대해 기술해주세요

### Personal Access Token 사용

**SSH 키 또는 인증 토큰 사용**: 비공개 저장소에 액세스하려면 SSH 키 또는 개인 액세스 토큰을 사용하여 인증해야 합니다. 이를 위해 GitHub에 로그인한 상태에서 개인 설정에서 SSH 키 또는 액세스 토큰을 생성하고 사용합니다.

- Personal access tokens 생성하고 저장해둘 것
- 생성할 때 설정한 토근 만료 기간 동안 Access 토큰으로 사용 가능함

![image](https://github.com/3-isekaiSSG/isekai-be/assets/49335804/f9ba9edf-34ca-47f0-8b0b-d127b577f168)


[참고 포스팅](https://velog.io/@msung99/%ED%86%A0%ED%81%B0-%EB%B0%9C%ED%96%89%ED%9B%84-git-%EC%97%90%EB%8B%A4-push)](https://velog.io/@msung99/%ED%86%A0%ED%81%B0-%EB%B0%9C%ED%96%89%ED%9B%84-git-%EC%97%90%EB%8B%A4-push)