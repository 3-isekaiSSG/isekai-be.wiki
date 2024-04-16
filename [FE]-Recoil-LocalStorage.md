# ⚠️ 이슈

최근 검색어 데이터를 Recoil과 LocalStorage에 연동시켰다.

```tsx
const localStorageEffect: <T>(key: string) => AtomEffect<T> =
  (key: string) =>
  ({ setSelf, onSet }) => {
    if (typeof window !== 'undefined') {
      const savedValue = localStorage.getItem(key)
      if (savedValue !== null) {
        setSelf(JSON.parse(savedValue))
      }

      onSet((newValue, _, isReset) => {
        if (isReset) return localStorage.removeItem(key)

        return localStorage.setItem(key, JSON.stringify(newValue))
      })
    }
  }
  
export const recentSearchState = atom<CurrentSearchType[]>({
  key: 'recentSearchState',
  default: [],
  effects: [localStorageEffect<CurrentSearchType[]>('recent-search')],
})
 
```

페이지 새로고침 시, DOM 에러 발생

![image](https://github.com/3-isekaiSSG/isekai-be/assets/49335804/6a60a2c0-6a05-442c-b804-0477ec71ee2d)

---

# 💡 해결

검색 페이지는 parallel route를 사용한 전체 페이지 모달로 구현함.

route path는 존재하지만, 사용자가 url을 통해 들어오는 상황은 없음

또한 모바일 앱이라 가정했을 때, 사용자의 새로고침 동작도 존재하지 않음

하지만 모든 상황(비정상 동작 등)을 고려해서 개발해야하므로 에러 고쳐야함 ㅠㅠ

### 1. hydration 에러 해결

useEffect를 사용하여, search 페이지에 들어왔을 때 돔이 마운트 된 후 렌더링

```tsx
// app/search/page.tsx

  const [mounted, setMounted] = useState(false)

  useEffect(() => {
    setMounted(true)
  }, [])

  return (
    mounted && (
      <>
        <SearchInputBar />
        <NonSearch />
      </>
    )
  )
```

### TODO

recoil-persist로 수정

https://www.npmjs.com/package/recoil-persist

https://github.com/polemius/recoil-persist/tree/master

118줄 짜리 코드 → 로컬 저장하는 로직을 라이브러리 만든 것 같음

- 참고
    
    https://www.inflearn.com/questions/783665/expected-server-html-to-contain-a-matching-lt-header-gt-in-lt-div-gt
    
    ?react-hydration-error
    
    https://nextjs.org/docs/messages/react-hydration-error
    
    https://velog.io/@hyeonq/Next.js-Hydration-failed-error