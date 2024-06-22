# 사용자 등록
- forum의 새 사용자를 등록한다.

## Schema

```http
url: /users
methods: POST
Content-type: application/json
```

## Request

```json
{
  "username": "string",
  "password": "string",
  "email": "string"
}
```

## Response
```http
HTTP/1.1 200 OK
Content-Length: 0
```
