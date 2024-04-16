# 🎟️ Refresh token을 도입할 것인가?

## refresh token의 도입 - 사용자 경험 VS 보안 강화

**[반대측]**

refresh token을 도입하여 access token의 유효 기간을 재발급(연장)한다면, 사용자 경험을 향상시킬 수 있다.

하지만 주기적으로 로그인을 다시 요구하는 상황에 반해 보안 위협은 커질 것이다. (사용자 경험과 보안은 반비례한다.)

refresh token이 탈취당한다면 해커가 이용자의 계정을 계속 사용할 수도 있다.

---

**[찬성측]**

반대로, refresh token이 jwt의 보안 허점을 보완하기 위해 나온 전략이라는 의견도 있는데,

이는 아마도 access token의 유효 기간을 아주 짧게 가져가고, refresh token으로 재발급해주면서 사용자 경험을 어느정도 유지하되, access token이 탈취당했을 시 해커가 토큰을 사용할 수 있는 시간을 제한함으로써 위험 요소를 줄일 수 있기 때문이다.

---

**[나의 생각..]**

같은 기술, 같은 주제를 가지고 이렇게 의견이 갈라지는 이유는 JWT 토큰 자체의 특징에 있다고 생각된다.

(그래서인지, 쿠팡과 SSG.COM의 두 사이트를 살펴보았는데 Session을 사용하는 듯 했다.)

JWT 토큰은 서버에서 사용자의 정보를 갖고 있지 않기 때문에 이런 탈취의 위험을 간과할 수 없다.

refresh token을 탈취당할 위험때문에 사용하지 않는다 쳐도, access token도 탈취당할 수 있지 않은가?

---

**[결론]**

그래서 결론은, 사용자 경험을 위해 refresh token을 당초 계획대로 도입하기로 했다!

그리고 일어날 수 있는 보안 위협을 최대한 미연에 방지하는 법을 알아보기로 했다. (너무 어려운 건 말구..)

# 🎟️ Ver1. WT 토큰 보안 강화

## 고려한 방법

- 사용자 경험을 유지(refresh token 도입)하면서 보안을 강화할 수 있는 방안 고려
    - https 통신 사용 → ㅇㅋ
    - next 서버 사용 → ㅇㅋ
    - refresh token은 서버측:redis
        - 클라이언트에 전송할 때는 HttpOnly + secure 쿠키로 보낸다 ?
            
            ![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/c63dc5ab-327e-4e77-a280-de13ad938aa4/4ae58b2f-a109-41da-8b6b-c8e44199434b/Untitled.png)
            
    - access token 만료 기간을 짧게 가져간다. (10분?)
    - access token이 만료되어 refresh token을 사용해 재발급 시마다 refresh token도 교체하고, 기존 정보를 삭제한다. (refresh token이 탈취당했을 시 긴 만료기간동안 사용하는 것을 방지한다.)
    - 로그아웃 혹은 브라우저 종료 시 정보를 삭제한다.
    

## 실제 적용한 내용

- 다양한 쿠키 옵션을 사용하여 Refresh token을 쿠키로 클라이언트에 전송한다.
    - **`HttpOnly`**와 **`Secure`**
    - `**sameSite : Lax**`
    - `**maxAge**`
- 짧은 유효 기간으로 Access Token, Refresh Token을 관리한다.
- refresh token은 redis 서버에도 저장하여 클라이언트가 보낸 요청과 대조한다.
- access token 재발급 시 refresh token도 갱신하여 자주 교체해주며, 기존 정보는 삭제한다.
- HTTPS 통신의 사용한다. (원래 설정되어 있었음)

```java
// access token -> header - Authorization
HttpHeaders headers = new HttpHeaders();
headers.set("Authorization", createdTokenInfo.getAccessToken());

// refresh token -> header -> set Cookie
ResponseCookie refreshCookie = ResponseCookie.from("refreshToken", createdTokenInfo.getRefreshToken())
        .httpOnly(true)  // JavaScript를 통한 쿠키 접근 차단
        .secure(true) // HTTPS 환경에서만 사용할 경우 true로 설정
        .sameSite("Lax")  // 같은 사이트 내의 요청에서만 쿠키를 전송
        .path("/") // 웹사이트의 전체 경로에서 쿠키 사용
        .maxAge(18000000) // 쿠키의 유효 기간을 설정 (5시간)
        .build();
response.setHeader(HttpHeaders.SET_COOKIE, refreshCookie.toString());
```

```java
// uuid로 redis에 저장된 refresh token - 클라이언트 쿠키의 refresh token 대조
String uuid = getUuid(accessToken);
if (refreshToken == null || !redisService.getRefreshToken(uuid).equals(refreshToken)) {
    throw new CustomException(ErrorCode.NO_AUTHORITY);
}
// 기존 Redis 데이터 삭제, 신규 생성
redisService.deleteRefreshToken(uuid);
```

## 보안 위협에 대응

### **1. Cross-Site Scripting (XSS) 공격**

- **위협**: 공격자가 악성 스크립트를 웹 페이지에 삽입하여 사용자의 토큰을 탈취하는 공격입니다.
- **방어**: **`HttpOnly`** 쿠키 설정으로, JavaScript를 통한 쿠키 접근을 차단하여 XSS 공격으로부터 토큰 탈취를 방지할 수 있습니다.

### **2. Cross-Site Request Forgery (CSRF) 공격**

- **위협**: 사용자가 자신의 의지와는 무관하게 공격자가 의도한 행위(예: 요청)를 하게 만드는 공격입니다.
- **방어**: **`SameSite`** 쿠키 속성 설정으로, CSRF 공격을 방지할 수 있습니다. **`SameSite=Lax`**는 같은 사이트에서만 쿠키를 전송하도록 하여, 사용자가 외부 사이트에서 오는 요청에 의해 인증 토큰이 전송되는 것을 방지합니다.

### **3. Man-In-The-Middle (MITM) 공격**

- **위협**: 공격자가 통신을 중간에서 가로채 데이터를 탈취하거나 조작하는 공격입니다.
- **방어**: HTTPS 통신을 사용함으로써, 데이터 전송 과정에서의 암호화를 통해 MITM 공격을 방지할 수 있습니다.

### **4. 토큰 재사용 공격**

- **위협**: 만료된 토큰이나 탈취된 토큰을 재사용하는 공격입니다.
- **방어**:
    - 짧은 유효 기간의 Access Token 사용과, Refresh Token의 주기적 갱신 및 이전 토큰의 삭제로 재사용 위험을 최소화할 수 있습니다.
    - Redis에 Refresh Token을 저장하여, 서버 측에서 클라이언트로부터 받은 Refresh Token의 유효성을 검증할 수 있습니다. 이는 탈취된 Refresh Token의 재사용을 방지하는 데 도움이 됩니다.

### **5. 클라이언트 측에서 Next.js 서버 사용**

- **도움이 되는 점**: Next.js는 서버 사이드 렌더링을 지원하여, 사용자 인증 정보(예: 토큰)를 서버에서 관리하고 처리할 수 있게 해줍니다. 이는 클라이언트 사이드에서의 토큰 관리를 줄이고, 보안성을 높일 수 있습니다.

# 🎟️ Ver2. Next auth 사용