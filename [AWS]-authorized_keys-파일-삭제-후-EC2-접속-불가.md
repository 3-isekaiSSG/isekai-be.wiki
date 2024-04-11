# ⚠️ 이슈

EC2 인스턴스를 생성하면, `~/.ssh` 경로에 `authorized_keys` 라는 파일이 있다.

![image](https://github.com/3-isekaiSSG/isekai-be/assets/49335804/0160635d-eeb1-45f9-83e4-586ba6527fff)

배포 과정 이것 저것 시도하다 이 파일을 삭제한 후 EC2 인스턴스에 접속할 수 없었다.

`vim` 명령어로 내용을 수정할 수 있는데(~~하지마~~), 들어가보면 `authorized_keys` 파일은 EC2 인스턴스에 설정된 **키 페어**의 공개키 정보를 담고 있다.

![image](https://github.com/3-isekaiSSG/isekai-be/assets/49335804/a7fd7f7c-7b89-4054-aa60-3de0e48629f1)

EC2 생성 시 받은 pem키(개인키)를 사용해서 서버에 접속할 때, 인증을 위해 있는 파일인 것 같다.

아무튼 나는 이 파일을 지웠으니 EC2 서버에 접속할 수 없는 게 당연했다 ㅠ0ㅠ

---

# 💡 해결

### 선제 조건

이슈를 해결하기 위해서는 아무튼 원래 인스턴스에 접속해서 `authorized_keys` 파일을 다시 만들어야한다.

그러므로 지금 ssh 키로는 접속할 수 없지만, 서버에 접속할 수 있는 다른 방법이 있어야 한다.

나의 경우는 다행히도 AWS 웹사이트를 통해 서버에 접속할 수 있었다.

접속 방법은 다음과 같다. 

AWS 루트 계정으로 로그인하여 인스턴스 연결 페이지로 들어간다.

![image](https://github.com/3-isekaiSSG/isekai-be/assets/49335804/5fc30f88-0417-4bb9-acec-07a8943fd6cd)

EC2 인스턴스 연결 탭에서 연결 시도를 했을 때, 

![image](https://github.com/3-isekaiSSG/isekai-be/assets/49335804/1ba29468-08bb-4362-adc6-ca16f9bcf019)

이런 콘솔이 뜬다면 웹사이트를 통해 서버 접속에 성공한 것이다.

이제 여기서 `authorized_keys` 에 접근하거나, 새로 생성할 수 있다!!!!

### 해결 방법 - 키 페어 교체

이제 새로 키 페어를 발급받아서 원래 키 페어를 새로운 것으로 대체해 줄 것이다.

1. 먼저 키 페어를 새로 발급 받는다.
2. 공개 키 정보를 확인하기 위해 인스턴스를 하나 새로 생성하고, 새로운 키 페어를 연결한다.
3. 새로운 서버는 새로운 키 페어로 접근할 수 있다. 접속한 후 `authorized_keys` 를 열어서 새로운 키의 공개키 정보를 복사해둔다. 경로는 `~/.ssh` 
4. AWS 웹 콘솔로 원래 EC2 서버에 접근해서 `authorized_keys` 파일을 복구한다.
    1. `vim authorized_keys` 로 파일 편집 모드에 들어간다.
    2. 복사해놨던 새로운 키페어의 공개키 정보를 붙여넣는다.
5. AWS 인스턴스 설정에서도 원래 인스턴스에 연결된 키페어를 바꿔준다.
    
    ![image](https://github.com/3-isekaiSSG/isekai-be/assets/49335804/ccf415bb-a52a-460f-be57-1f76a980280f)
    
    (아무리봐도 안 바뀐 것 같은데 바뀌어있음;)
    
6. 복구를 위해 생성했던 인스턴스는 이제 필요없으니 삭제해준다! (종료)
7. 새로운 키페어가 있는 폴더에서 원래 인스턴스에 접속해보면
    
    `ssh -i [새로운 키페어] ubuntu@[EC2 IP]8`
    

![image](https://github.com/3-isekaiSSG/isekai-be/assets/49335804/edc5fce9-06ff-4365-a45c-e67087ab6bbe)

1. 성공 ^ㅇ^!

authorized_keys 파일은 절대 건들지 말자…….