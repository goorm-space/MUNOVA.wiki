# 고도화 Phase1 - RDBMS만 사용하여 동시성 처리

'선착순 쿠폰' 도메인을 개발하고, 점진적으로 고도화를 진행하려고 한다.

1. 이벤트 기간 동안 특정 시간 오픈하며 총 지급 수량을 한정한다.
2. 쿠폰의 지급 수량은 당일 정해진 양을 초과해서는 안된다.
3. 쿠폰은 1인당 1장만 지급한다.

### Coupon

- 유저가 발급받은 쿠폰 Entity

```java

@Entity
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
    Coupon saveCoupon = couponRepository.save(coupon);

    // 쿠폰 재고 차감
    couponDetail.decreaseRemainQuantity();

    return IssueCouponResponse.of(saveCoupon.getId(), saveCoupon.getStatus());
}
```

유저의 쿠폰 중복 발급을 확인하고, 쿠폰을 발급하며, 쿠폰 재고를 차감하는 코드이다.  
쿠폰의 총 발행수량과 남은 수량은 비정규화로 CouponDetail 테이블에 모두 정의해두었는데,  
조회와 비교적 많은 업데이트(재고수량 감소)를 한 테이블에서 이루어진다면 어떤 영향과 성능 이슈가 있는지 궁금했다,  










