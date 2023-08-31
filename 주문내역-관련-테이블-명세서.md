# `t_order` : 주문내역 테이블
| Column Name      | Data Type      | Nullable | Default       | Comments              |
|------------------|----------------|----------|---------------|-----------------------|
| id               | BIGINT(20)     | NO       | AUTO_INCREMENT | 고유한 ID              |
| created_time     | DATETIME       | YES      | NULL          | 생성 시간              |
| last_modified_time | DATETIME     | YES      | NULL          | 마지막 수정 시간       |
| coupon           | VARCHAR(255)   | YES      | NULL          | 쿠폰                  |
| order_history    | LONGTEXT       | YES      | NULL          | 주문 이력              |
| status           | INT(11)        | YES      | NULL          | 상태                  |
| total_price      | BIGINT(20)     | YES      | NULL          | 총 가격               |
| user_address_id  | BIGINT(20)     | YES      | NULL          | 사용자 주소 ID         |