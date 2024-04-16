<html>
<body>
<!--StartFragment--><h1>✅ 기본지식</h1>
<h3><strong>1. 토큰 파싱(Parsing)</strong></h3>
<ul>
<li>JWT 토큰은 <strong><code>header.payload.signature</code></strong> 형태의 세 부분으로 구성됩니다.</li>
<li>검증 시 토큰 문자열을 받아서, Base64Url 디코딩을 통해 헤더(header), 페이로드(payload), 그리고 서명(signature) 부분을 분리하고 해석합니다.
<ul>
<li>헤더는 토큰의 타입(JWT)과 사용된 서명 알고리즘을 명시합니다.</li>
<li>페이로드는 토큰에 담긴 클레임(claims)을 포함하며, 이는 토큰의 발행자, 만료 시간, 주제 등의 정보를 담고 있습니다.</li>
</ul>
</li>
</ul>
<h3><strong>2. 서명 검증(Signature Validation)</strong></h3>
<ul>
<li>JWT의 서명은 헤더와 페이로드를 합친 문자열을 서명 알고리즘(예: HS256)과 비밀키를 사용하여 생성된 해시 값입니다. 이 서명은 토큰의 무결성과 인증을 보장하는 역할을 합니다.</li>
<li><strong><code>parseClaimsJws(token)</code></strong> 메서드는 제공된 **<code>secretKey</code>**를 사용하여 토큰의 서명을 검증합니다. 이 과정에서는 헤더와 페이로드를 다시 합친 후, 토큰에 명시된 서명 알고리즘을 사용하여 해시 값을 생성합니다. 그리고 이 해시 값이 토큰의 서명 부분과 일치하는지 확인합니다.</li>
<li>서명이 유효하다면, 토큰이 변조되지 않고, 발행 시 사용된 비밀키로 서명된 것임을 의미합니다. 서명 검증에 실패한다면, 토큰이 손상되었거나 위조된 것으로 간주하고, 예외를 발생시킵니다.</li>
</ul>
<h1>✅ 구현</h1>
<h2>📁 application.yml</h2>
<p><img src="https://github.com/3-isekaiSSG/isekai-be/assets/49335804/d91955fa-55ae-4b8b-83f5-9ae4fdbc4607" alt="Untitled"></p>
<ul>
<li>Jwt 토큰 생성에 사용되는 환경 변수들을 yml 파일에 저장합니다.</li>
<li>secret_key는 IntelliJ Application 환경 변수 설정에 따로 저장합시다! → <a href="https://www.notion.so/9eb0560f61cd451d8fdf37fe747656ff?pvs=21">백엔드 환경 변수</a></li>
</ul>
<h2>📁 JwtProvider</h2>
<blockquote>
<p>JWT 토큰을 생성하고, 토큰의 유효성(예: 서명 검증, 만료 시간 확인)을 검증하는 기능을 제공</p>
</blockquote>
<h3>토큰 생성</h3>
<p><img src="https://github.com/3-isekaiSSG/isekai-be/assets/49335804/b14b18f2-ef1e-451d-bdd4-3582b8f5374c" alt="Untitled"></p>
<ul>
<li><code>subject</code> : 토큰이 대상으로 하는 사용자를 식별하는 고유 식별자입니다. 이는 토큰이 어떤 사용자에 대한 것인지를 나타내며, 일반적으로 사용자 ID나 이메일 주소와 같은 정보가 사용됩니다.</li>
<li><code>claim</code> :  토큰 발행자와 사용자 간에 전달되는 정보의 조각을 나타내는 이름-값 쌍입니다.
<ul>
<li>
<p>우리 프로젝트에서 사용하는 claim 정보</p>

key | value
-- | --
role | SSG / SOCIAL


</li>
</ul>
</li>
</ul>
<h3>토큰 검증</h3>
<p><img src="https://github.com/3-isekaiSSG/isekai-be/assets/49335804/e0c75309-525d-4d68-87b8-9d315002b3af" alt="Untitled"></p>
<ul>
<li><code>.setSigningKey(secretKey)</code> : 서버에 설정된 서명키로 토큰을 검증합니다. 만약 유효하지 않다면 <code>io.jsonwebtoken.security.SignatureException</code>, <code>io.jsonwebtoken.ExpiredJwtException</code> 등 에러가 발생합니다.
<ul>
<li>주의 // 유효기간은 검증하지 않으므로 별도의 로직을 통해 검증해야 함.</li>
</ul>
</li>
<li>만약 다른 로직에서 이미 토큰의 유효성(서명 포함)을 검증했다면, 그 후에는 서명 없이 토큰의 클레임을 안전하게 읽어올 수 있습니다. 하지만, 보안 관점에서는 각각의 메서드나 함수가 독립적으로 토큰의 유효성을 검증하는 것이 좋습니다.</li>
</ul>
<h3>subject / claim의 value 추출</h3>
<p>프로젝트 파일의 <code>JwtProvider</code> Class 참고해주세용</p>
<p><strong>token의 정보를 추출하는 메서드는 유효기간 에러를 처리하는 코드가 별도 작성되어있지 않으므로, <code>verifyToken(token)</code> 을 거친 token에만 사용하도록 합시다.</strong></p>
<h2>📁 JwtAuthenticationFilter</h2>
<blockquote>
<p>HTTP 요청에서 JWT 토큰을 추출하고, **<code>JwtProvider</code>**를 사용하여 토큰의 유효성을 검증한 후, 유효한 토큰에 대해 사용자 인증을 수행</p>
</blockquote>
<h3>OncePerRequestFilter (참고)</h3>
<p><a href="https://velog.io/@jmjmjmz732002/Springboot-OncePerRequestFilter-vs-GenericFilterBean">[Springboot] OncePerRequestFilter vs GenericFilterBean</a></p>
<h3><strong><code>doFilterInternal</code></strong></h3>
<ul>
<li>HTTP 요청의 헤더에서 JWT 토큰을 추출하고, 이 토큰을 사용하여 사용자의 인증 정보(<strong><code>Authentication</code></strong>)를 생성합니다. 이 메서드는 요청이 들어올 때마다 실행되며, 유효한 토큰이 있을 경우 해당 사용자의 인증 정보를 **<code>SecurityContext</code>**에 저장합니다.</li>
</ul>
<h3><strong><code>setErrorResponse</code></strong></h3>
<ul>
<li>인증 과정에서 예외가 발생했을 때, 클라이언트에게 에러 응답을 보내는 역할을 합니다. 이 메서드는 HTTP 응답의 상태 코드와 에러 메시지를 설정합니다.</li>
</ul>
<h3><strong><code>getAuthentication</code></strong></h3>
<ul>
<li>제공된 사용자 ID와 역할(role)을 기반으로 <strong><code>Authentication</code></strong> 객체를 생성합니다. 이 객체는 Spring Security의 인증 과정에서 사용자의 인증 정보를 나타냅니다.</li>
</ul>
<h2>📁 SecurityConfig</h2>
<blockquote>
<p>Spring Security 의 유저 인증 필터 체인에 JwtAuthenticationFilter를 추가합니다.</p>
</blockquote>
<p><img src="https://github.com/3-isekaiSSG/isekai-be/assets/49335804/173a2cfe-35bc-45ee-929a-da5e279850a7"></p>
<ul>
<li><code>addFilterBefore()</code> : Spring Security 필터 체인에 Jwt 인증 필터를 추가합니다. before로 설정함으로써 <code>JwtAuthenticationFilter</code>가 <code>UsernamePasswordAuthenticationFilter</code> 이전에 실행되도록 구성합니다. (첫 번째 인자를 두 번째 인자보다 먼저 실행되도록 설정함)</li>
</ul>
<h1>✅ 사용법</h1>
<blockquote>
<p>테스트를 위해 작성한 임시 코드입니다</p>
</blockquote>
<p><img src="https://prod-files-secure.s3.us-west-2.amazonaws.com/c63dc5ab-327e-4e77-a280-de13ad938aa4/e972f6de-a547-4a32-8653-448573b99dc1/Untitled.png" alt="Untitled"></p>
<p><img src="https://prod-files-secure.s3.us-west-2.amazonaws.com/c63dc5ab-327e-4e77-a280-de13ad938aa4/23737d46-885a-442f-b9bb-53f36e9ef8ea/Untitled.png" alt="Untitled"></p>
<p>해당 경로로 api 요청 시 Response Header에 생성된 jwt token이 첨부되었습니다.</p>
<p>이 토큰을 앞으로 Request Header에 <code>Authorization</code>으로  같이 보내면 됩니다.</p>
<p><img src="https://prod-files-secure.s3.us-west-2.amazonaws.com/c63dc5ab-327e-4e77-a280-de13ad938aa4/c7e20d61-7513-4b4c-93fa-7236293beb1e/Untitled.png" alt="Untitled"></p>
<p>이렇게 !</p>
<!-- notionvc: b538d603-dfc6-43c3-8d19-1db1482ebbc2 --><!--EndFragment-->
</body>
</html># ✅ 기본지식

### **1. 토큰 파싱(Parsing)**

- JWT 토큰은 **`header.payload.signature`** 형태의 세 부분으로 구성됩니다.
- 검증 시 토큰 문자열을 받아서, Base64Url 디코딩을 통해 헤더(header), 페이로드(payload), 그리고 서명(signature) 부분을 분리하고 해석합니다.
    - 헤더는 토큰의 타입(JWT)과 사용된 서명 알고리즘을 명시합니다.
    - 페이로드는 토큰에 담긴 클레임(claims)을 포함하며, 이는 토큰의 발행자, 만료 시간, 주제 등의 정보를 담고 있습니다.

### **2. 서명 검증(Signature Validation)**

- JWT의 서명은 헤더와 페이로드를 합친 문자열을 서명 알고리즘(예: HS256)과 비밀키를 사용하여 생성된 해시 값입니다. 이 서명은 토큰의 무결성과 인증을 보장하는 역할을 합니다.
- **`parseClaimsJws(token)`** 메서드는 제공된 **`secretKey`**를 사용하여 토큰의 서명을 검증합니다. 이 과정에서는 헤더와 페이로드를 다시 합친 후, 토큰에 명시된 서명 알고리즘을 사용하여 해시 값을 생성합니다. 그리고 이 해시 값이 토큰의 서명 부분과 일치하는지 확인합니다.
- 서명이 유효하다면, 토큰이 변조되지 않고, 발행 시 사용된 비밀키로 서명된 것임을 의미합니다. 서명 검증에 실패한다면, 토큰이 손상되었거나 위조된 것으로 간주하고, 예외를 발생시킵니다.

# ✅ 구현

## 📁 application.yml

![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/c63dc5ab-327e-4e77-a280-de13ad938aa4/53a53cb7-ceb0-4be8-9b6d-fd77a8e25315/Untitled.png)

- Jwt 토큰 생성에 사용되는 환경 변수들을 yml 파일에 저장합니다.
- secret_key는 IntelliJ Application 환경 변수 설정에 따로 저장합시다! → [[백엔드 환경 변수](https://www.notion.so/9eb0560f61cd451d8fdf37fe747656ff?pvs=21)](https://www.notion.so/9eb0560f61cd451d8fdf37fe747656ff?pvs=21)

## 📁 JwtProvider

> JWT 토큰을 생성하고, 토큰의 유효성(예: 서명 검증, 만료 시간 확인)을 검증하는 기능을 제공
> 

### 토큰 생성

![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/c63dc5ab-327e-4e77-a280-de13ad938aa4/91976191-a254-4948-a636-e06929ecef69/Untitled.png)

- `subject` : 토큰이 대상으로 하는 사용자를 식별하는 고유 식별자입니다. 이는 토큰이 어떤 사용자에 대한 것인지를 나타내며, 일반적으로 사용자 ID나 이메일 주소와 같은 정보가 사용됩니다.
- `claim` :  토큰 발행자와 사용자 간에 전달되는 정보의 조각을 나타내는 이름-값 쌍입니다.
    - 우리 프로젝트에서 사용하는 claim 정보
        
        
        | key | value |
        | --- | --- |
        | role | SSG / SOCIAL |

### 토큰 검증

![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/c63dc5ab-327e-4e77-a280-de13ad938aa4/9051e78e-1e65-40cd-80d1-3a259c9aec37/Untitled.png)

- `.setSigningKey(secretKey)` : 서버에 설정된 서명키로 토큰을 검증합니다. 만약 유효하지 않다면 `io.jsonwebtoken.security.SignatureException`, `io.jsonwebtoken.ExpiredJwtException` 등 에러가 발생합니다.
    - 주의 // 유효기간은 검증하지 않으므로 별도의 로직을 통해 검증해야 함.
- 만약 다른 로직에서 이미 토큰의 유효성(서명 포함)을 검증했다면, 그 후에는 서명 없이 토큰의 클레임을 안전하게 읽어올 수 있습니다. 하지만, 보안 관점에서는 각각의 메서드나 함수가 독립적으로 토큰의 유효성을 검증하는 것이 좋습니다.

### subject / claim의 value 추출

프로젝트 파일의 `JwtProvider` Class 참고해주세용

**token의 정보를 추출하는 메서드는 유효기간 에러를 처리하는 코드가 별도 작성되어있지 않으므로, `verifyToken(token)` 을 거친 token에만 사용하도록 합시다.**

## 📁 JwtAuthenticationFilter

> HTTP 요청에서 JWT 토큰을 추출하고, **`JwtProvider`**를 사용하여 토큰의 유효성을 검증한 후, 유효한 토큰에 대해 사용자 인증을 수행
> 

### OncePerRequestFilter (참고)

[[[Springboot] OncePerRequestFilter vs GenericFilterBean](https://velog.io/@jmjmjmz732002/Springboot-OncePerRequestFilter-vs-GenericFilterBean)](https://velog.io/@jmjmjmz732002/Springboot-OncePerRequestFilter-vs-GenericFilterBean)

### **`doFilterInternal`**

- HTTP 요청의 헤더에서 JWT 토큰을 추출하고, 이 토큰을 사용하여 사용자의 인증 정보(**`Authentication`**)를 생성합니다. 이 메서드는 요청이 들어올 때마다 실행되며, 유효한 토큰이 있을 경우 해당 사용자의 인증 정보를 **`SecurityContext`**에 저장합니다.

### **`setErrorResponse`**

- 인증 과정에서 예외가 발생했을 때, 클라이언트에게 에러 응답을 보내는 역할을 합니다. 이 메서드는 HTTP 응답의 상태 코드와 에러 메시지를 설정합니다.

### **`getAuthentication`**

- 제공된 사용자 ID와 역할(role)을 기반으로 **`Authentication`** 객체를 생성합니다. 이 객체는 Spring Security의 인증 과정에서 사용자의 인증 정보를 나타냅니다.

## 📁 SecurityConfig

> Spring Security 의 유저 인증 필터 체인에 JwtAuthenticationFilter를 추가합니다.
> 

![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/c63dc5ab-327e-4e77-a280-de13ad938aa4/319f97a7-da2f-4382-bdbc-6de8fb521e14/Untitled.png)

- `addFilterBefore()` : Spring Security 필터 체인에 Jwt 인증 필터를 추가합니다. before로 설정함으로써 `JwtAuthenticationFilter`가 `UsernamePasswordAuthenticationFilter` 이전에 실행되도록 구성합니다. (첫 번째 인자를 두 번째 인자보다 먼저 실행되도록 설정함)

# ✅ 사용법

> 테스트를 위해 작성한 임시 코드입니다
> 

![image](https://github.com/3-isekaiSSG/isekai-be/assets/49335804/ae7f48cc-819f-4115-9276-b26c15ff0101)

![image](https://github.com/3-isekaiSSG/isekai-be/assets/49335804/5d354d55-9de8-4850-bb97-647469c5d9d1)

해당 경로로 api 요청 시 Response Header에 생성된 jwt token이 첨부되었습니다.

이 토큰을 앞으로 Request Header에 `Authorization`으로  같이 보내면 됩니다.

![image](https://github.com/3-isekaiSSG/isekai-be/assets/49335804/1a9a96df-5767-4e57-8b6d-e54d9224264c)

이렇게 !