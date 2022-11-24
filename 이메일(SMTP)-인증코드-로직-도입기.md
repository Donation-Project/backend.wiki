### 도입과정
- 회원가입절차가 오직 FORM 기반 회원가입으로 프로젝트가 진행됨에 따라 가입 절차에 추가적인 검증이 필요하다고 생각했습니다.
- 추가적인 이벤트 로직발생시 회원의 이메일 정보가 검증되어야 한다고 판단하여 이메일 검증 로직을 추가하였습니다.

### 스프링 이메일 발신 기능 
```
spring.mail.host=smtp.gmail.com
spring.mail.port=587
spring.mail.username=<email>
spring.mail.password=<password>
spring.mail.properties.mail.smtp.auth=true
spring.mail.properties.mail.smtp.starttls.enable=true
```

### 구조
- 사용자가 이메일 정보가 담긴 DTO로 인증코드 요청시 이메일로 인증코드가 발송된다.
- 사용자는 이메일에 수신된 인증코드를 통하 5분이내에 검증요청을 보낸다.

### 백엔드
- 사용자의 이메일은 회원가입전이기 때문에 보안상 유지가 되어야한다. 
  - 데이터베이스에 저장시 인코딩과정을 거쳐 저장한다.
- 인증코드는 언제든지 재요청 가능해야한다.
  - 데이터베이스의 저장되어있는 정보를 수정/삭제 후 재 저장