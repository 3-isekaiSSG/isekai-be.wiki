# ⚠️ 이슈

“use client”만 믿고 window 객체에 바로 접근했다. 

로컬 화면 상으로는 잘 되는 것처럼 동작하지만, 터미널에는 에러 발생

```bash
 ⨯ src\components\category\CategoryList.tsx (61:24) @ window
 ⨯ ReferenceError: window is not defined
    at CategoryL (./src/components/category/CategoryList.tsx:79:27)
  59 |
  60 |   // 뷰포트 너비
> 61 |   const viewportWidth = window?.innerWidth
     |                        ^
  62 |   const baseWidth = viewportWidth * 0.26
```

---

# 💡 해결

> `ReferenceError: window is not defined` 오류는 보통 서버사이드 렌더링(SSR) 환경이나 Node.js 환경에서 `window` 객체에 접근하려고 할 때 발생합니다. `window` 객체는 브라우저 환경에서만 존재하기 때문에, 서버측 코드에서는 이 객체가 정의되어 있지 않습니다.
> 

- 컴포넌트가 마운트 되기 전(SSR)에 window 객체에 접근하려고 해서 문제가 생긴 것
- 따라서 window 객체를 사용하기 위해서는 클라이언트 측에서만 실행되도록 보장해야 한다.
- `useEffect` 훅을 사용해서 `window` 객체에 접근하자
    - 빈 의존성 배열(`[]`)으로 컴포넌트가 마운트될 때 단 한 번 실행됨

```tsx

  // 뷰포트 너비
  const [baseWidth, setBaseWidth] = useState<number>(0)
  
  useEffect(() => {
    // 컴포넌트가 마운트 된 후 설정
    const viewportWidth = window.innerWidth
    setBaseWidth(viewportWidth * 0.2)
  }, [])

```