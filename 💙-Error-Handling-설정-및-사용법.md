<html>
<body>
<!--StartFragment--><h1>✅ Handler 구조</h1>
<pre><code class="language-java">@ExceptionHandler({CustomException.class})
protected ResponseEntity&lt;?&gt; handleCustomException(CustomException ex) {
    return new ResponseEntity&lt;&gt;(new ErrorDto(ex.getErrorCode().getStatus(), ex.getErrorCode().getMessage()), HttpStatus.valueOf(ex.getErrorCode().getStatus()));
}

@ExceptionHandler({ Exception.class })
protected ResponseEntity&lt;?&gt; handleServerException(Exception ex) {
    ex.printStackTrace();  // 로깅?
    return new ResponseEntity&lt;&gt;(new ErrorDto(INTERNAL_SERVER_ERROR.getStatus(), INTERNAL_SERVER_ERROR.getMessage()), HttpStatus.INTERNAL_SERVER_ERROR);
}

@ExceptionHandler({MethodArgumentNotValidException.class})
protected ResponseEntity&lt;?&gt; handleMethodException(MethodArgumentNotValidException ex) {
    Map&lt;String, String&gt; errors = new HashMap&lt;&gt;();
    ex.getBindingResult().getAllErrors().forEach((error) -&gt;{

        String fieldName = ((FieldError) error).getField();
        String message = error.getDefaultMessage();
        errors.put(fieldName, message);
    });
    return new ResponseEntity&lt;Object&gt;(errors, HttpStatus.BAD_REQUEST);
}
</code></pre>

Exception type | 처리 방법
-- | --
RuntimeException(CustomException) | ErrorDto형식/ Custom 응답
Exception (일반 예외) | ErrorDto형식/500 code 응답
MethodArgumentNotValidException |  
(입력 검증 실패) | 검증 실패가 발생한 필드 (fieldName), 실패 정보 (message)를 담은 객체 형태 / 400 code 응답


<p>( <code>CustomException</code> Class는 <code>RuntimeException</code>을 상속받고 있습니다. )</p>
<h1>✅ 사용법</h1>
<h3>throw error</h3>
<pre><code class="language-java">Object object = objectRepository.findById(objectId)
				.orElseThrow(() -&gt; new CustomException(ErrorCode.NOT_FOUND_ENTITY));
// 혹은
throw new CustomException(ErrorCode.NO_AUTHORITY);
</code></pre>
<p>와 같이 사용할 수 있습니다.</p>
<h3>ErrorCode 추가</h3>
<p><img src="https://prod-files-secure.s3.us-west-2.amazonaws.com/c63dc5ab-327e-4e77-a280-de13ad938aa4/9996b7ad-7df6-4764-bc9a-df283b57bf3f/Untitled.png" alt="Untitled"></p>
<p>Enum 형태로 Custom Error Code를 추가할 수 있습니다.</p>
<p>우리 프로젝트에 맞는 공통적인 에러 코드 + 메세지가 있다면 추가하도록 합시당</p>
<h1>✅ 확장성</h1>
<p><img src="https://prod-files-secure.s3.us-west-2.amazonaws.com/c63dc5ab-327e-4e77-a280-de13ad938aa4/1e45638a-bd83-4add-b710-d9708f042f37/Untitled.png" alt="Untitled"></p>
<p>현재는 <code>ErrorDto</code>가 상태코드(<code>status</code>)와 메세지(<code>message</code>)만을 필드로 가지지만, 필요에 따라 에러 발생 시간 등 다른 정보들도 포함할 수 있습니다.</p>
<p>필요하다면 고려해보는걸로 ,,!</p>
<!-- notionvc: 9f7c3e99-fde1-44dc-b49f-ffef17c73eab --><!--EndFragment-->
</body>
</html>