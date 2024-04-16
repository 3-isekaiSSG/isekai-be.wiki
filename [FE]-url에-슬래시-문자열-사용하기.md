# ⚠️ 이슈

![image](https://github.com/3-isekaiSSG/isekai-be/assets/49335804/9d2d3d82-ce53-4a00-b033-8fd91f5938c8)

멍청한 NextJS는 params에 슬래시를 사용하면 url로 나눠 버린다.

---

# 💡 해결

![image](https://github.com/3-isekaiSSG/isekai-be/assets/49335804/80cf56ff-6f34-4f8e-a528-4a4606e228b8)

알리에서는 슬래시 표기가 `%252F` 로 변환되었다.

> https://goddaehee.tistory.com/230
> 

encodeURI / decodeURI 

특수문자를 제외한 모든 문자를 처리한다.

encodeURIComponent / decodeURIComponent 

모든 문제를 처리한다.

```tsx
encodeURIComponent(category)
```

![image](https://github.com/3-isekaiSSG/isekai-be/assets/49335804/443986ef-84a1-4e57-9112-96406e8b520a)
