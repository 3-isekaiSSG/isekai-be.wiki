<aside>
🚧 **무조건 `@ManyToOne`만 쓰는 것이 좋은 것은 아님. 다만 `@ManyToOne` 관계가 `@OneToMany` 관계에 비해 다루기 더 단순하고, 성능 문제를 일으킬 가능성이 상대적으로 낮다고 한다.**

</aside>

# `@OneToMany`의 한계점

JPA에서 **`@OneToMany`** 관계를 사용하는 것이 반드시 나쁜 것은 아니지만, 몇 가지 주의해야 할 점이 있습니다. 이러한 주의점들이 제대로 관리되지 않을 경우 성능 저하나 예상치 못한 동작으로 이어질 수 있기 때문에, **`@OneToMany`** 관계를 사용할 때는 다음과 같은 이유로 주의가 필요합니다:

1. **N+1 문제**: **`@OneToMany`** 관계를 Lazy Loading으로 설정하면, 연관된 엔티티를 처음 접근할 때마다 추가 쿼리가 실행됩니다. 예를 들어, 부모 엔티티 목록을 조회한 후 각 부모 엔티티에 연관된 자식 엔티티들을 접근할 때, 자식 엔티티를 로드하기 위한 추가 쿼리가 각 부모 엔티티마다 실행되어 성능 저하를 일으킬 수 있습니다.
2. **컬렉션 관리의 복잡성**: **`@OneToMany`** 관계에서는 자식 엔티티의 컬렉션을 관리해야 합니다. 이 컬렉션의 상태를 올바르게 유지하려면, 엔티티 상태 변화에 따른 추가적인 로직 구현이 필요할 수 있습니다. 특히, 컬렉션에서 엔티티를 추가하거나 제거할 때 발생할 수 있는 문제들을 주의해야 합니다.
3. **성능 최적화의 어려움**: 대규모의 자식 엔티티를 가진 **`@OneToMany`** 관계는 성능 최적화가 어려울 수 있습니다. 특히, 자식 엔티티의 수가 많을 경우, 이를 처리하기 위한 메모리 사용량 증가나 쿼리 실행 시간 증가 등의 문제가 발생할 수 있습니다.

# N+1 문제

N+1 문제는 JPA나 Hibernate 같은 ORM(Object-Relational Mapping) 툴을 사용할 때 자주 발생하는 문제 중 하나입니다. 이 문제는 연관된 엔티티를 로드할 때 발생하는 불필요한 쿼리 수의 증가를 말합니다. 여기서 "N"은 원래 실행하려고 했던 쿼리의 수를, "1"은 그 쿼리로 인해 추가적으로 발생하는 쿼리의 수를 의미합니다.

예를 들어, **`Post`** 엔티티와 **`Comment`** 엔티티가 있고, 하나의 **`Post`**에 여러 개의 **`Comment`**가 있을 수 있는 **`@OneToMany`** 관계를 가지고 있다고 가정해 보겠습니다.

```java
javaCopy code
@Entity
public class Post {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    // 다른 필드들...

    @OneToMany(mappedBy = "post", fetch = FetchType.LAZY)
    private List<Comment> comments = new ArrayList<>();
}

@Entity
public class Comment {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    // 다른 필드들...

    @ManyToOne(fetch = FetchType.LAZY)
    @JoinColumn(name = "post_id")
    private Post post;
}

```

여기서 **`Post`** 엔티티의 리스트를 가져오고, 각 **`Post`**에 대해 연관된 **`Comment`**들을 로드하고 싶다고 가정해 봅시다. **`@OneToMany`** 관계가 **`LAZY`** 로딩으로 설정되어 있기 때문에, **`Post`** 엔티티를 로드하는 시점에서는 **`Comment`**들은 로드되지 않습니다. 그러나 실제로 각 **`Post`**의 **`Comment`**들에 접근하려고 하면, 그때서야 **`Comment`**들을 로드하기 위한 추가 쿼리가 실행됩니다.

만약 10개의 **`Post`**가 있고, 각 **`Post`**를 순회하면서 **`Comment`**들을 로드한다면, 최초의 1개의 쿼리(**`Post`** 리스트를 가져오는 쿼리)와 각 **`Post`**에 대한 추가적인 10개의 쿼리(각 **`Post`**의 **`Comment`**들을 로드하기 위한 쿼리)가 실행되어 총 11개의 쿼리가 실행됩니다. 이것이 바로 N+1 문제입니다.