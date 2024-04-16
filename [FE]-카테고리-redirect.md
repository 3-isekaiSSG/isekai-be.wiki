# ⚠️ 이슈

- 카테고리의 특정 페이지는 전체상품보기를 클릭 시 메인페이지의 탭으로 이동한다.

![image](https://github.com/3-isekaiSSG/isekai-be/assets/49335804/81645ad6-fcb9-4c6c-a0dc-1a5ece4d2c10)

원래는 이미지였는데 글으로 바뀜;;

- 대분류 카테고리에서 메인으로 이동해야 할 것
    - 패션의류 > 패션
    - 뷰티 > 뷰티
    - 명품 > 명품

---

# 💡 해결

- Next의 Redirects를 사용한 하드코딩 ㄷㄷ
    
    source 경로를 입력하면 destination으로 리다이렉트 시킨다.
    
    패션의류, 뷰티, 명품 페이지를 Navigator에 연결한 페이지로 리다이렉트 하자
    
- 경로를 넣어주면 잘 동작한다
    
    ```jsx
      async redirects() {
        return [
          {
            source: `/category/%ED%8C%A8%EC%85%98%EC%9D%98%EB%A5%98`,
            destination: '/fashion',
            permanent: true,
          },
          {
            source: '/category/%EB%B7%B0%ED%8B%B0',
            destination: '/beauty',
            permanent: true,
          },
          {
            source: '/category/%EB%AA%85%ED%92%88',
            destination: '/luxury',
            permanent: true,
          },
        ]
      },
    ```
    
    - 이렇게 한글로 쓰면 안됨!
    
    ```jsx
    source: `/category/패션의류`,
    destination: '/fashion',
    permanent: true,
    ```
    

- 최선인가?
    
    이건?? 서버 페이지에서 리다이렉트 함수 쓰기
    
    https://nextjs.org/docs/app/api-reference/functions/redirect
    

---

[참고]

https://nextjs.org/docs/app/api-reference/next-config-js/redirects

https://nextjs.org/docs/app/building-your-application/routing/redirecting

---

Rewirte와 Redirect 더 알아보기