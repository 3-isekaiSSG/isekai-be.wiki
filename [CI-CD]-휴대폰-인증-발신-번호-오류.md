# ⚠️ 이슈

- 서버에서 휴대폰 인증시 발신번호 오류 문제
    
    ![image](https://github.com/3-isekaiSSG/isekai-be/assets/49335804/93d926fb-b37f-488c-92ef-5b3d115d3c27)
    

---

# 💡해결

- 빌드시 .yml 파일에 정확히 string으로 넣어주기
- ‘ ‘ 로 감싸서 넣어주기
- 변경전
    
    ```bash
    yml파일 : number: 01076340403
    ```
    
- 변경후
    
    ```bash
    yml파일 : number: '01076340403'
    ```
    

- 젠킨스 build execute shell 수정
- 변경전
    
    ```bash
    sed -i "s|\${COOL_PHONE_NUM}|01076340403|g" "./ssgserver/src/main/resources/application.yml"
    ```
    
- 변경후
    
    ```bash
    sed -i "s|\${COOL_PHONE_NUM}|'"01076340403"'|g" "./ssgserver/src/main/resources/application.yml"
    ```
    

![image](https://github.com/3-isekaiSSG/isekai-be/assets/49335804/464d319f-e0c3-44e3-8ca3-3df50537c52e)