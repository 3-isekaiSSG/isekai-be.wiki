```jsx
public interface TotalPurchaseRespository extends JpaRepository<Product, Long> {
    List<TotalPurchase> findTop100ByOrderByCountDesc();
}
```

- findTop100ByOrderByCountDesc() 사용하면 모든 상품 조회 없이 판매량순으로 100개 까지 가져올 수 있음
    - 또는 findFirst를 사용해도 동일