# ⚠️ 이슈

로컬에서는 정상 작동하는 encode / decode , 프로덕션 프리뷰에서는 동작하지 않는다

![image](https://github.com/3-isekaiSSG/isekai-be/assets/49335804/31cc25ff-84d2-4070-a5ec-7575bfa88896)


인코딩 디코딩이 안되었다고 하기엔, 주소창은 동일하게 출력됨

![image](https://github.com/3-isekaiSSG/isekai-be/assets/49335804/b662004f-154b-491c-a7c0-35f9c1cfa2a9)

---

# 💡 해결

1. 날 화나게하는 encode, decode에 대해 정확히 이해하자
    
    `encodeURIComponent(uriComponent)`
    
    URIComponent 중에서 데이터를 나타내는 부분을 인코딩한다.
    
    `decodeURIComponent(encodedURI)`
    
    인코딩 된 URI 컴포넌트를 해석하여 원래의 문자열로 디코딩하고, 이를 반환한다.
    
2. 카테고리 이동 로직 정리 + 문제상황
    1. 카테고리 전체 보기 페이지에서 중분류를 누르면 이동한다.
        
        ```tsx
        <Link
          href={{
            pathname:
              item.id !== 0
                ? `/category/${encodeURIComponent(categoryL.name)}/${encodeURIComponent(item.name)}`
                : `/category/${encodeURIComponent(categoryL.name)}`,
          }}
        >
        ```
        
        슬래시(/)가 있는 문자열을 처리하고자 encodeURIComponent 함수로 변환한다.
        
        슬래시는 `%2F`로 변환되어 페이지가 이동된다.
        
    2. 카테고리 상세 페이지에서 path params를 불러와 현재 카테고리를 확인한다.
        
        한글로 된 params는 디코딩 된 값을 읽는다.
        
        ```tsx
        export default function page({
          params,
        }: {
          params: { categoryName: string[] }
        }) {
          console.log(params.categoryName)
        ```
        
        ![image](https://github.com/KwanHoo/CNU_Brightling/assets/49335804/27f29a1e-68e0-4174-bfc7-f2bd7b44dc31)

        
        이상하게도 vercel preview에서는 인코딩 된 슬래시를 인식하여 배열에 값이 나뉘어 들어가고 있다.
        

시행착오

1. encode를 두 번 수행한다.
    
    ![image](https://github.com/KwanHoo/CNU_Brightling/assets/49335804/713affb8-7771-4974-b190-d00909edbdb3)

    
    ```tsx
    <Link
      href={{
        pathname:
          item.id !== 0
            ? `/category/${encodeURI(encodeURIComponent(categoryL.name))}/${encodeURI(encodeURIComponent(item.name))}`
            : `/category/${encodeURI(encodeURIComponent(categoryL.name))}`,
      }}
    >
    ```
    
    ![image](https://github.com/KwanHoo/CNU_Brightling/assets/49335804/1fe495b4-ed7a-4f25-be99-f5d2b5057da1)

    
    배열 길이가 2개가 되었지만, 경로에 한글이 써지지 않는다.
    
    ![image](https://github.com/KwanHoo/CNU_Brightling/assets/49335804/c30f9e6c-cdf7-4f42-9673-9cdb41486a3c)
    

encoding의 목적은 url을 한글로 사용하기 위함이다. 이럴거면 CategoryId를 썼지,,

다른 방법을 찾아보자

1. 슬래시만 한 번 더 바꾼다.
    
    ```tsx
      const categoryLargeURL = encodeURIComponent(
        categoryL.name,
      ).replaceAll('%2F', '%252F')
      const categoryMediumURL = encodeURIComponent(item.name).replaceAll(
        '%2F',
        '%252F',
      )
    ```
    
    ![image](https://github.com/KwanHoo/CNU_Brightling/assets/49335804/6ebe3d52-9ab2-4f36-92dd-7d0258846451)

    
    두근두근
    
    ![image](https://github.com/KwanHoo/CNU_Brightling/assets/49335804/c950ae24-e808-4891-a93e-8137d4245f2b)

    
2. 그러면 encodeURI를 하지 않고 슬래시만 바꿔도 되지 않을까 
    
    ```tsx
    const categoryLargeURL = categoryL.name.replaceAll('/', '%2F')
    const categoryMediumURL = encodeURIComponent(item.name).replaceAll(
      '%2F',
      '%252F',
    )
    ```
    
    안됩니다
    
    ![image](https://github.com/KwanHoo/CNU_Brightling/assets/49335804/81ba41f4-1c1e-4e39-807e-6238ea9eafef)
    

## 결론

특수 문자가 슬래시 뿐이라서 단순 replace를 수행했다.

약간 바보같은 로직이지만 그래도 한글 페이지 경로를 지켰따

### 수정사항

- 경로가 되는 곳에는 %252F, 문자 출력은 decode된 문자열을 사용한다.

### 느낀점

페이지가 렌더?될 때 자동으로 decodeURI???가 수행되는 것 같다. 

[참고]

[[https://codingeverybody.kr/자바스크립트-encodeuricomponent-함수/](https://codingeverybody.kr/%EC%9E%90%EB%B0%94%EC%8A%A4%ED%81%AC%EB%A6%BD%ED%8A%B8-encodeuricomponent-%ED%95%A8%EC%88%98/)](https://codingeverybody.kr/%ec%9e%90%eb%b0%94%ec%8a%a4%ed%81%ac%eb%a6%bd%ed%8a%b8-encodeuricomponent-%ed%95%a8%ec%88%98/)