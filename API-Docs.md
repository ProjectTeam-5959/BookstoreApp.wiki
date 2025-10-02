# API Documentation

## 📚 Auth API

<details>
<summary><code>POST api/auth/signup</code> - 회원가입</summary>


#### ✅ 요청(Request)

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

### ✅ 성공 응답 (Response) 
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
### ❌ 오류 응답 (400 BAD_REQUEST)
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
### ❌ 오류 응답 (409 CONFLICT)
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

### ❌ 오류 응답 (500 INTERNAL SERVER ERROR)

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
### ✅ 요청(Request)
| 필드 | 타입 | 설명 |
|------|------|------|
| email | String | 사용자 이메일 |
| password | String | 비밀번호 |

### ✅ 성공 응답 (Response) 


</details>


## 📚 User API
<details>
<summary><code>POST api/users/</code> - 회원가입</summary>
</details>

## 📚 Library API
<details>
<summary><code>POST /auth/signup</code> - 회원가입</summary>
</details>

## 📚 Book API
<details>
<summary><code>POST /auth/signup</code> - 회원가입</summary>
</details>

## 📚 Review API
<details>
<summary><code>POST /auth/signup</code> - 회원가입</summary>
</details>

## 📚 SearchHistory API
<details>
<summary><code>POST /auth/signup</code> - 회원가입</summary>
</details>