<img width="1027" alt="Screenshot 2024-02-23 at 3 20 32 PM" src="https://github.com/seulee0862/springsecurtity6/assets/84488007/b21477f9-66b8-4858-87fd-6a9e325f50a2">


---

<img width="545" alt="Screenshot 2024-02-23 at 3 23 12 PM" src="https://github.com/seulee0862/springsecurtity6/assets/84488007/32fbe2f5-839c-476c-af7f-4f20e3e95437">

---

```java
package org.springframework.security.web.access.intercept;
public class AuthorizationFilter extends GenericFilterBean {
```

1. AuthorizationFilter 엔드 유저가 접근하고자 하는 URL의 접근을 제한

2. 권한이 없다면 DefaultLoginPageGeneratingFilter

3. UsernamePasswordAuthenictaionFilter
- http로부터 추출한 username, password를 가지고 Userauthenticated 객체 생성