# API 설계

> api를 요청하는 주체를 중심으로 api를 정리해봤습니다!

# User

| method | url                | params | data | 설명                 |
| ------ | ------------------ | ------ | ---- | -------------------- |
| GET    | /login             |        |      | oauth로그인 요청,  쿠키 등록, 유저 잔고 및 거스름돈 현황 줌 |
| GET    | /logout            |        |      | 쿠키 삭제          |
| PATCH  | /product/:id/order |        |      | 특정 제품 주문하기 |
| GET    | /products          |        |      | 제품들 가져오기    |

### GET: /login

일반 유저

- 잔고 및 거스름돈 현황

매니저:

- 서비스의 전체의 잔고 및 거스름돈 현황

### GET: /products

### PATCH: /product/:id/order

선택한 상품 주문하기

# Manager

| method | url                     | params | data | 설명                           |
| ------ | ----------------------- | ------ | ---- | ------------------------------ |
| PATCH  | /products/:id/add       |        |      | 매니저가 제품 수량 추가      |
| PATCH  | /products/:id/substract |        |      | 매니저가 제품 수량 빼기      |
| PATCH  | /balance/:id/add        |        |      | 매지너가 특정 잔돈 수량 추가 |
| PATCH  | /balance/:id/substract  |        |      | 매지너가 특정 잔돈 수량 빼기 |

### PATCH: /manager/balance/:id/add

### PATCH: /manager/balance/:id/substract

### PATCH: /products/:id/add

### PATCH: /products/:id/substract
