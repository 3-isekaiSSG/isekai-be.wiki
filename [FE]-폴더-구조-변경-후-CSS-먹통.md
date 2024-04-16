# ⚠️ 이슈

폴더 구조를 변경하며 components → containers 로 일부 컴포넌트를 이동했다.

[[Atomic Design 설계와 Container Component](https://univdev.page/posts/atomic-design-with-container-component/)](https://univdev.page/posts/atomic-design-with-container-component/)

열심히 작성한 CSS가 다 깨지고, 적용이 안되는 상황 발생

---

# 💡 해결

components에 위치한 파일은 css가 동작하는데, containers로 옮기니깐 안된다.

범인은 tailwind

tailwind로 작성한 인라인 스타일이 적용되지 않았던 것이었다.

tailwind.config 에 새로 생성한 containers 폴더도 등록해주면, 내 CSS가 돌아온다.

추가로 생성한 폴더는 config에 넣어주자!!

```tsx
// tailiwind.config.ts
const config: Config = {
  content: [
    './src/pages/**/*.{js,ts,jsx,tsx,mdx}',
    './src/components/**/*.{js,ts,jsx,tsx,mdx}',
    './src/containers/**/*.{js,ts,jsx,tsx,mdx}', // 추가
    './src/app/**/*.{js,ts,jsx,tsx,mdx}',
  ], 
  ...
```