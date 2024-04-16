# ⚠️ 이슈
[https://velog.io/@xmun74/Next.js-TS에서-ESLint-Prettier-설정하기](https://velog.io/@xmun74/Next.js-TS%EC%97%90%EC%84%9C-ESLint-Prettier-%EC%84%A4%EC%A0%95%ED%95%98%EA%B8%B0)

티스토리를 보며 ESLint + Airbnb + Typescript 룰을 적용했다. 

```bash
$ npm install -D eslint-config-airbnb-typescript @typescript-eslint/eslint-plugin @typescript-eslint/parser
```

똑같이 따라하는데, 타입스트리트 관련 패키지 설치에서 오류가 발생한다.

![image](https://github.com/3-isekaiSSG/isekai-be/assets/49335804/57bbf048-ac6f-4e8b-ace8-3a446862e3c7)
---

# 💡 해결

- 이전 프로젝트 package.json 파일을 찾아봤다.
    - 그때는 적용했었음

```json
"devDependencies": {
...
    "@typescript-eslint/eslint-plugin": "^6.7.0",
    "@typescript-eslint/parser": "^6.7.0",
...
```

- 설치하는 버전이 다르다.
- `@latest` 를 붙여도 오류가 계속 떠서, package.json에 해당 코드를 붙여넣고 install 했더니 충돌 안나고 잘 된다
- 적용한 전체 링크는 여기!