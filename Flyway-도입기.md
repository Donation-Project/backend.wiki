# Flyway 도입기

## 도입과정

- 기존 프로젝트에서 스키마 구조가 바뀌는 상황이 생기면 초반에는 그냥 단순히  `ddl-auto:create` 로 하고 프로젝트를 진행했습니다.
- 하지만 데이터가 존재할 때 `ddl-auto:create`를 사용하면 테이블을 drop하고 create하기때문에 데이터가 초기화 될것입니다.
- 해결 방법으로 두가지가 있었습니다
    - 방법1 : DB서버에 들어가 스키마를 직접수정한다
        - 매번 수정하는 게 번거롭다
        - 실수하기 좋다
    - 방법2 : Flyway를 사용하여 수정한다
        - DB에 접속해서 TABLE을 직접 건들지 않으며 스키마를 수정한다
        - 형상관리할 수 있다.
- 그래서 형상관리를 할 수 있는 `Flyway` 를 도입하게 되었습니다.

## Flyway 설명

### Flyway란?

- Flyway 공식문서에는 Flyway를 `Flyway is an open-source database migration tool.` 로 **데이터베이스 마이그레이션 도구입니다.**
- `데이터베이스 마이그레이션` 이란 데이터 베이스 스키마의 버전을 관리하기 위한 하나의 방법(데이터 전환)입니다. 즉, **DB형상관리 도구** 입니다.

### Flyway 구조 파악

Flyway를 등록하려는 시점의 db 스키마 구조를 입력해야합니다. 이 파일을 기준으로 flyway가 DB 버전 관리를 하게 됩니다. (예: V1__init.sql)

- V1(**숫자:버전**) __ (`_` **2개를 작성해야한다!**)init(**관련 설명**).sql

![image](https://user-images.githubusercontent.com/105543967/202599484-e895f5eb-66ae-48e5-8ea7-bf01ba2113ac.png)


- **Prefix**
    - **V(Versioned):** 현재버전을 새로운 버전으로 업데이트
    - **U(Undo):** 현재 버전을 이전버전으로 되돌리는 경우
    - **R(Repeatable):** 버전에 관계 없이 매번 실행하는 경우
- **Version**
    - 스크립트의 버전을 이전보다 꼭 높게 적어야 한다.
    - V와 U는 버전을 명시한다.
    - R은 버전을 명시하지 않는다. (매번 실행되기 때문이다)
- **Separator**
    - **무조건 __(언더바 2개)로 작성**
- **Description**
    - 스크립트 내용에 맞게 자유롭게 적는다.
    - 단어 구분은 _(언더바 1개)로 한다.

## 사용

- `build.gradle` 에 `flyway`추가

```java
dependencies {
		implementation 'org.flywaydb:flyway-mysql'
}
```

- `resources` 폴더안에 `db.migration` 폴더 추가 후 V01__init.sql 파일 생성
    - V01__init.sql은 초기 데이터베이스 스키마 설정을 넣는다.

```sql
CREATE TABLE if not exists users
(
    user_id      bigint PRIMARY KEY AUTO_INCREMENT,
    email     varchar(255) UNIQUE NOT NULL,
    password     varchar(255),
    name         varchar(255),
    profile_image varchar(255),
    role         varchar(255),
    provider      varchar(255),
    provider_id   varchar(255),
    metamask     varchar(255),
    create_at    timestamp,
    update_at    timestamp
) engine = InnoDB;
...
```

> `db.migration` 의 위치를 바꾸고 싶다면 flyway프로포티 중 `flyway.locations` 설정을 내가 원하는 위치로 커스텀 할 수 있습니다.
> 
- 이후 데이터베이스 스키마 수정이 있을때 Flyway를 사용하여 변경합니다.

## 프로젝트를 하면서 만난 에러

```sql
org.springframework.beans.factory.BeanCreationException: Error creating bean with name '**flywayInitializer**' defined in class path resource [org/springframework/boot/autoconfigure/flyway/FlywayAutoConfiguration$FlywayConfiguration.class]: Invocation of init method failed; nested exception is org.flywaydb.core.api.exception.FlywayValidateException: Validate failed: **Migrations have failed validation**
**Detected failed migration to version 1** (init).
Please remove any half-completed changes then run repair to fix the schema history.
Need more flexibility with validation rules? Learn more: [https://rd.gt/3AbJUZE](https://rd.gt/3AbJUZE)
```

- **한번 flyway로 서비스를 모두 올린 후 일부 파일을 수정하여 checksum이 틀어지게 되어 발생하는 에러입니다**
- flyway_schema_history 테이블에서 해당 row를 포함한 이후 row를 삭제하고 다시 올립니다
- checksum을 강제로 수정하고 (repair 또는 수동으로 수정) success를 1로 돌립니다