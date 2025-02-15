## 📌7. JPA

🔹 7.1 EnumType

✅ `EnumType.STRING` 로 통일

`EnumType.ORDINAL` 을 사용할 경우, enum 값의 순서(index)가 저장되는데, enum에 새로운 값이 추가되거나 순서가 변경되면 기존 데이터의 의미가 바뀌는 문제가 발생

```java
@Entity
public class User {

    @Enumerated(EnumType.STRING)
    private UserRole role;

}
```

🔹 7.2 FetchType

✅ `fetchJoin` 으로 해결하기

`@OnetoOne`,`@ManytoOne` FetchType 기본 설정이 즉시 로딩으로 되어있는데 **직접** 모두 지연 로딩으로 통일 시키기 → N+1 문제 방지 위해

```java
@Entity
public class Order {

    @ManyToOne(fetch = FetchType.LAZY) // Lazy로 설정
    @JoinColumn(name = "customer_id")
    private Customer customer;

}

@Entity
public class User {

    @OneToOne(fetch = FetchType.LAZY) // Lazy로 설정
    @JoinColumn(name = "profile_id")
    private Profile profile;

}
```

## 📌8. 검증

🔹 8.1 DTO (Validation 중심)

클라이언트 요청 데이터의 유효성을 검증하는 데 초점

```java

@Data
public class UserDto {

    @NotBlank(message = "이름은 필수 입력 값입니다.")
    @Size(max = 50, message = "이름은 최대 50자까지 입력 가능합니다.")
    private String name;

    @NotBlank(message = "이메일은 필수 입력 값입니다.")
    @Email(message = "올바른 이메일 형식이어야 합니다.")
    private String email;

}`
```

🔹 8.2 Entity (데이터베이스 제약 중심)

데이터 무결성을 보장하기 위해 컬럼 제약 조건을 설정

```java
@Entity
public class User {

    @Id
    @GeneratedValue
    private Long id;

    @Column(nullable = false, length = 50) // 데이터베이스 컬럼 제약 조건
    private String name;

    @Column(nullable = false, unique = true)
    private String email;

}
```

## 📌9. Querydsl

| **메서드**           | **상태** | **설명**                                                                 |
| -------------------- | -------- | ------------------------------------------------------------------------ |
| **`fetchResults()`** | ❌       | 페이징 처리 및 전체 카운트를 한 번에 가져오지만 성능 문제로 인해 비권장. |
| **`fetchCount()`**   | ❌       | 전체 결과 수를 가져오지만 복잡한 쿼리에 적합하지 않아 비권장.            |
| **`fetch()`**        | ✅       | 결과 리스트를 반환하는 기본 메서드로 여전히 권장됨.                      |
| **`fetchOne()`**     | ✅       | 단일 결과를 반환하며, 여러 개의 결과가 나오면 예외 발생.                 |
| **`fetchFirst()`**   | ✅       | 첫 번째 결과만 반환하며, 내부적으로 SQL의 LIMIT 1을 활용함.              |
| **`iterate()`**      | ✅       | 반복자(iterator)를 반환하며 대량 데이터 처리에 유용함.                   |

```java
List<Member> content = queryFactory
    .selectFrom(member)
    .where(member.username.contains("test"))
    .offset(pageable.getOffset())
    .limit(pageable.getPageSize())
    .fetch();

// 전체 카운트 조회
long total = queryFactory
    .select(member.count())
    .from(member)
    .where(member.username.contains("test"))
    .fetchOne();



// 따로따로 조회하여 Page 객체 생성
return new PageImpl<>(content, pageable, total);
```
