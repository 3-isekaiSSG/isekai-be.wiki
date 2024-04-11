# ⚠️ 이슈

![image](https://github.com/3-isekaiSSG/isekai-be/assets/49335804/37a5c2e9-a333-4ab1-b039-66da7962c446)

![image](https://github.com/3-isekaiSSG/isekai-be/assets/49335804/d2368641-b16f-4ac1-a912-5489da467d3b)

![image](https://github.com/3-isekaiSSG/isekai-be/assets/49335804/c0d9b8c6-0fc4-4e87-be92-544618390635)

<aside>
🚨 **오류 내용**

io.jsonwebtoken.security.WeakKeyException: **The signing key's size is 48 bits** which is not secure enough for the HS256 algorithm.  The JWT JWA Specification (RFC 7518, Section 3.2) states **that keys used with HS256 MUST have a size >= 256 bits** (the key size must be greater than or equal to the hash output size).  Consider using the io.jsonwebtoken.security.Keys class's '(SignatureAlgorithm.HS256)' method to create a key guaranteed to be secure enough for HS256.  See https://tools.ietf.org/html/rfc7518#section-3.2 for more information.

</aside>

JWT 서명키의 사이즈가 48bit로 HS256 알고리즘을 사용하기에 보안이 충분하지 않다.

HS256 알고리즘과 사용되는 키의 크기는 256bit보다 크거나 같아야 한다.

---

# 💡 해결 방법 및 이유

- **서명키의 문자열 길이를 충분히 크게 설정해주었더니 해결되었다.**
    - ex) `isekai` → `idkSjkdd2398ld9d92kdf902ekr93dfk`
    - 이유: HS256 알고리즘을 사용할 때는 최소 256비트(32바이트) 크기의 키를 사용해야 한다.
- 참고) 오류 메세지에서 `SignatureAlgorithm.HS256` 메서드를 추천
    
    ![image](https://github.com/3-isekaiSSG/isekai-be/assets/49335804/a3a29023-ea3b-4cec-90c6-901b04f944c3)

    
    - 이 메서드는 충분히 안전한 길이와 무작위성을 가진 키를 생성해 준다. 따라서 안전한 키 생성 메커니즘이므로 사용이 권장되고 있다.
- `SignatureAlgorithm.HS256`를 사용해보려고 했지만, Application 실행 시 매번 서명키가 갱신되기 때문에 따로 저장해놓을 공간이 필요하므로 우리 프로젝트에는 맞지 않는다고 생각돼서 그냥 서명키의 길이만 충분히 길게 지정하는 것으로 결정했다 ~!