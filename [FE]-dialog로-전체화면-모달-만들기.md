# ⚠️ 이슈

최대한 시멘틱태그를 사용하기 위해 div보다는 dialog로 모달을 만들려고 한다.

그런데 아무리 조정해도 전체화면이 되지 않는다.

![image](https://github.com/3-isekaiSSG/isekai-be/assets/49335804/e6266b63-08a5-4858-b4b5-3548a3f5ba0e)

---

# 💡 해결

1. 일단, dialog를 사용했을 때 자동으로 생성되는 backdrop을 없앴다.
    
    ```css
    .modal::backdrop {
      display: none;
    }
    ```
    
    바꾸고 보니 backdrop의 역할은 dialog의 뒤에 살짝 어두운 효과를 자동으로 주는 것이었다.
    
    해결은 아직 안되었지만, 필요없으니 none으로 설정
    
2. max-width, max-hight를 조절한다.
    
    스택오버플로우가 날 도와줬다.
    
    https://stackoverflow.com/questions/46034619/angular-material-2-how-to-overwrite-dialog-max-width-to-100vw
    
    dialog 태그는 max-width와 max-hight가 80%로 고정된 상태이다.
    
    !important를 사용해서 강제로 100%로 만든다.
    
    ```css
    .modal {
      padding: auto;
      margin: auto;
    
      width: 100%;
      max-width: 100% !important;
      height: 100%;
      max-height: 100% !important;
    ...
    ```
    
    ![image](https://github.com/3-isekaiSSG/isekai-be/assets/49335804/9a9dc87b-8ea6-4729-b599-e7ec5150450c)
    
    전체화면 해결!