# ⚠️ 이슈

- next Image 컴포넌트를 사용하려면, 이미지의 크기(height, width)를 필수로 지정해줘야 한다.
- 원본 이미지의 크기를 모르는 경우 값을 입력하기 힘들다.
- 반응형 이미지의 경우, 상위 div에 대해 컨트롤 해줘야 한다.

---

# 💡 해결

- 처음에는 fill을 사용해서 부모 요소로 이미지의 크기를 조절했다.
    - fill
        
        ## fill
        
        ![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/c63dc5ab-327e-4e77-a280-de13ad938aa4/8d1d404a-6cca-4ee9-9c9b-97dd2126c784/Untitled.png)
        
        - fill은 width나 height값을 대신하여 이미지를 상위 요소에 맞게 채운다.
        - 상위 요소는 **relative, fixed, absolute**로 스타일을 할당해야 하고, Image는 absolute 스타일이 자동으로 할당된다.
        - objectFit 속성으로 부모요소에 대한 사이즈를 조정할 수 있다.
            - **fill, cover, contain**
- 부모 요소에 매번 position과 크기를 지정해줘야 한다.

> 쓰기 더 편한 코드
> 
- width, height는 아무 값 입력
- sizes=”100vw”  < 100vw 가 아니면 이미지가 깨짐
- inline-style으로 이미지 크기 조절

ex) 

```tsx
<Image
  alt="상품권 3% 할인"
  src="https://simg.ssgcdn.com/trans.ssg?src=/cmpt/banner/202403/2024030817154429409723604972_653.jpg&w=750&h=0"
  width={0}
  height={0}
  sizes="100vw"
  style={{ width: '100%', height: 'auto' }}
  priority
/>
```