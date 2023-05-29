## goal

> 상품권 라이프 사이클

- 발행: 상품권의 최초 상태 입니다.
    - 발행된 상품권은 총 계약금액을 초과할 수 없습니다.
- 사용가능: 발행된 상품권을 지급함으로서 상태가 변경 됩니다.
    - 상품권은 사용가능 상태가 될 때부터 1년의 유효기간이 정해집니다.
- 사용불가: 발행/사용가능한 상품권을 사용불가 시킴으로서 상태가 변경 됩니다.
    - 정상 폐기, admin 폐기, 망취소 폐기
- 사용완료: 사용가능한 상품권을 사용함으로서 상태가 변경 됩니다.
- 만료됨: 유효기간이 지난 상품권 입니다.
- 발행된 상품권은 수정할 수 없습니다.

## details

- [ ] 발행 - ISSUED
    - [ ] domain-core 구현
    - [ ] core-api 구현
- [ ] 사용가능 - USABLE
    - [ ] domain-core 구현
    - [ ] core-api 구현
- [ ] 사용불가 - UNUSABLE
    - [ ] domain-core 구현
    - [ ] core-api 구현
- [ ] 사용완료 - USED
    - [ ] domain-core 구현
    - [ ] core-api 구현
- [ ] 만료 - EXPIRED
    - [ ] domain-core 구현

## self review

- [API 설계 및 상태 네이밍 레퍼런스](https://api-examples.voucherify.io/#1a3079b0-c7f5-449c-b61b-12a46a181804)