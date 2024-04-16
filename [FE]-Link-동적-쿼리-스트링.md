# ⚠️ 이슈

특가 및 베스트 페이지의 탭을 쿼리스트링으로 구성하려 한다.

ui가 같으므로 같은 컴포넌트를 사용하되, 쿼리 키값만 바꿔서 사용하기로 했다.

![image](https://github.com/3-isekaiSSG/isekai-be/assets/49335804/bac0216b-2e5b-42d4-a6ee-3ed5afda5aeb)

---

- Parent
    
    ```tsx
    ...
      return (
        <div className="py-2.5 px-[16px]">
          <TabList tabList={tabList} pathName="special-price" query="special" />
    
        </div>
      )
    }
    ```
    
- TabList.tsx
    
    ```tsx
    ...
    
    export default function TabList({
      tabList,
      pathName,
      query,
    }: {
      tabList: TabListType[]
      pathName: string
      query: string
    }) {
      const queryResult = useQuery(query)
      const activeTab = queryResult === null ? 'all' : queryResult
    
      return (
        ...
          <Link
            href={{
              pathname: `/${pathName}`,
              query: { query: tab.query },
            }}
            replace
            className="max-w-[40px] text-[13px] tracking-[-0.3px] leading-[1.2] overflow-hidden text-center break-keep m-auto"
          >
            {tab.title}
          </Link>
        ...
      )
    }
    ```
    

prop으로 받은 값을 URL 쿼리 스트링의 키로 사용한다.

부모 컴포넌트에서 쿼리 스트링을 입력받아 탭에 적용하는 방식이다.

`query`라는 string prop 받아 다음과 같은 동작을 기대했다.

> url?special=all
> 

그러나 실행되는 동작은 다음과 같다

> url?query=all
> 

---

# 💡 해결

- Link 태그의 동적 쿼리 스트링을 사용하기 위해선 `[]` 로 감싸야 한다.
    - 대괄호를 사용하면 계산된 속성명을 활용할 수 있다.

다음과 같이 변경 후 정상 동작

```tsx
<Link
  href={{
    pathname: `/${pathName}`,
    query: { [query]: tab.query },
  }}
  replace
  className="max-w-[40px] text-[13px] tracking-[-0.3px] leading-[1.2] overflow-hidden text-center break-keep m-auto"
>
  {tab.title}
</Link>
```

---