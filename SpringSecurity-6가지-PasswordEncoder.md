# 권장하는 PasswordEncoder

## BCryptPasswordEncoder
- 1999년에 발명된 Bcrypt 해싱알고리즘 사용합니다.
- Log round(암호화 강도라고 이해)에 따라 암호화의 강도가 더 높아지는 특징을 갖고있습니다.
$2a$10$u2KmEOaJyTs9/KyF8ldzI.b56mYJshYaC7fHDDwdHdr7ioNTMKWTW <- 여기서 $2a$10의 10이 로그라운드를 뜻합니다.

## SCryptPAsswordEncoder
- Bcrpyt보다 더 강력한 암호화 기법입니다.   
해싱 알고리즘의 연산뿐만 아니라 메모리를 같이 요구하기 때문입니다.

## Argon2PasswordEncoder
- 가장 강력한 암호화기법으로 해싱알고리즘, 메모리에 더불어 다중 스레드라는 자원을 추가로 사용해야하기 때문입니다.
  
 
---
  
  

  
  

# 권장하지 않는 PasswordEncoder

## NoOpPasswordEncoder
- 비밀번호를 일반 Text로 취급합니다.

## StandardPasswordEncodered
- 무작위 [솔트](https://ko.wikipedia.org/wiki/%EC%86%94%ED%8A%B8_(%EC%95%94%ED%98%B8%ED%95%99))값, SHA-256 해싱알고리즘을 사용하며  
오직 레거시를 위해서만 존재합니다. Spring security는 해당 암호화를 권장하지 않습니다.

## Pbkdf2PAsswordEncoder
- 무작위 공격에 취약한 암호화, GPU, CPU의 발전으로 더욱 취약해졌기에 권장하지 않습니다.