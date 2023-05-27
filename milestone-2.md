## 업무 내용

### 계약

- 상품권종과 1:n 관계를 가집니다.
- 차후 admin 으로 구현되기에 지금은 mocking 합니다.

### 상품권종

- 상품권과 1:1 관계를 가집니다.
- 차후 admin 으로 구현되기에 지금은 mocking 합니다.

### 상품권

- 능동적인 라이프 사이클을 가집니다.
- 폐기는 차후 admin 으로 구현 됩니다.

## goal

- 상품권 기본 라이프 사이클 구현

### details

- [ ] 상품권종 - voucherProduct
    - [x] domain 구현 
        - [x] 상품권 3종 mocking
        - [x] 단건 조회 기능 구현
    - [x] api 구현 
        - [x] 단건 조회 기능 구현
    - [ ] db 구현
        - [x] store:db-core module 추가
        - [ ] 단건 조회 기능 구현
- [ ] 상품권 - voucher
    - [ ] domain 구현
        - [ ] 발행 
        - [ ] 단건 조회
        - [ ] 발행 취소