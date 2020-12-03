
# API Documentation

**:warning: 꾸준히 업데이트 중입니다 :warning:**

> API 개발할 때마다 요청 변수(서브 쿼리 내용), reqeust body, response, status, 요청문 샘플을 적어주기

###  Summary

#### [Login]()

| Method   | URI      | Description |
| -------- | -------- | ----------- |
| GET | api/login/naver | Naver OAuth를 활용한 회원의 로그인 |

#### [Accountbook]()

| Method   | URI      | Description |
| -------- | -------- | ----------- |
| POST     | api/accountbooks | 가계부 생성 |
| GET      | api/accountbooks | 유저가 소유한 가계부 목록 조회 |
| PATCH    | api/accountbooks/:accountbook_id | 관리자가 수행하는 가계부 설정 수정 |
| PATCH    | api/accountbooks/:accountbook_id | 일반구성원이 수행하는 가계부 표지 수정 |
| DELETE   | api/accountbooks/:id | 가계부 삭제 |

#### [Social]()

| Method   | URI      | Description |
| -------- | -------- | ----------- |
| POST     | api/social | 가계부에 구성원을 추가  |
| GET      | api/social/users/?accountbook_id | 가계부에 있는 유저 목록 조회 |
| GET      | api/social/?user_email | email을 통해서 특정 유저 조회 |
| PATCH    | api/social | 특정 구성원에게 관리자 권한 부여 |
| DELETE   | api/social/?user_id | 가계부 내 특정 유저를 추방 |

#### [Accountbook Transaction]()

| Method   | URI      | Description |
| -------- | -------- | ----------- |
| POST     | api/transactions/income | 가계부 수입 내역 생성 |
| POST     | api/transactions/expenditure | 가계부 지출 내역 생성 |
| POST     | api/transactions/income/text-parsing | 수입 관련 SMS/MMS 내용을 적절하게 파싱 |
| POST     | api/transactions/expenditure/text-parsing | 지출 관련 SMS/MMS 내용을 적절하게 파싱 |
| GET      | api/transacions?accountbook_id&start_date&end_date | 가계부 수입 지출 내역 조회 |
| PATCH    | api/transactions/income/:income_id | 가계부 내 특정 수입 내역 수정   |
| PATCH    | api/transactions/expenditure/:expenditure_id| 가계부 내 특정 지출 내역 수정 |
| DELETE   | api/transactions/income/:income_id | 가계부 내 특정 수입 내역 삭제 |
| DELETE   | api/transactions/expenditure/:expenditure_id | 가계부 내 특정 지출 내역 삭제 |


#### [Category]()

| Method   | URI      | Description |
| -------- | -------- | ----------- |
| POST     | api/categories/income | 수입 카테고리 생성 |
| POST     | api/categories/expenditure | 지출 카테고리 생성 |
| GET      | api/categories/income/?accountbook_id | 수입 카테고리 조회 |
| GET      | api/categories/expenditure/?accountbook_id | 지출 카테고리 조회 |
| PATCH    | api/categories/income/:income_category_id | 수입 카테고리 수정 |
| PATCH    | api/categories/expenditure/:expenditure_category_id | 지출 카테고리 수정 |
| DELETE   | api/categories/income/:income_category_id | 수입 카테고리 삭제 |
| DELETE   | api/categories/expenditure/:expenditure_category_id | 지출 카테고리 삭제 |

#### [Account]()

| Method   | URI      | Description |
| -------- | --------     | ----------- |
| POST     | api/accounts | 새로운 계좌(결제수단) 생성 |
| GET      | api/accounts/?accountbook_id | 계좌(결제수단) 목록 조회 |
| GET      | api/accounts/?accountbook_id | 특정 계좌(결제수단) 조회 |
| PATCH    | api/accounts/:accounts_id | 계좌(결제수단) 수정 |
| DELETE   | api/accounts/:accounts_id | 계좌(결제수단) 삭제 |

#### [CSV]()

| Method   | URI      | Description |
| -------- | -------- | ----------- |
| POST    | api/csv | 사용자가 업로드한 CSV 파일을 전체 거래내역에 추가 |
| GET    | api/csv/?accountbook_id | 전체 거래내역을 CSV 파일로 만들어 반환 |


<br>

### 1. Login

#### 1-1. Naver OAuth Login

| Method | URI       | description                            |
| ------ | --------- | -------------------------------------- |
| GET   | api/login/naver | Naver OAuth를 활용한 회원의 로그인 |

**Sample**

```
https://nid.naver.com/oauth2.0/authorize?response_type=code&client_id=CLIENT_ID&state=STATE_STRING&redirect_uri=CALLBACK_URL
```

**Response**

```json=
{
    user: "[유저 정보 객체]",
    token: "[현재 로그인 성공한 유저의 토큰]"
}


{
  "user": {
    "uid": 1,
    "userId": "test",
    "password": "$2b$12$PB.gWmhdULOJu/A7ldfBpO0eQGF0r95ptbjTwlWTZpse4qfB/ZQcm",
    "nickname": "test_nickname",
    "OAuth": false,
    "resourceServer": "local",
    "createdAt": "2020-10-29T05:49:17.000Z",
    "updatedAt": "2020-10-29T05:49:17.000Z"
  },
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1aWQiOjIsInVzZXJJZCI6InRlc3RzZHNkczEyMTIiLCJwYXNzd29yZCI6IiQyYiQxMiRQQi5nV21oZFVMT0p1L0E3bGRmQnBPMGVRR0Ywcjk1cHRialR3bFdUWnBzZTRxZkIvWlFjbSIsIm5pY2tuYW1lIjoidGVzdF9uaWNrbmFtZSIsIk9BdXRoIjpmYWxzZSwicmVzb3VyY2VTZXJ2ZXIiOiJsb2NhbCIsImNyZWF0ZWRBdCI6IjIwMjAtMTAtMjlUMDU6NDk6MTcuMDAwWiIsInVwZGF0ZWRBdCI6IjIwMjAtMTAtMjlUMDU6NDk6MTcuMDAwWiIsImlhdCI6MTYwNDAyMTY5MH0.vTY-UuBtctMceP8xfnBbqZsDlg3kz-8rTyMkwCpIl4o"
}
```

**Status**

| Code | Description |
| ---- | ----------- |
| 200  | 로그인 성공 |
| 400  | 로그인 실패 |


GET일때는 Sample, Response, Status
POST일때는 Request, Response, Status 
PATCH일때는 Request, Response, Status
DELETE일때는 Sample, Response, Status

<br>

### 5. Category
#### 5.3 수입 카테고리 조회

| Method | URI       | description                            |
| ------ | --------- | -------------------------------------- |
| GET   | api/categories/income/?accountbook_id	 | 수입 카테고리 조회 |

**Sample**

```
localhost:5000/api/categories/income?accountbook_id=1
```

**Response**

```json=
[
    {
        "id": 1,
        "name": "타행이체",
        "color": "tomato"
    },
    {
        "id": 2,
        "name": "중고판매",
        "color": "dodgerblue"
    },
    {
        "id": 3,
        "name": "급여",
        "color": "red"
    },
    ...
]
```

**Status**

| Code | Description |
| ---- | ----------- |
| 200  | 로그인 성공 |
| 400  | 로그인 실패 |



#### 5.4 지출 카테고리 조회

| Method | URI       | description                            |
| ------ | --------- | -------------------------------------- |
| GET   | api/categories/expenditure/?accountbook_id	| 가계부에 속한 지출 카테고리 조회 |

**Sample**

```
localhost:5000/api/categories/expenditure?accountbook_id=1
```

**Response**

```json=
[
    {
        "id": 1,
        "name": "식사",
        "color": "tomato"
    },
    {
        "id": 2,
        "name": "생활",
        "color": "dodgerblue"
    },
    {
        "id": 3,
        "name": "경조사",
        "color": "red"
    },
    {
        "id": 4,
        "name": "교육",
        "color": "green"
    }
]
```

**Status**

| Code | Description |
| ---- | ----------- |
| 200  | 로그인 성공 |
| 400  | 로그인 실패 |
