- 상품 테이블 초안
    
    ![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/c63dc5ab-327e-4e77-a280-de13ad938aa4/2b519ea5-b19c-4f48-8426-c33d3877fca3/Untitled.png)
    
    - 상품table에 전체 data를 저장하고 구분 코드(tinyint) `delivery` 를 두어 쓱배송과 택배배송을 구분했다.
    - 문제점
        - 전체 data에서 쓱배송 list만 조회하려 할 때 필터링 작업이 필요하다.
        - 생각보다 배송유형에 따라 다른 비즈니스 로직이 많을 것 같다.. → 필터링 작업 증가😶‍🌫️
- 배송유형에 따른 (쓱배송/택배배송) 상품 테이블 분리를 고민했다.
    - 문제점
        - 전체 data에 대한 조회가 필요할 때, 2개의 테이블에 대해 2번의 조회가 일어나고 data들을 합치는 작업이 필요하다.
        - 상황에 따라 과도하게 table join이 일어날 수 있다.

---

# 💡 해결

- 해결방법 : 강사님께 여쭤보았다ㅎ
- **바뀌는 정책에 따라 객체 entity는 변경되지 않는 편이 좋다.**
    - 쓱배송, 택배배송은 정책에 해당한다.
    - ex) 판매사에서 상품을 올려놓고 택배배송에서 쓱배송으로 변경할 수도 있다. 이 때 상품 객체는 최대한 변경하지 않는 것이 좋다.
- 배송유형은 상품 domain과는 구분되기 때문에 분리하는 것이 좋다.
- 변경 후 table 구조

![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/c63dc5ab-327e-4e77-a280-de13ad938aa4/3884bc14-bdc8-48ea-850b-fe30617f6234/Untitled.png)

- 배송유형을 하나의 객체로 보고, 상품 entity와 구분했다.
- 배송유형(`delivery_type`)과 상품(`product`)을 연결하는 중계테이블을 두었다. (`product_delivery_type`)
    - 중계테이블에는 index(pk)만 저장하기 때문에, 검색면에서 이득
    - 정책이 바뀌었을 때에도 객체 테이블은 건들지 않고, 중계테이블만 조정하여 상품의 배송유형 전환을 쉽게 할 수 있다.