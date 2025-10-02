# API Documentation

## 📚 Auth API

<details>
<summary><code>POST api/auth/signup</code> - 회원가입</summary>

<br>
✅ 요청(Request)

| 필드 | 타입 | 설명 |
|------|------|------|
| email | String | 사용자 이메일 |
| password | String | 비밀번호 |
| name     | String | 사용자 이름|
| nickname | String | 사용자 별명|

```json
POST /api/auth/signup
Content-Type: application/json

{
"email": "test2@test.com",
"password": "111aaa!22"
"name" : "김철수",
"nickname" : "구냥",
}
```

✅ 성공 응답 (201 CREATED) 
```json
HTTP/1.1 201
Content-Type: application/json;

{
  "success": true,
  "message": "회원가입이 완료되었습니다.",
  "data": "Bearer eyJhbGciOiJIUzM4NCJ9.eyJzdWIiOiIzIiwiZW1haWwiOiJ0ZXN0M0BlbWFpbC5jb20iLCJ1c2VyUm9sZSI6IlJPTEVfVVNFUiIsImV4cCI6MTc1OTI4NjE2MCwiaWF0IjoxNzU5MjgyNTYwfQ.Ot3B7xo8y8U4SJ23N_ztNZayWn-8qkDiJcQ_moYyHs7rOM4A6TuIUvCupwIQM74w",
  "timestamp": "2025-10-01T01:36:00.589414Z"
}
```
❌ 오류 응답 (400 BAD_REQUEST)
```json
HTTP/1.1 400
Content-Type: application/json;

{
  "success": false,
  "message": "password: 비밀번호는 8-30자 입니다., email: 올바른 형식의 이메일 주소여야 합니다.",
  "data": null,
  "timestamp": "2025-10-01T01:34:31.726948Z"
}
```
❌ 오류 응답 (409 CONFLICT)
```json
HTTP/1.1 409 
Content-Type: application/json;
{
  "success": false,
  "message": "이미 사용 중인 이메일입니다.",
  "data": null,
  "timestamp": "2025-10-01T01:33:03.192285Z"
}
```

❌ 오류 응답 (500 INTERNAL SERVER ERROR)

```json
HTTP/1.1 500
Content-Type: application/json;

{
  "success": false,
  "message": "예상치 못한 서버 오류가 발생했습니다.",
  "data": null,
  "timestamp": "2025-10-01T02:02:41.467948Z"
}
```
</details>

<details>
<summary><code>POST api/auth/login</code> - 로그인</summary>
<br>
✅ 요청(Request)

| 필드 | 타입 | 설명 |
|------|------|------|
| email | String | 사용자 이메일 |
| password | String | 비밀번호 |

```json
POST /api/auth/login
Content-Type: application/json

{
  "email": "test2@email.com",
  "password": "11111111aA!"
}
```

✅ 성공 응답 (200 OK) 
```json
HTTP/1.1 200
Content-Type: application/json;

{
  "success": true,
  "message": "로그인이 완료되었습니다.",
  "data": "Bearer eyJhbGciOiJIUzM4NCJ9.eyJzdWIiOiIyIiwiZW1haWwiOiJ0ZXN0MkBlbWFpbC5jb20iLCJ1c2VyUm9sZSI6IlJPTEVfVVNFUiIsImV4cCI6MTc1OTI4Nzk2OCwiaWF0IjoxNzU5Mjg0MzY4fQ.lB17H3X8Y5IzxYnUiYCar6gC_hWiuZJS0lW6RMP8RkAfjv44T50CgPJlePMpoY0l",
  "timestamp": "2025-10-01T02:06:08.035549Z"
}
```
❌ 오류 응답 (401 UNAUTHORIZED)
```json
HTTP/1.1 403
Content-Type: application/json;

{
  "success": false,
  "message": "비밀번호가 일치하지 않습니다.",
  "data": null,
  "timestamp": "2025-10-01T02:06:45.643300Z"
}

```
</details>

<details>
<summary><code>DELETE api/withdraw/me</code> - 회원탈퇴</summary>

<br>
✅ 요청(Request)

```
DELETE /api/users/me
Authorization: Bearer jwt_token_string
```

✅ 성공 응답 (200 OK) 
```json
HTTP/1.1 200
Content-Type: application/json;

{
  "success": true,
  "message": "회원탈퇴가 완료되었습니다.",
  "data": null,
  "timestamp": "2025-10-01T02:11:52.538789Z"
}
```
❌ 오류 응답 (401 UNAUTHORIZED)
```json
HTTP/1.1 401
Content-Type: application/json;

{
  "success": false,
  "message": "인증이 필요합니다.",
  "data": null,
  "timestamp": "2025-10-01T05:22:17.207380Z"
}
```

❌ 오류 응답 (403 FORBBIDEN)
```json
HTTP/1.1 403
Content-Type: application/json;
```

</details>

## 📚 User API
<details>
<summary><code>PUT api/users/me </code> - 내 정보 수정</summary>
<br>
✅ 요청(Request)

```json
PUT /api/users/me
Authorization: Bearer jwt_token_string
Content-Type: application/json

{
  "nickname": "그냥",
  "oldPassword" : "12345aA!"
  "newPassword": "111aaa!"
}
```

✅ 성공 응답 (200 OK)
```json
HTTP/1.1 200
Content-Type: application/json;
{
  "success": true,
  "message": "내 정보를 수정했습니다.",
  "data": {
    "name": "짱구2",
    "nickname": "새별",
    "userRole": "ROLE_USER",
    "email": "test4@email.com"
  },
  "timestamp": "2025-10-01T02:43:40.691561Z"
}
```

❌ 오류 응답 (400 BAD_REQUEST)
```json
HTTP/1.1 400
Content-Type: application/json;
{
  "success": false,
  "message": "새 비밀번호는 기존 비밀번호와 같을 수 없습니다.",
  "data": null,
  "timestamp": "2025-10-01T02:44:58.147043Z"
}
```

❌ 오류 응답 (401 UNAUTHORIZED)
```json
HTTP/1.1 401
Content-Type: application/json;
{
  "success": false,
  "message": "비밀번호가 일치하지 않습니다.",
  "data": null,
  "timestamp": "2025-10-01T02:47:05.996688Z"
}
```
</details>

<details>
<summary><code>PATCH /api/admin/users/{userId}/userRole </code> - 유저 권한 수정</summary>
<br>
✅ 요청(Request)

```json
PATCH /api/admin/users/{userId}/userRole
Authorization: Bearer jwt_token_string
Content-Type: application/json

{
  "userRole" : "ROLE_ADMIN"
}
```

✅ 성공 응답 (200 OK)

```json
HTTP/1.1 200
Content-Type: application/json;

{
  "success": true,
  "message": "권한을 변경했습니다.",
  "data": {
    "name": "김철수",
    "nickname": "닉네임1",
    "userRole": "ROLE_ADMIN",
    "email": "test2@email.com"
  },
  "timestamp": "2025-10-01T02:49:21.454674Z"
}
```

❌ 오류 응답 (401 UNAUTHORIZED)

```json
HTTP/1.1 401
Content-Type: application/json;

{
  "success": false,
  "message": "인증이 필요합니다.",
  "data": null,
  "timestamp": "2025-10-01T05:22:17.207380Z"
}
```

❌ 오류 응답 (403 FORBIDDEN)

```json
HTTP/1.1 403
Content-Type: application/json;

{
  "success": false,
  "message": "접근 권한이 없습니다.",
  "data": null,
  "timestamp": "2025-10-01T02:48:25.369286Z"
}
```
</details>


<details>
<summary><code>GET /api/users/me </code> - 내 정보 조회 </summary>
<br>
✅ 요청(Request)

```json
GET /api/users/me
Authorization: Bearer jwt_token_string
```

✅ 성공 응답 (200 OK)

```json
HTTP/1.1 200
Content-Type: application/json;
{
  "success": true,
  "message": "내 정보 조회에 성공했습니다",
  "data": {
    "name": "짱구2",
    "nickname": "닉네임3",
    "userRole": "ROLE_USER",
    "email": "test4@email.com"
  },
  "timestamp": "2025-10-01T02:16:12.142998Z"
}
```

❌ 오류 응답 (401 UNAUTHORIZED)

```json
HTTP/1.1 401
Content-Type: application/json;

{
  "success": false,
  "message": "인증이 필요합니다.",
  "data": null,
  "timestamp": "2025-10-01T05:22:17.207380Z"
}
```

❌ 오류 응답 (403 FORBIDDEN)

```json
HTTP/1.1 403
Content-Type: application/json;

{
  "success": false,
  "message": "접근 권한이 없습니다.",
  "data": null,
  "timestamp": "2025-10-01T02:48:25.369286Z"
}
```
</details>



## 📚 Library API
<details>
<summary><code>GET /api/v1/libraries?page=0 </code> - 내 서재 조회 </summary>
<br>
✅ 요청(Request)

```json
GET /api/users/me
Authorization: Bearer jwt_token_string
```

✅ 성공 응답 (200 OK)

```json
GET http://localhost:8080/api/v1/libraries
GET http://localhost:8080/api/v1/libraries?page=0 (페이지 지정)
HTTP/1.1 200
Content-Type: application/json;

{
  "success": true,
  "message": "내 서재를 조회했습니다.",
  "data": {
    "content": [
      {
        "bookId": Long,
        "title": String,
        "authors": [
          String
        ],
        "addedAt": LocalDateTime
      }
    ],
    "pageable": {
      "pageNumber": 0,
      "pageSize": 8,
      "sort": {
        "empty": false,
        "sorted": true,
        "unsorted": false
      },
      "offset": 0,
      "paged": true,
      "unpaged": false
    },
    "size": 8,
    "number": 0,
    "sort": {
      "empty": false,
      "sorted": true,
      "unsorted": false
    },
    "first": true,
    "last": true,
    "numberOfElements": 1,
    "empty": false
  },
  "timestamp": LocalDateTime
}
```

❌ 오류 응답 (401 UNAUTHORIZED - UI상 발생할 일은 없음)

```json
GET http://localhost:8080/api/v1/libraries
GET http://localhost:8080/api/v1/libraries?page=0 (페이지 지정)
HTTP/1.1 401
Content-Type: application/json;

{
  "success": false,
  "message": "인증이 필요합니다.",
  "data": null,
  "timestamp": LocalDateTime
}

```
</details>

<details>
<summary><code>POST /api/v1/libraries </code> - 내 서재에 책 추가</summary>
<br>
✅ 요청(Request)

```json
POST /api/v1/libraries
Authorization: Bearer jwt_token_string
Content-Type: application/json

{
  "bookId": Long
}
```

✅ 성공 응답 (201 OK)

```json
POST http://localhost:8080/api/v1/libraries
HTTP/1.1 201
Content-Type: application/json;

{
  "success": true,
  "message": "내 서재에 책을 추가했습니다.",
  "data": {
    "bookId": Long,
    "title": String,
    "addedAt": LocalDateTime
  },
  "timestamp": LocalDateTime
}
```

❌ 오류 응답 (401 UNAUTHORIZED - UI상 발생할 일은 없음)

```json
POST http://localhost:8080/api/v1/libraries
HTTP/1.1 401
Content-Type: application/json;

{
  "success": false,
  "message": "인증이 필요합니다.",
  "data": null,
  "timestamp": LocalDateTime
}
```

❌ 오류 응답 (404 NOT FOUND - UI상 발생할 일은 없음)

```json
POST http://localhost:8080/api/v1/libraries
HTTP/1.1 404
Content-Type: application/json;

{
  "success": false,
  "message": "존재하지 않는 책입니다.",
  "data": null,
  "timestamp": LocalDateTime
}
```

❌ 오류 응답 (409 CONFLICT)

```json
POST http://localhost:8080/api/v1/libraries
HTTP/1.1 409
Content-Type: application/json;

{
  "success": false,
  "message": "이미 서재에 존재하는 책입니다.",
  "data": null,
  "timestamp": LocalDateTime
}
```
</details>


<details>
<summary><code>POST /api/v1/libraries/books/{bookId} </code> - 내 서재에 책 삭제 </summary>
<br>
✅ 요청(Request)

```json
DELETE /api/v1/libraries/{bookId}
Authorization: Bearer jwt_token_string
```

✅ 성공 응답 (200 OK)
```json
DELETE http://localhost:8080/api/v1/libraries/books/3
HTTP/1.1 200
Content-Type: application/json;
{
  "success": true,
  "message": "내 서재에서 책을 삭제했습니다.",
  "data": null,
  "timestamp": LocalDateTime
}

```

❌ 오류 응답 (401 UNAUTHORIZED - UI상 발생할 일은 없음)

```json
POST http://localhost:8080/api/v1/libraries
HTTP/1.1 401
Content-Type: application/json;

{
  "success": false,
  "message": "인증이 필요합니다.",
  "data": null,
  "timestamp": LocalDateTime
}
```

❌ 오류 응답 (404 NOT FOUND - UI상 발생할 일은 없음)

```json
POST http://localhost:8080/api/v1/libraries
HTTP/1.1 404
Content-Type: application/json;

{
  "success": false,
  "message": "존재하지 않는 책입니다.",
  "data": null,
  "timestamp": LocalDateTime
}
```
</details>


## 📚 Book API
<details>
<summary><code>GET /api/admin/books/{bookId} </code> - 단건 도서 조회 </summary>
<br>
✅ 요청(Request)

```json
GET /api/admin/books/{bookId}
Authorization: Bearer jwt_token_string
Content-Type: application/json
```

✅ 성공 응답 (200 OK)
```json
HTTP/1.1 200
Content-Type: application/json;

{
  "success": true,
  "message": "해당 도서를 조회했습니다.",
  "data": {
    "id": 20,
    "publisher": "교보1d",
    "isbn": "1112223d12111",
    "category": "NOVEL",
    "title": "test11",
    "publicationDate": "2025-08-03",
    "createdBy": 1,
    "createdAt": "2025-10-01T17:16:39.175647",
    "modifiedAt": "2025-10-01T17:18:23.619735",
    "reviews": {
      "content": [],
      "pageable": {
        "pageNumber": 0,
        "pageSize": 10,
        "sort": {
          "empty": true,
          "unsorted": true,
          "sorted": false
        },
        "offset": 0,
        "unpaged": false,
        "paged": true
      },
      "size": 10,
      "number": 0,
      "sort": {
        "empty": true,
        "unsorted": true,
        "sorted": false
      },
      "first": true,
      "last": true,
      "numberOfElements": 0,
      "empty": true
    }
  },
  "timestamp": "2025-10-01T08:25:30.998738200Z"
}
```

❌ 오류 응답 (401 UNAUTHORIZED )

```json
HTTP/1.1 401
Content-Type: application/json;

{
  "success": false,
  "message": "인증이 필요합니다.",
  "data": null,
  "timestamp": "2025-10-01T05:22:17.207380Z"
}

```

❌ 오류 응답 (403 FORBBIDEN)

```json
HTTP/1.1 400
Content-Type: application/json;

{
  "success": false,
  "message": "접근 권한이 없습니다.",
  "data": null,
  "timestamp": "2025-10-01T07:44:14.216012Z"
}
```

❌ 오류 응답 (404 NOT FOUND)

```json
HTTP/1.1 404
Content-Type: application/json;

{
  "success": false,
  "message": "도서를 찾을 수 없습니다.",
  "data": null,
  "timestamp": "2025-10-01T08:14:05.960526Z"
}
```
</details>

<details>
<summary><code>GET /api/admin/books?title=String&isbn=String&category=String&publisher=String&page=0&size=0&sort=created_at,desc </code> - 도서 목록 조회 </summary>
<br>
✅ 요청(Request)
```json
POST /api/admin/books?
    title=test&
    category=NOVEL
Authorization: Bearer jwt_token_string
```

✅ 성공 응답 (200 OK)
```json
GET GET /api/admin/books?publisher=출판사
   
HTTP/1.1 200
Content-Type: application/json;

{
  "success": true,
  "message": "도서를 조회했습니다.",
  "data": {
    "content": [
      {
        "id": 1,
        "publisher": "출판사1",
        "isbn": "43798960491220",
        "category": "CHILDREN",
        "title": "책1",
        "publicationDate": "2025-08-23",
        "createdBy": 1,
        "createdAt": "2025-09-28T14:12:43",
        "modifiedAt": "2025-10-01T16:56:21.111116"
      },
      {
        "id": 2,
        "publisher": "출판사2",
        "isbn": "9788935600012",
        "category": "NOVEL",
        "title": "책2",
        "publicationDate": "1995-05-05",
        "createdBy": 1,
        "createdAt": "2025-09-28T14:12:43",
        "modifiedAt": "2025-09-28T14:12:43"
      },
    ],
    "pageable": {
      "pageNumber": 0,
      "pageSize": 20,
      "sort": {
        "empty": false,
        "unsorted": false,
        "sorted": true
      },
      "offset": 0,
      "unpaged": false,
      "paged": true
    },
    "last": true,
    "totalPages": 1,
    "totalElements": 20,
    "size": 20,
    "number": 0,
    "sort": {
      "empty": false,
      "unsorted": false,
      "sorted": true
    },
    "first": true,
    "numberOfElements": 20,
    "empty": false
  },
  "timestamp": "2025-10-01T08:28:16.428805300Z"
}
```

❌ 오류 응답 (401 UNAUTHORIZED)

```json
HTTP/1.1 401
Content-Type: application/json;

{
  "success": false,
  "message": "인증이 필요합니다.",
  "data": null,
  "timestamp": "2025-10-01T05:22:17.207380Z"
}
```

❌ 오류 응답 (403 FORBBIDEN)

```json
HTTP/1.1 403
Content-Type: application/json;

{
  "success": false,
  "message": "접근 권한이 없습니다.",
  "data": null,
  "timestamp": "2025-10-01T07:44:14.216012Z"
}
```

❌ 오류 응답 (500 - 검색결과 없을 시)

```json
HTTP/1.1 500
Content-Type: application/json;


{
  "success": false,
  "message": "예상치 못한 서버 오류가 발생했습니다.",
  "data": null,
  "timestamp": "2025-10-01T08:09:09.455612Z"
}
```
</details>


<details>
<summary><code>POST /api/admin/books </code> - 도서 등록 </summary>
<br>
✅ 요청(Request)
```json
POST /api/admin/books
Authorization: Bearer jwt_token_string
Content-Type: application/json

{
  "publisher" : "민음사",
  "isbn" : "1111f22221123d1211",
  "category" : "NOVEL",
  "title" : "test",
  "publicationDate": "2025-09-01"
}
```

✅ 성공 응답 (201 CREATED)
```json
HTTP/1.1 200
Content-Type: application/json;

{
  "success": true,
  "message": "도서를 등록했습니다.",
  "data": {
    "id": 19,
    "publisher": "교보1d",
    "isbn": "1112223d1211",
    "category": "NOVEL",
    "title": "test11",
    "publicationDate": "2025-09-01",
    "createdBy": 1,
    "createdAt": "2025-10-01T17:14:52.7207733",
    "modifiedAt": "2025-10-01T17:14:52.7207733"
  },
  "timestamp": "2025-10-01T08:14:52.726290300Z"
}
```

❌ 오류 응답 (401 UNAUTHORIZED)

```json
HTTP/1.1 401
Content-Type: application/json;

{
  "success": false,
  "message": "인증이 필요합니다.",
  "data": null,
  "timestamp": "2025-10-01T05:22:17.207380Z"
}
```
❌ 오류 응답 (403 FORBBIDEN)

```json
HTTP/1.1 403
Content-Type: application/json;

{
  "success": false,
  "message": "접근 권한이 없습니다.",
  "data": null,
  "timestamp": "2025-10-01T02:48:42.645139Z"
}
```
❌ 오류 응답 (409 CONFLICT)

```json
HTTP/1.1 409
Content-Type: application/json;

{
  "success": false,
  "message": "이미 존재하는 ISBN 입니다.",
  "data": null,
  "timestamp": "2025-10-01T02:51:55.483996Z"
}
```
</details>



<details>
<summary><code>POST /api/admin/books/{bookId}/contributors/{contributorId} </code> - 기여자 연관관계 맺기 </summary>
<br>
✅ 요청(Request)
```json
POST /api/admin/books/{bookId}/contributors/{contributorId}
Authorization: Bearer jwt_token_string
Content-Type: application/json

{
  "role": "AUTHOR"
}
```

✅ 성공 응답 (200 OK)
```json
HTTP/1.1 200
Content-Type: application/json;

{
  "success": true,
  "message": "해당 도서에 기여자 등록을 했습니다.",
  "data": {
    "bookId": 2,
    "contributorId": 1,
    "role": "AUTHOR"
  },
  "timestamp": "2025-10-01T07:45:06.025693Z"
}
```

❌ 오류 응답 (401 UNAUTHORIZED)

```json
HTTP/1.1 401
Content-Type: application/json;

{
  "success": false,
  "message": "인증이 필요합니다.",
  "data": null,
  "timestamp": "2025-10-01T05:22:17.207380Z"
}
```
❌ 오류 응답 (403 FORBBIDEN)

```json
HTTP/1.1 403
Content-Type: application/json;

{
  "success": false,
  "message": "접근 권한이 없습니다.",
  "data": null,
  "timestamp": "2025-10-01T02:48:42.645139Z"
}
```

❌ 오류 응답 (404 NOT FOUND)

```json
HTTP/1.1 404
Content-Type: application/json;

{
  "success": false,
  "message": "도서를 찾을 수 없습니다.",
  "data": null,
  "timestamp": "2025-10-01T08:25:11.650822Z"
}
```
</details>


<details>
<summary><code> PUT /api/admin/books/{bookId} </code> - 도서 정보 수정 </summary>
<br>
✅ 요청(Request)
```json
PATCH /api/admin/books/{bookId}
Authorization: Bearer jwt_token_string
Content-Type: application/json

{
  "isbn": "1112223d1211",
  "category": "CHILDREN",
  "publicationDate": "2025-08-23"
}
```

✅ 성공 응답 (200 OK)
```json
HTTP/1.1 200
Content-Type: application/json;

{
  "success": true,
  "message": "해당 도서의 정보를 수정했습니다.",
  "data": {
    "id": 1,
    "publisher": "교보",
    "isbn": "437989604911220",
    "category": "CHILDREN",
    "title": "test11",
    "publicationDate": "2025-08-23",
    "createdBy": 1,
    "createdAt": "2025-10-01T15:51:34.879013",
    "modifiedAt": "2025-10-01T15:51:34.879013"
  },
  "timestamp": "2025-10-01T07:24:25.728791Z"
}
```

❌ 오류 응답 (400 BAD_REQUEST)

```json
HTTP/1.1 400
Content-Type: application/json;

{
  "success": false,
  "message": "같은 값의 ISBN입니다. 새로운 ISBN을 입력해주세요.",
  "data": null,
  "timestamp": "2025-10-01T08:16:41.568002Z"
}
```

❌ 오류 응답 (401 UNAUTHORIZED)

```json
HTTP/1.1 401
Content-Type: application/json;

{
  "success": false,
  "message": "인증이 필요합니다.",
  "data": null,
  "timestamp": "2025-10-01T05:22:17.207380Z"
}
```
❌ 오류 응답 (403 FORBBIDEN)

```json
HTTP/1.1 403
Content-Type: application/json;

{
  "success": false,
  "message": "접근 권한이 없습니다.",
  "data": null,
  "timestamp": "2025-10-01T02:48:42.645139Z"
}
```

❌ 오류 응답 (404 NOTFOUND)

```json
HTTP/1.1 404
Content-Type: application/json;

{
  "success": false,
  "message": "도서를 찾을 수 없습니다.",
  "data": null,
  "timestamp": "2025-10-01T03:15:47.283844Z"
}
```
❌ 오류 응답 (409 CONFLICT)

```json
HTTP/1.1 409
Content-Type: application/json;

{
  "success": false,
  "message": "이미 존재하는 ISBN 입니다.",
  "data": null,
  "timestamp": "2025-10-01T08:17:50.683667Z"
}
```
</details>


<details>
<summary><code> DELETE /api/admin/books/{bookId} </code> - 도서 정보 삭제 </summary>
<br>
✅ 요청(Request)
```json
DELETE /api/admin/books/{bookId}
Authorization: Bearer jwt_token_string
Content-Type: application/json
```

✅ 성공 응답 (200 OK)
```json
HTTP/1.1 200
Content-Type: application/json;

{
  "success": true,
  "message": "해당 도서를 삭제했습니다.",
  "data": null,
  "timestamp": "2025-10-01T08:30:47.799816600Z"
}
```
❌ 오류 응답 (401 UNAUTHORIZED)

```json
HTTP/1.1 401
Content-Type: application/json;

{
  "success": false,
  "message": "인증이 필요합니다.",
  "data": null,
  "timestamp": "2025-10-01T05:22:17.207380Z"
}
```
❌ 오류 응답 (403 FORBBIDEN)

```json
HTTP/1.1 403
Content-Type: application/json;

{
  "success": false,
  "message": "접근 권한이 없습니다.",
  "data": null,
  "timestamp": "2025-10-01T02:48:42.645139Z"
}
```

❌ 오류 응답 (404 NOTFOUND)

```json
HTTP/1.1 404
Content-Type: application/json;

{
  "success": false,
  "message": "도서를 찾을 수 없습니다.",
  "data": null,
  "timestamp": "2025-10-01T03:15:47.283844Z"
}
```
</details>

## 📚 Contributor API
<details>
<summary><code>POST /api/admin/contributors</code> - 기여자 등록</summary>

<br>
✅ 요청(Request)

| 필드 | 타입 | 설명 |
|------|------|------|
| name | String | 기여자 이름 |

```json
POST /api/admin/contributors
Content-Type: application/json

{
  "name": "이름"
}
```

✅ 성공 응답 (200 OK) 
```json
HTTP/1.1 200
Content-Type: application/json;

{
  "success": true,
  "message": "기여자 생성되었습니다.",
  "data": {
    "id": 2,
    "name": "기여자"
  },
  "timestamp": "2025-10-01T08:34:16.986001Z"
}

```
❌ 오류 응답 (401 UNAUTHORIZED)
```json
HTTP/1.1 401
Content-Type: application/json;

{
  "success": false,
  "message": "인증이 필요합니다.",
  "data": null,
  "timestamp": "2025-10-01T05:22:17.207380Z"
}
```
❌ 오류 응답 (403 FORBBIDEN)
```json
HTTP/1.1 403
Content-Type: application/json;
{
  "success": false,
  "message": "접근 권한이 없습니다.",
  "data": null,
  "timestamp": "2025-10-01T02:48:42.645139Z"
}
```
</details>

## 📚 Review API
<details>
<summary><code>POST /api/v1/books/{bookId}/reviews</code> - 리뷰 등록</summary>

<br>
✅ 요청(Request)

| 필드 | 타입 | 설명 |
|------|------|------|
| content | String | 리뷰 내용 |

```json
POST /api/v1/books/{bookId}/reviews
Content-Type: application/json

{
  "content": "안녕하세요!"
}
```

✅ 성공 응답 (201 CREATED) 
```json
HTTP/1.1 201
Content-Type: application/json;

{
  "success": true,
  "message": "리뷰 작성 완료",
  "data": {
    "id": 1,
    "content": "안녕하세요!",
    "createdAt": "2025-10-01T10:11:16.635242",
    "modifiedAt": "2025-10-01T10:11:16.635242"
  },
  "timestamp": "2025-10-01T01:11:16.640885Z"
}

```
❌ 오류 응답 (401 UNAUTHORIZED)
```json
HTTP/1.1 401
Content-Type: application/json;

{
  "success": false,
  "message": "인증이 필요합니다.",
  "data": null,
  "timestamp": "2025-10-01T05:22:17.207380Z"
}
```
❌ 오류 응답 (404 NOT FOUND)
```json
HTTP/1.1 404 
Content-Type: application/json;

{
  "success": false,
  "message": "존재하지 않는 책입니다.",
  "data": null,
  "timestamp": "2025-10-01T01:07:54.268429Z"
}
```
</details>


<details>
<summary><code>PUT /api/v1/reviews/{reviewId}</code> - 리뷰 수정</summary>

<br>
✅ 요청(Request)

| 필드 | 타입 | 설명 |
|------|------|------|
| content | String | 수정할 리뷰 내용 |

```json
PUT /api/v1/reviews/{reviewId}
Content-Type: application/json

{
  "content": "이것은 수정된 리뷰의 내용입니다."
}
```

✅ 성공 응답 (200 OK) 
```json
HTTP/1.1 200
Content-Type: application/json;

{
  "success": true,
  "message": "리뷰 수정 완료",
  "data": {
    "id": 1,
    "content": "이것은 수정된 리뷰의 내용입니다",
    "createdAt": "2025-10-01T10:11:16.635242",
    "modifiedAt": "2025-10-01T10:11:16.635242"
  },
  "timestamp": "2025-10-01T01:12:45.794125Z"
}

```
❌ 오류 응답 (401 UNAUTHORIZED)
```json
HTTP/1.1 401
Content-Type: application/json;

{
  "success": false,
  "message": "인증이 필요합니다.",
  "data": null,
  "timestamp": "2025-10-01T05:22:17.207380Z"
}
```
❌ 오류 응답 (404 NOT FOUND)
```json
HTTP/1.1 404 
Content-Type: application/json;
{
  "success": false,
  "message": "존재하지 않는 책입니다.",
  "data": null,
  "timestamp": "2025-10-01T01:07:54.268429Z"
}
```
</details>



<details>
<summary><code>GET /api/v1/reviews?lastReviewId=12&lastModifiedAt=2025-10-01T09:10&size=10</code> - 리뷰 조회</summary>

<br>
✅ 요청(Request)

| 필드 | 타입 | 설명 |
|------|------|------|

```json
POST /api/v1/books/{bookId}/reviews
Content-Type: application/json

```

✅ 성공 응답 (200 OK) 
```json
HTTP/1.1 200
Content-Type: application/json;

{
  "success": true,
  "message": "리뷰 조회 완료",
  "data": {
    "content": [
      {
        "id": 3,
        "content": "안녕하세요!",
        "createdAt": "2025-10-01T10:12:12.07694",
        "modifiedAt": "2025-10-01T10:12:12.07694"
      },
      {
        "id": 2,
        "content": "안녕하세요!",
        "createdAt": "2025-10-01T10:12:11.892831",
        "modifiedAt": "2025-10-01T10:12:11.892831"
      },
      {
        "id": 1,
        "content": "안녕하세요!",
        "createdAt": "2025-10-01T10:11:16.635242",
        "modifiedAt": "2025-10-01T10:11:16.635242"
      }
    ],
    "pageable": {
      "pageNumber": 0,
      "pageSize": 10,
      "sort": {
        "empty": true,
        "unsorted": true,
        "sorted": false
      },
      "offset": 0,
      "unpaged": false,
      "paged": true
    },
    "first": true,
    "last": true,
    "size": 10,
    "number": 0,
    "sort": {
      "empty": true,
      "unsorted": true,
      "sorted": false
    },
    "numberOfElements": 3,
    "empty": false
  },
  "timestamp": "2025-10-01T01:12:14.803548Z"
}

```
❌ 오류 응답 (401 UNAUTHORIZED)
```json
HTTP/1.1 401
Content-Type: application/json;

{
  "success": false,
  "message": "인증이 필요합니다.",
  "data": null,
  "timestamp": "2025-10-01T05:22:17.207380Z"
}
```
</details>

<details>
<summary><code>DELETE /api/v1/reviews/{reviewId}</code> - 리뷰 삭제</summary>

<br>
✅ 요청(Request)

| 필드 | 타입 | 설명 |
|------|------|------|

```json
POST /api/v1/books/{bookId}/reviews
Content-Type: application/json

```

✅ 성공 응답 (200 OK) 
```json
HTTP/1.1 200
Content-Type: application/json;

{
  "success": true,
  "message": "리뷰 삭제 완료",
  "data": null,
  "timestamp": "2025-10-01T01:13:29.731020Z"
}

```
❌ 오류 응답 (401 UNAUTHORIZED)
```json
HTTP/1.1 401
Content-Type: application/json;

{
  "success": false,
  "message": "인증이 필요합니다.",
  "data": null,
  "timestamp": "2025-10-01T05:22:17.207380Z"
}
```
❌ 오류 응답 (403 FORBBIDDEN)
```json
HTTP/1.1 404 
Content-Type: application/json;

{
  "success": false,
  "message": "접근할 권한이 없습니다.",
  "data": null,
  "timestamp": "2025-10-01T01:21:27.400221Z"
}
```
❌ 오류 응답 (404 NOT FOUND)
```json
HTTP/1.1 404 
Content-Type: application/json;
{
  "success": false,
  "message": "존재하지 않는 리뷰입니다.",
  "data": null,
  "timestamp": "2025-10-01T01:09:40.520012Z"
}
```
</details>

## 📚 SearchHistory API

<details>
<summary><code>GET /api/v1/search?title=&name=&category=</code> - 키워드 검색</summary>

<br>
✅ 요청(Request)

| 필드 | 타입 | 설명 |
|------|------|------|

```json
GET /api/v1/search?
    title=
    &name=
    &category=
Authorization: Bearer jwt_token_string
```

✅ 성공 응답 (200 OK) 
```json
HTTP/1.1 201
Content-Type: application/json;

{
  "success": true,
  "message": "검색이 완료되었습니다.",
  "data": {
    "content": [
      {
        "id": 3,
        "title": "삼시세끼",
        "contributors": [
          {
            "id": 2,
            "name": "두부",
            "role": "EDITOR"
          }
        ],
        "category": "COMPUTER_IT",
        "createdAt": "2025-10-01T03:25:46.529031"
      }
    ],
    "pageable": {
      "pageNumber": 0,
      "pageSize": 10,
      "sort": {
        "empty": false,
        "sorted": true,
        "unsorted": false
      },
      "offset": 0,
      "paged": true,
      "unpaged": false
    },
    "last": true,
    "totalPages": 1,
    "totalElements": 1,
    "first": true,
    "size": 10,
    "number": 0,
    "sort": {
      "empty": false,
      "sorted": true,
      "unsorted": false
    },
    "numberOfElements": 1,
    "empty": false
  },
  "timestamp": "2025-09-30T20:44:07.992808Z"
}

```
❌ 오류 응답 (400 BAD REQUEST)
```json
HTTP/1.1 400
Content-Type: application/json;

{
  "success": false,
  "message": "검색 키워드를 최소 1개 이상 입력해야 합니다.",
  "data": null,
  "timestamp": "2025-09-30T20:44:59.496072Z"
}
```
❌ 오류 응답 (404 NOT FOUND)
```json
HTTP/1.1 404 
Content-Type: application/json;

{
  "success": false,
  "message": "해당하는 도서가 없습니다.",
  "data": null,
  "timestamp": "2025-09-30T21:03:20.110548Z"
}
```
</details>


<details>
<summary><code>GET /api/v1/search/histories</code> - 내 검색 기록</summary>

<br>
✅ 요청(Request)

| 필드 | 타입 | 설명 |
|------|------|------|

```json
GET /api/search/history/{userId}
Authorization: Bearer jwt_token_string

```

✅ 성공 응답 (200 OK) 
```json
HTTP/1.1 200
Content-Type: application/json;

{
  "success": true,
  "message": "조회가 완료되었습니다.",
  "data": {
    "content": [
      {
        "id": 7,
        "title": null,
        "name": "두부",
        "category": null,
        "createdAt": "2025-10-01T05:48:28.169195"
      },
      {
        "id": 6,
        "title": "삼시세끼",
        "name": null,
        "category": null,
        "createdAt": "2025-10-01T05:44:07.969717"
      },
      {
        "id": 5,
        "title": "삼시세끼",
        "name": null,
        "category": null,
        "createdAt": "2025-10-01T03:26:31.876389"
      },
      {
        "id": 4,
        "title": null,
        "name": "두부",
        "category": null,
        "createdAt": "2025-10-01T03:26:24.468071"
      },
      {
        "id": 3,
        "title": "자바왕2",
        "name": null,
        "category": null,
        "createdAt": "2025-10-01T03:26:18.191184"
      },
      {
        "id": 2,
        "title": "자바왕2",
        "name": null,
        "category": null,
        "createdAt": "2025-10-01T03:26:17.018981"
      },
      {
        "id": 1,
        "title": "자",
        "name": null,
        "category": null,
        "createdAt": "2025-10-01T03:26:08.768381"
      }
    ],
    "pageable": {
      "pageNumber": 0,
      "pageSize": 10,
      "sort": {
        "empty": false,
        "sorted": true,
        "unsorted": false
      },
      "offset": 0,
      "paged": true,
      "unpaged": false
    },
    "last": true,
    "totalPages": 1,
    "totalElements": 7,
    "first": true,
    "size": 10,
    "number": 0,
    "sort": {
      "empty": false,
      "sorted": true,
      "unsorted": false
    },
    "numberOfElements": 7,
    "empty": false
  },
  "timestamp": "2025-09-30T20:51:58.385252Z"
}

```
❌ 오류 응답 (401 UNAUTHORIZED)
```json
HTTP/1.1 401
Content-Type: application/json;

{
  "success": false,
  "message": "password: 비밀번호는 8-30자 입니다., email: 이메일 형식이 올바르지 않습니다.",
  "data": null,
  "timestamp": "2025-10-01T06:41:56.633641Z"
}
```
</details>

<details>
<summary><code>GET /api/v1/search/popularKeywords/titles</code> - 인기 검색어 title별 조회</summary>

<br>
✅ 요청(Request)

| 필드 | 타입 | 설명 |
|------|------|------|

```json
GET /api/v1/search/popularKeywords/titles

```

✅ 성공 응답 (200 OK) 
```json
HTTP/1.1 200
Content-Type: application/json;

{
  "success": true,
  "message": "제목별 인기 검색순 조회 완료되었습니다",
  "data": {
    "content": [
      {
        "keyword": "자바왕2",
        "cnt": 2
      },
      {
        "keyword": "삼시세끼",
        "cnt": 2
      },
      {
        "keyword": "자",
        "cnt": 1
      }
    ],
    "pageable": {
      "pageNumber": 0,
      "pageSize": 10,
      "sort": {
        "empty": false,
        "sorted": true,
        "unsorted": false
      },
      "offset": 0,
      "paged": true,
      "unpaged": false
    },
    "last": true,
    "totalPages": 1,
    "totalElements": 3,
    "first": true,
    "size": 10,
    "number": 0,
    "sort": {
      "empty": false,
      "sorted": true,
      "unsorted": false
    },
    "numberOfElements": 3,
    "empty": false
  },
  "timestamp": "2025-09-30T20:57:37.931012Z"
}

```
</details>

<details>
<summary><code>GET /api/v1/search/popularKeywords/categories</code> - 인기 검색어 category별 조회</summary>

<br>
✅ 요청(Request)

| 필드 | 타입 | 설명 |
|------|------|------|

```json
GET /api/v1/search/popularKeywords/categories

```

✅ 성공 응답 (200 OK) 
```json
HTTP/1.1 200
Content-Type: application/json;

{
  "success": true,
  "message": "카테고리별 인기 검색순 조회 완료되었습니다",
  "data": {
    "content": [
      {
        "keyword": "COMPUTER_IT",
        "cnt": 1
      }
    ],
    "pageable": {
      "pageNumber": 0,
      "pageSize": 10,
      "sort": {
        "empty": false,
        "sorted": true,
        "unsorted": false
      },
      "offset": 0,
      "paged": true,
      "unpaged": false
    },
    "last": true,
    "totalPages": 1,
    "totalElements": 1,
    "first": true,
    "size": 10,
    "number": 0,
    "sort": {
      "empty": false,
      "sorted": true,
      "unsorted": false
    },
    "numberOfElements": 1,
    "empty": false
  },
  "timestamp": "2025-09-30T21:01:04.045910Z"
}

```
</details>

<details>
<summary><code>GET /api/v1/search/histories/popular/top10</code> - 인기 검색어 title별 조회</summary>

<br>
✅ 요청(Request)

| 필드 | 타입 | 설명 |
|------|------|------|

```json
GET /api/v1/search/histories/popular/top10
Authorization: Bearer jwt_token_string

```

✅ 성공 응답 (200 OK) 
```json
HTTP/1.1 200
Content-Type: application/json;

{
  "success": true,
  "message": "검색어 기반 추천 도서 Top 10 조회입니다.",
  "data": [
    {
      "id": 1,
      "title": "자바왕1",
      "contributors": [
        {
          "id": 1,
          "name": "김철수",
          "role": "EDITOR"
        }
      ],
      "category": "COMPUTER_IT",
      "createdAt": "2025-10-01T03:25:00.587962"
    },
    {
      "id": 2,
      "title": "자바왕2",
      "contributors": [
        {
          "id": 1,
          "name": "김철수",
          "role": "EDITOR"
        }
      ],
      "category": "COMPUTER_IT",
      "createdAt": "2025-10-01T03:25:26.491985"
    },
    {
      "id": 3,
      "title": "삼시세끼",
      "contributors": [
        {
          "id": 2,
          "name": "두부",
          "role": "EDITOR"
        }
      ],
      "category": "COMPUTER_IT",
      "createdAt": "2025-10-01T03:25:46.529031"
    }
  ],
  "timestamp": "2025-09-30T20:55:37.637750Z"
}

```
</details>

<details>
<summary><code>GET /api/v1/search/popularKeywords/titles</code> - 인기 검색어 title별 조회</summary>

<br>
✅ 요청(Request)

| 필드 | 타입 | 설명 |
|------|------|------|

```json
GET /api/v1/search/popularKeywords/titles

```

✅ 성공 응답 (200 OK) 
```json
HTTP/1.1 200
Content-Type: application/json;

{
  "success": true,
  "message": "제목별 인기 검색순 조회 완료되었습니다",
  "data": {
    "content": [
      {
        "keyword": "자바왕2",
        "cnt": 2
      },
      {
        "keyword": "삼시세끼",
        "cnt": 2
      },
      {
        "keyword": "자",
        "cnt": 1
      }
    ],
    "pageable": {
      "pageNumber": 0,
      "pageSize": 10,
      "sort": {
        "empty": false,
        "sorted": true,
        "unsorted": false
      },
      "offset": 0,
      "paged": true,
      "unpaged": false
    },
    "last": true,
    "totalPages": 1,
    "totalElements": 3,
    "first": true,
    "size": 10,
    "number": 0,
    "sort": {
      "empty": false,
      "sorted": true,
      "unsorted": false
    },
    "numberOfElements": 3,
    "empty": false
  },
  "timestamp": "2025-09-30T20:57:37.931012Z"
}

❌ 오류 응답 (401 UNAUTHORIZED)
```json
HTTP/1.1 401
Content-Type: application/json;

{
  "success": false,
  "message": "password: 비밀번호는 8-30자 입니다., email: 이메일 형식이 올바르지 않습니다.",
  "data": null,
  "timestamp": "2025-10-01T06:41:56.633641Z"
}
```
</details>

<details>
<summary><code>GET /api/v2/search/histories/popular/top10</code> - 인기 검색어 title별 조회</summary>

<br>
✅ 요청(Request)

| 필드 | 타입 | 설명 |
|------|------|------|

```json
GET api/v2/search/histories/popular/top10
Authorization: {{bearerToken}}

```

✅ 성공 응답 (200 OK) 
```json
HTTP/1.1 200
Content-Type: application/json;

{
  "success": true,
  "message": "검색어 기반 추천 도서 Top 10 조회입니다.",
  "data": [
    {
      "id": 1,
      "title": "자바왕1",
      "contributors": [
        {
          "id": 1,
          "name": "김철수",
          "role": "EDITOR"
        }
      ],
      "category": "COMPUTER_IT",
      "createdAt": "2025-10-01T03:25:00.587962"
    },
    {
      "id": 2,
      "title": "자바왕2",
      "contributors": [
        {
          "id": 1,
          "name": "김철수",
          "role": "EDITOR"
        }
      ],
      "category": "COMPUTER_IT",
      "createdAt": "2025-10-01T03:25:26.491985"
    },
    {
      "id": 3,
      "title": "삼시세끼",
      "contributors": [
        {
          "id": 2,
          "name": "두부",
          "role": "EDITOR"
        }
      ],
      "category": "COMPUTER_IT",
      "createdAt": "2025-10-01T03:25:46.529031"
    }
  ],
  "timestamp": "2025-09-30T20:55:37.637750Z"
}

❌ 오류 응답 (401 UNAUTHORIZED)
```json
HTTP/1.1 401
Content-Type: application/json;

{
  "success": false,
  "message": "password: 비밀번호는 8-30자 입니다., email: 이메일 형식이 올바르지 않습니다.",
  "data": null,
  "timestamp": "2025-10-01T06:41:56.633641Z"
}
```
