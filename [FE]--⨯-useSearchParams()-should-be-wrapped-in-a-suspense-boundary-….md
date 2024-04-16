# ⚠️ 이슈

![image](https://github.com/3-isekaiSSG/isekai-be/assets/49335804/40d938c6-1c4e-4c2f-8bf5-36bfb30af9ab)

![image](https://github.com/3-isekaiSSG/isekai-be/assets/49335804/1c020a96-21f5-4585-8eae-49a1e13cc504)

url query 를 확인하는 useSearchParams()을 use client상에서 불러왔고, 개발모드에서는 문제 없이 잘 돌아갔지만, 프로덕션 빌드 시 문제 발생

https://github.com/vercel/next.js/issues/61697

---

# 💡 해결

1. Suspense로 감싸준다.

https://nextjs.org/docs/messages/missing-suspense-with-csr-bailout

![image](https://github.com/3-isekaiSSG/isekai-be/assets/49335804/14be1ffa-27fb-420a-b13d-b6df86872719)

1. 비활성화

![image](https://github.com/3-isekaiSSG/isekai-be/assets/49335804/a588e4dd-54d4-4109-b8fa-4fe6a9fdb4ad)

---