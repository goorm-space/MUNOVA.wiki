# 고도화 Phase1 - RDBMS만 사용하여 동시성 처리

'선착순 쿠폰' 도메인을 개발하고, 점진적으로 고도화를 진행하려고 한다.

1. 이벤트 기간 동안 특정 시간 오픈하며 총 지급 수량을 한정한다.
2. 쿠폰의 지급 수량은 당일 정해진 양을 초과해서는 안된다.
3. 쿠폰은 1인당 1장만 지급한다.

### Coupon

- 유저가 발급받은 쿠폰 Entity

```java

@Entity
@Table(uniqueConstraints = {
        @UniqueConstraint(columnNames = {"memberId", "coupon_detail_id"})
})
public class Coupon extends BaseEntity {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    @Column(name = "coupon_id")
    private Long id;

    private Long memberId;

    @Enumerated(EnumType.STRING)
    private CouponStatus status;

    @ManyToOne(fetch = FetchType.LAZY)
    @JoinColumn(name = "coupon_detail_id")
    private CouponDetail couponDetail;

    private LocalDateTime usedAt;
}
```

### CouponDetail

- 관리자가 등록한 '선착순 쿠폰' Entity

```java

@Entity
public class CouponDetail extends BaseEntity {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    @Column(name = "coupon_detail_id")
    private Long id;

    // 발행 수량
    private Long quantity;

    // 남은 수량
    private Long remainQuantity;

    // 쿠폰명
    private String couponName;

    // 할인 정책
    @Embedded
    private DiscountPolicy discountPolicy;

    // 발행 담당 관리자
    private Long publisherId;

    // 발행일자
    private LocalDateTime publishedAt;

    // 만료일자
    private LocalDateTime expiredAt;
}

@Embeddable
public class DiscountPolicy {

    // 쿠폰타입 (PERCENT, FIXED)
    @Enumerated(EnumType.STRING)
    private CouponType couponType;

    // 할인율 또는 할인금액
    // CouponType PERCENT: 5(%)
    // CouponType FIXED: 5000(원)
    private Long discountAmount;

    // 최대 할인 금액
    @Builder.Default
    @ColumnDefault("0")
    private Long maxDiscountAmount = 0L;

    // 최소 결제 금액
    @Builder.Default
    @ColumnDefault("0")
    private Long minPaymentAmount = 0L;
}
```

## 구현부

- 멀티스레드 환경을 전혀 고려하지 않은 쿠폰 발급 코드의 예시이다.

```java

@Override
@Transactional
public IssueCouponResponse issueCoupon(IssueCouponRequest issueCouponRequest) {
    Long memberId = issueCouponRequest.memberId();
    Long couponDetailId = issueCouponRequest.couponDetailId();

    // 쿠폰 중복 발급 확인
    if (couponRepository.existsByMemberIdAndCouponDetailId(memberId, couponDetailId)) {
        throw CouponException.duplicateIssueException();
    }

    CouponDetail couponDetail = couponDetailRepository.findById(couponDetailId)
            .orElseThrow(CouponException::notFoundException);

    // 발행일자 이전에 발급 요청시 예외
    couponDetail.validatePublished();

    // 쿠폰 발급
    Coupon coupon = Coupon.issuedCoupon(memberId, couponDetail);
    couponRepository.save(coupon);

    // 쿠폰 재고 차감
    couponDetail.decreaseRemainQuantity();

    return IssueCouponResponse.of(coupon.getId(), coupon.getStatus());
}
```

유저의 쿠폰 중복 발급을 확인하고, 쿠폰을 발급하며, 쿠폰 재고를 차감하는 코드이다.  
쿠폰의 총 발행수량과 남은 수량은 비정규화로 CouponDetail 테이블에 모두 정의해두었는데,  
조회와 비교적 많은 업데이트(재고수량 감소)를 한 테이블에서 이루어진다면 어떤 영향과 성능 이슈가 있는지 궁금했다,

## 동시성 문제 및 데드락 발생

2개 이상의 스레드로 테스트코드를 돌려봤더니 바로 데드락이 발생했다.  
또한 데이터도 남은 재고 수량, 상태 변경 등 의도한대로 전혀 업데이트 되지 못했다.

```text
could not execute statement [Deadlock found when trying to get lock; try restarting transaction] [update coupon_detail set ~~~
Deadlock found when trying to get lock; try restarting transaction

o.h.engine.jdbc.spi.SqlExceptionHelper   : SQL Error: 1213, SQLState: 40001
o.h.engine.jdbc.spi.SqlExceptionHelper   : Deadlock found when trying to get lock; try restarting transaction
```

멀티스레드 환경을 고려하지 않은 코드이기 때문에 모든 부분에서 동시성 이슈가 있다.

### 문제점 1

```java
// 쿠폰 중복 발급 확인
if (couponRepository.existsByMemberIdAndCouponDetailId(memberId, couponDetailId)) {
    throw CouponException.duplicateIssueException();
}
```

- 여러 스레드가 거의 동시에 같은 회원에 대해 같은 쿠폰 발급을 시도할 때, 중복 발급 확인 조회 시점에는 발급되지 않은 상태라 중복 체크를 통과한다.
- 이후 여러 스레드 모두 쿠폰을 발급해 중복 발급이 발생할 수 있다.

### 문제점 2

```java
// 쿠폰 재고 차감
couponDetail.decreaseRemainQuantity();
```

- 쿠폰 재고를 여러 스레드가 동시에 읽고 차감할 경우, 나중에 차감된 값으로 다시 업데이트 될 수도 있음.
- 즉, 재고차감이 올바르게 되지 않는다.

### 문제점 3
1. Thread 1, 2 동시 작업
- `couponDetailRepository.findById` 조회시 데이터베이스에선 공유락(Shared Lock)을 걸고 select 쿼리를 날린다.  
이때 다른 트랜잭션도 똑같이 공유 락을 획득하여 읽기 작업이 가능하다. 
- 따라서 현재 Thread 1, 2 모두 공유락이 걸려있는 상태이다.
2. UPDATE문 실행 후 FLUSH 시점에 Thread1, 2 교착상태 발생
- `couponDetail.decreaseRemainQuantity`에서 쿠폰 재고 차감
- `issueCoupon` 종료 후 dirty-check로 인한 update문 실행. 데이터베이스에선 베타락(Exclusive Lock)을 걸고 UPDATE문을 실행해야한다. 
- 베타락이 걸려있을 경우 타 트랜잭션은 공유락, 베타락 둘다 획득할 수 없는 상태가 된다.  
하지만 Thread 1,2가 서로 공유락을 가지고 베타락을 획득하기 위해, 서로의 락이 해제될 때 까지 무한정 대기한다.
- 데드락 발생! 

  
  
해결법 작성 예정