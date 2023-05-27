## goal

> 상품권 라이프 사이클 구현

- 제휴사과 계약은 1:n 관계를 가집니다.
- 계약과 상품권종은 1:n 관계를 가집니다.
- 상품권종과 상품권은 1:1 관계를 가집니다.
- 상품권 발행시 계약정보를 검증합니다.

### details

- [x] store:db-core module 추가
- [ ] 계약 - contract
- [x] 상품권종 - voucherProduct
    - [x] 단건 조회
        - [x] domain 구현 
            - [x] 상품권 3종 mocking
        - [x] api 구현 
- [ ] 상품권 - voucher
    - [ ] 발행 
    - [ ] 단건 조회
    - [ ] 발행 취소