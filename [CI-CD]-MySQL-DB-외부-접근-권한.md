# ⚠️ 이슈

`[localhost:3306](http://localhost:3306)` 이 아닌 서로 다른 ip에서의 MySQL 접근에서 문제가 있었다.

---

# 💡 해결

MySQL의 `user` 테이블에서는 사용자를 관리할 수 있다.

![image](https://github.com/3-isekaiSSG/isekai-be/assets/49335804/d7e6d02a-423e-4d5f-a38a-dcd2f9621978)

현재 우리 DB에 있는 user 목록을 보여준다.

`user` 필드는 username, `host` 필드는 접근하는 IP (`%`는 모든 위치에서 접근 가능을 뜻함)

`'username'@'host'` 와 같이 표현하는데, 아래와 같이 해당 user에 대한 접근 권한을 열어주어야 한다.

```docker
**mysql> create user userid@localhost identified by '비밀번호';**
```

사용할 username과 password로 user를 생성한다.

```docker
**mysql> grant all on *.* to 'isekai'@'%';**
Query OK, 0 rows affected, 1 warning (0.00 sec)
**mysql> flush privileges;**
Query OK, 0 rows affected (0.01 sec)
```

모든 위치에서 접근하는 `isekai` 라는 user에게 DB의 모든 테이블에 대한 모든 권한을 허용하고, 이를 적용 시킨다는 명령어이다.

모든 것을 허용하는 것 보다는 해당 ip, 테이블, 권한 옵션을 커스텀하는 것이 좋겠지만…

아무튼 편의를 위해 다 개방함 ㅎ

### 출처

[[MySQL 사용자 조회, 생성, 제거, 권한부여](https://velog.io/@eigenkyeong/MySQL-%EC%82%AC%EC%9A%A9%EC%9E%90-%EC%A1%B0%ED%9A%8C-%EC%83%9D%EC%84%B1-%EC%A0%9C%EA%B1%B0-%EA%B6%8C%ED%95%9C%EB%B6%80%EC%97%AC)](https://velog.io/@eigenkyeong/MySQL-사용자-조회-생성-제거-권한부여)