메소드 | 경로 | 설명
------------| ------------ |  ------------
POST |/user/signUUID|UUID 체크인

<img width="246" alt="sign up" src="https://github.com/RunnersHi-Release/RunnersHi_Develop_Server/blob/master/imgs/Splash.png">


# Request Header
```json
{
    "Content-Type" : "application/json"
}
```

# Request body
```json
{
    "uuid" : "sfhuerigs97"
}
```
* uuid : 체크인할 uuid

# Response Body

👤 새로 등록됐을 때

```json
{
    "status": 200,
    "success": true,
    "message": "회원 가입 성공",
    "data": {
        "accessToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VySWR4Ijo0LCJ1dWlkIjoic2ZodWVyaWdzOTciLCJnZW5kZXIiOjIsIm5pY2tuYW1lIjoi65iR65iR7ZWcIOyngOydgCIsImltYWdlIjo4LCJiYWRnZSI6IjAwMDAwMDAwMDAwMCIsImlhdCI6MTYwMDc5NjU1MiwiZXhwIjoxNjAwODE4MTUyLCJpc3MiOiJSVU5ORVInUyBISSJ9.4hi2_8DKuMrR2UdC5EF4EMnIGVwoEKPFSfBjTs2WZkM",
        "nickname": "똑똑한 지은",
        "gender": 2,
        "level": 1,
        "image": 8,
        "badge": [
            false,
            false,
            false,
            false,
            false,
            false,
            false,
            false,
            false,
            false,
            false,
            false
        ],
        "win": 0,
        "lose": 0
    }
}
```

🙎‍♂ 이미 등록돼있을 때

```json
{
    "status": 200,
    "success": true,
    "message": "로그인 성공",
    "data": {
        "accessToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VySWR4IjoyLCJ1dWlkIjoic2ZodWVyaWdzOTM0NSIsImdlbmRlciI6Miwibmlja25hbWUiOiLtmZTqsIAg64KcIOqwgO2drCIsImltYWdlIjo0LCJiYWRnZSI6IjAwMDAwMDAwMDAwMCIsImlhdCI6MTYwMDc5Nzg4MCwiZXhwIjoxNjAwODE5NDgwLCJpc3MiOiJSVU5ORVInUyBISSJ9.5tfjaMh4JFATacAGcTQPyCIJR9RCdJk521SQhrstSU4",
        "nickname": "화가 난 가희",
        "gender": 2,
        "image": 4,
        "badge": [
            false,
            false,
            false,
            false,
            false,
            false,
            false,
            false,
            false,
            false,
            false,
            false
        ],
        "win": 0,
        "lose": 0
    }
}
```

