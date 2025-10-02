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
<summary><code>POST /api/admin/books </code> - 책 등록 </summary>
</details>



## 📚 Review API
<details>
<summary><code>POST /auth/signup</code> - 회원가입</summary>
</details>

## 📚 SearchHistory API
<details>
<summary><code>POST /auth/signup</code> - 회원가입</summary>
</details>