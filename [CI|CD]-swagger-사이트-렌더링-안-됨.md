# ⚠️ 이슈

```vbnet
<!-- HTML for static distribution bundle build -->
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8">
    <title>Swagger UI</title>
    <link rel="stylesheet" type="text/css" href="./swagger-ui.css" />
    <link rel="stylesheet" type="text/css" href="index.css" />
    <link rel="icon" type="image/png" href="./favicon-32x32.png" sizes="32x32" />
    <link rel="icon" type="image/png" href="./favicon-16x16.png" sizes="16x16" />
  </head>

  <body>
    <div id="swagger-ui"></div>
    <script src="./swagger-ui-bundle.js" charset="UTF-8"> </script>
    <script src="./swagger-ui-standalone-preset.js" charset="UTF-8"> </script>
    <script src="./swagger-initializer.js" charset="UTF-8"> </script>
  </body>
</html>
```

swagger 웹사이트가 렌더링되지 않고, html 문서 형태로 표시됐다.

---

# 💡 해결

Content type 강제하는 기본 설정 헤더를 지워주었다 (마지막줄 삭제)

![image](https://github.com/3-isekaiSSG/isekai-be/assets/49335804/5b1644d6-be0d-4026-982d-4d96620fdea7)

Swagger 사이트는 json이 아니라, text 형식이기 때문에, 오류가 있었던 것….