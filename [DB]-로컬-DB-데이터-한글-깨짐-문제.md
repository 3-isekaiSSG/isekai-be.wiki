# ⚠️ 이슈

테이블 데이터 업로드시 한글 글자 깨지는 문제

![image](https://github.com/3-isekaiSSG/isekai-be/assets/49335804/547e9e9b-9580-43c0-8a52-207a7f4e237d)

기존 데이터 예시

![image](https://github.com/3-isekaiSSG/isekai-be/assets/49335804/03bd952e-53fe-41a9-b6e1-feabd79163f5)

---

# 💡 해결

해결 방법과 해결된 이유에 대해 기술해주세요

### 1. DBeaver 기본 인코딩 변경

![image](https://github.com/3-isekaiSSG/isekai-be/assets/49335804/3c1b1870-926a-4970-8c66-2c72f91aca2a)

메뉴에서 ‘윈도우’ > ‘설정’ > ‘일반’ > ‘작업공간’ 에서 text file encoding을 UTF-8로 변경

---

### 2. dbeaver.ini 설정 파일 옵션 추가

![image](https://github.com/3-isekaiSSG/isekai-be/assets/49335804/a480551a-e0fe-4988-a531-b8c07e294070)

![image](https://github.com/3-isekaiSSG/isekai-be/assets/49335804/e585e928-bd64-4cdd-88a9-693f2e89bee9)

- 설정파일 : C:\Program Files\DBeaver\dbeaver.ini
- 옵션추가 : -Dfile.encoding=UTF-8

---

### 3. dbeaver 실행 파일 수정

![image](https://github.com/3-isekaiSSG/isekai-be/assets/49335804/c52bc044-0134-40de-ae68-7c60ae7edbfd)

기존 : "C:\Program Files\DBeaver\dbeaver.exe" -nl ko

수정 : "C:\Program Files\DBeaver\dbeaver.exe" -nl **ko -vmargs -Dfile.encoding=UTF-8**

---

advanced paste 이용

procut 테이블

![image](https://github.com/3-isekaiSSG/isekai-be/assets/49335804/af831d53-3f22-4faa-b16e-5ed36b2bc2a5)

category_l 테이블

![image](https://github.com/3-isekaiSSG/isekai-be/assets/49335804/b2ba9f16-82fd-463c-a41c-0f1b40f6cd18)

category_m 테이블

![image](https://github.com/3-isekaiSSG/isekai-be/assets/49335804/848dcc07-68f0-4ca3-80ac-60f3e927db97)

category_s 테이블

![image](https://github.com/3-isekaiSSG/isekai-be/assets/49335804/badb40fa-9118-4f16-89ab-0ca07c0113aa)