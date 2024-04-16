# **클래스 레벨에 `@Builder`를 적용할 경우:**

```java

import lombok.Builder;

@Builder
public class Entity {
    private String field1;
    private String field2;
    // 기타 필드...
}

```

- **`@Builder`** 어노테이션을 클래스 레벨에 적용하면, Lombok은 해당 엔티티 클래스의 모든 필드를 포함하는 빌더 클래스를 자동으로 생성합니다.
- 이 방식은 클래스의 모든 필드에 대해 빌더 패턴을 적용할 때 간편합니다.
- 클래스의 모든 필드를 포함하는 기본 생성자가 필요 없는 경우, 특히 유용합니다.

# **생성자에 `@Builder`를 적용할 경우:**

```java

import lombok.Builder;

public class Entity {
    private String field1;
    private String field2;

    @Builder
    public Entity(String field1, String field2) {
        this.field1 = field1;
        this.field2 = field2;
    }
}

```

- **`@Builder`** 어노테이션을 특정 생성자에 적용하면, Lombok은 그 생성자의 매개변수를 포함하는 빌더 클래스를 생성합니다.
- 이 방식을 사용하면, 특정 필드에 대해서만 빌더 패턴을 적용하고 싶을 때 유용합니다. 즉, 엔티티의 일부 필드만을 초기화하는 빌더를 만들고 싶을 때 사용할 수 있습니다.
- 생성자 레벨에서 **`@Builder`**를 사용하면 더 세밀한 제어가 가능해집니다. 예를 들어, 특정 필드에 대한 초기화 로직을 커스터마이징하거나, 필수적인 필드만 빌더를 통해 설정하도록 할 수 있습니다.

# **생성자에 `@Builder` 적용 시 편리한 점**

1. **기본값 설정**: 특정 필드에 기본값을 설정해야 할 경우, 생성자 내에서 이를 명시적으로 할당할 수 있습니다. **`@Builder`**를 생성자에 적용하면, 빌더 패턴을 사용하는 동안에도 이러한 기본값들이 적용됩니다.
2. **필드 검증 로직 적용**: 객체 생성 시 특정 필드에 대한 검증 로직이 필요한 경우, 생성자 내에 해당 로직을 포함시킬 수 있습니다. 이렇게 하면 빌더를 통해 객체가 생성될 때 자동으로 검증 로직이 실행됩니다.
3. **특정 필드에 대한 빌더 사용 제한**: 모든 필드가 아닌 특정 필드에 대해서만 빌더 패턴을 적용하고 싶은 경우, 생성자에 **`@Builder`**를 적용하고 필요한 필드만 매개변수로 받을 수 있습니다. 이 방법을 통해 빌더 사용 시 초기화해야 할 필드를 명확히 지정할 수 있습니다.

### **예시: 기본값 설정 및 필드 검증**

```java

public class Product {
    private final String name;
    private final int stockQuantity;
    private final BigDecimal price;
    private final boolean inStock;

    @Builder
    public Product(String name, int stockQuantity, BigDecimal price) {
        this.name = name;
        this.stockQuantity = stockQuantity;
        this.price = price;
        this.inStock = stockQuantity > 0; // 기본값 설정 및 간단한 검증 로직 적용

        // 필드 검증 로직 예시
        if (price.compareTo(BigDecimal.ZERO) <= 0) {
            throw new IllegalArgumentException("Price must be greater than zero.");
        }
    }
}

```

이 예시에서는 **`Product`** 클래스의 객체가 생성될 때 **`inStock`** 필드에 대한 기본값을 설정하고 있으며, **`price`** 필드에 대한 간단한 검증 로직을 포함하고 있습니다. 빌더 패턴을 사용하여 **`Product`** 객체를 생성하더라도, 이러한 로직들이 적용됩니다.

결론적으로, **`@Builder`**를 생성자에 적용하는 것은 객체 생성 시 필드에 대한 기본값 설정, 필드 검증 등의 추가적인 로직을 포함시킬 수 있어 유연성과 안정성을 높이는 데 도움이 됩니다.