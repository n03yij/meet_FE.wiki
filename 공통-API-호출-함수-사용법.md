### 개요
[Request]<br><br>
auhInterceptor.tsx : 페이지 접속시, 로그인 여부, 권한 승인 여부 확인<br>
axios.ts : 로그인이 필요한 api 호출시, 자동으로 header에 accessToken 설정 <br>

[Response]<br><br>
axios.ts
- 401에러에 대한 동작
  1. accessToken refresh 자동화
  2. 로그인 페이지로 redirect 자동화
- Promise 객체로 부터 응답 객체 추출

response
```
{
    "code": "401 UNAUTHORIZED",
    "message": "유효하지 않은 토큰 입니다.",
    "data": null
}
```
- response.code가 200이 아닐경우, Promise.reject를 반환함으로써, 에러로 처리될 수 있도록 설정

### 사용방법

- get, delete
```
server.get(url)
      .then((response) => {
        //성공시 동작
      })
      .catch((error) => {
        //실패시 동작;
      });
```
- post, put
```

   server.post("/auth/token/refresh", {
          data: {
            refreshToken: refreshToken,
          },
        })
        .then((response) => {
           //성공시 동작
        })
        .catch((refreshError) => {
           //실패시 동작
        });
```

