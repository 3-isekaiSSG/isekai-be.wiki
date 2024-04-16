# ⚠️ 이슈

![image](https://github.com/3-isekaiSSG/isekai-be/assets/49335804/b4970924-f923-47b5-96f1-931a57871ca3)

---

# 💡 해결

https://pottatt0.tistory.com/48

![image](https://github.com/3-isekaiSSG/isekai-be/assets/49335804/b794fa15-5aa4-4c6b-8b4f-93d09f2f3552)

```tsx
export default function page({
  params,
}: {
  params: { categoryName: string[] }
}) {
  const decodeParams = params.categoryName.map((name) => {
    return decodeURI(name)
  })

  console.log(decodeParams)

  return <div style={{ wordBreak: 'break-all' }}>카테고리 {decodeParams}</div>
}

```