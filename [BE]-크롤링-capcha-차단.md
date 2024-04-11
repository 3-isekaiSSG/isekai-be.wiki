# ⚠️ 이슈

### CAPCHA 예시

![image](https://github.com/3-isekaiSSG/isekai-be/assets/49335804/b6050caf-533e-4a63-b575-fe5275034075)


- 웹 사이트에서 크롤링을 시도할 때, 해당 사이트에서 접근을 제한하는 경우가 있습니다. 이는 웹 사이트의 보안과 개인정보 보호를 위한 조치입니다.

![image](https://github.com/3-isekaiSSG/isekai-be/assets/49335804/010b2c33-1870-49bf-a1d7-50f96aa08bdd)

이러한 메시지는 해당 웹사이트에서 자동화된 요청을 감지하고 방어하기 위해 캡차를 도입한 것입니다. 캡차는 봇이 아닌 인간 사용자인지 확인하기 위한 보안 메커니즘이며, 자동화된 크롤링을 방지하기 위해 적용되어 있습니다.

### [[m.ssg.com/robots](http://m.ssg.com/robots)](http://m.ssg.com/robots)  그리고 [m.ssg.com/sitemap.xml](http://m.ssg.com/sitemap.xml)

![image](https://github.com/3-isekaiSSG/isekai-be/assets/49335804/7dda2003-8dc8-4a19-ab9b-db2f3890ab3e)

![image](https://github.com/3-isekaiSSG/isekai-be/assets/49335804/52857f99-4e74-43d0-91fc-853216abf3ef)

- User-agent: *Disallow: /

이 부분은 모든 검색 엔진(User-agent)이 웹 사이트의 모든 페이지(Disallow: /)를 크롤링하지 못하도록 하는 것입니다. 즉, 이 웹 사이트는 모든 검색 엔진의 크롤링을 허용하지 않습니다.

---

# 💡 해결

해결 방법과 해결된 이유에 대해 기술해주세요

### 시도1 _ VPN 우회 ⇒ 💥

![image](https://github.com/3-isekaiSSG/isekai-be/assets/49335804/f8b86c73-7460-4fce-bc3a-ea619992ab09)

- 우회해서 크롤링 시도해도 capchar에 걸림

### 시도2 sleep 코드 이용

![image](https://github.com/3-isekaiSSG/isekai-be/assets/49335804/31e1eb0b-b6a8-46f1-bfad-2c7ab2a88c32)

- 서버에 요청을 보내는 간격을 조절하여 서버의 부하를 줄이기 위해서 사용
- 크롤링을 할 때는 서버의 부하를 고려하여 적절한 간격으로 요청을 보내는 것이 중요함
- 너무 짧은 간격으로 요청을 보내면 서버에 부하를 줄 수 있으며, 너무 긴 간격으로 요청을 보내면 원하는 데이터를 빠르게 수집하지 못할 수 있음
- 크롤링을 할 때는 서버의 상태를 확인하고, 상황에 따라 적절한 간격으로 요청을 보내는 것이 좋음
- 크롤링 테스트 시 안전하게 5~10초 대기 주고 시도 해볼것