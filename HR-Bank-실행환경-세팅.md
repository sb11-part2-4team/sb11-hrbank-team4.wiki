
## 실행 환경

### 필수 요구사항

- Java 17
- PostgreSQL
- Gradle Wrapper 사용 가능 환경

### 환경 변수

애플리케이션 실행 전 다음 환경 변수를 설정해야 합니다.

```bash
export DB_URL=jdbc:postgresql://localhost:5432/mydb
export DB_USERNAME=your_username
export DB_PASSWORD=your_password
```

`DB_URL`을 지정하지 않으면 기본값으로 다음 주소를 사용합니다.

```text
jdbc:postgresql://localhost:5432/mydb
```

### 데이터베이스 초기화

초기 테이블 생성 SQL은 다음 파일에 정의되어 있습니다.

```text
src/main/resources/v1.0.0_hr_bank.sql
```

PostgreSQL 데이터베이스에 해당 SQL을 실행한 뒤 애플리케이션을 실행합니다.
