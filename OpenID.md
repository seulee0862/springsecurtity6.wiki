## OpenId

- OpenID Connect는 Auth2.0 프레임워크 위에 있는 프로토콜입니다. Auth2.0이 범위를 포함하는 액세스 토큰을 통해 인증을 제공하는 반면,  
 OpenID Connect는 신원을 위한 새로운 정보 및 클레임이 포함된 새로운 ID 토큰을 도입하여 인증을 제공합니다.
- ID 토큰을 통해 OpenID Connect는 애플리케이션 간의 신원 정보 공유에 관한 표준을 제공합니다.
```
OpenID 연결 흐름은 인증과 동일하게 보이지만. 유일한 차이점은 Scope로 OpenId도 사용된다는 점이며  
클라이언트가 access_token과 함께 id_token를 모두 받습니다.
```

OAuth 2.0에 OPEN ID를 추가하기 위한 세부사항
1  profile, email, address 3가지로 scope를 표준화 합니다.
2. id_token은 JWT를 표준으로 사용합니다.
3. /userInfo를 신원정보 요청 엔드포인트 표준으로 사용합니다.

---
<img width="565" alt="Screenshot 2024-03-03 at 8 17 41 PM" src="https://github.com/seulee0862/springsecurtity6/assets/84488007/6380d56a-b271-4bc2-82c9-31cccb951f1c">

<img width="601" alt="Screenshot 2024-03-03 at 8 17 53 PM" src="https://github.com/seulee0862/springsecurtity6/assets/84488007/b122ee81-c6d1-44a9-b42a-cf56a3c42a3f">

