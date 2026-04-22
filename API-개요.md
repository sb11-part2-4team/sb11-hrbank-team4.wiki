
## API 개요

### 직원 관리

| Method | Endpoint              | 설명       |
|--------|-----------------------|----------|
| GET    | `/api/employees`      | 직원 목록 조회 |
| POST   | `/api/employees`      | 직원 등록    |
| GET    | `/api/employees/{id}` | 직원 상세 조회 |
| PATCH  | `/api/employees/{id}` | 직원 수정    |
| DELETE | `/api/employees/{id}` | 직원 삭제    |

직원 등록과 수정은 `multipart/form-data` 형식을 사용합니다.

- `employee`: 직원 요청 JSON
- `profile`: 프로필 이미지 파일, 선택값

직원 상태는 다음 값을 사용합니다.

```text
ACTIVE
ON_LEAVE
RESIGNED
```

### 부서 관리

| Method | Endpoint                | 설명       |
|--------|-------------------------|----------|
| GET    | `/api/departments`      | 부서 목록 조회 |
| POST   | `/api/departments`      | 부서 등록    |
| GET    | `/api/departments/{id}` | 부서 상세 조회 |
| PATCH  | `/api/departments/{id}` | 부서 수정    |
| DELETE | `/api/departments/{id}` | 부서 삭제    |

소속 직원이 존재하는 부서는 삭제할 수 없습니다.

### 직원 정보 수정 이력 관리

| Method | Endpoint                | 설명                |
|--------|-------------------------|-------------------|
| GET    | `/api/change-logs`      | 직원 정보 수정 이력 목록 조회 |
| GET    | `/api/change-logs/{id}` | 직원 정보 수정 이력 상세 조회 |

직원 생성, 수정, 삭제 시 변경 이력이 기록됩니다.  
상세 조회에서는 변경된 필드의 이전 값과 이후 값을 확인할 수 있습니다.

이력 유형은 다음 값을 사용합니다.

```text
CREATED
UPDATED
DELETED
```

### 데이터 백업 관리

| Method | Endpoint       | 설명           |
|--------|----------------|--------------|
| GET    | `/api/backups` | 데이터 백업 목록 조회 |
| POST   | `/api/backups` | 데이터 백업 생성    |

백업 상태는 다음 값을 사용합니다.

```text
IN_PROGRESS
COMPLETED
FAILED
SKIPPED
```

백업 완료 시 CSV 파일 형태로 백업 데이터를 제공합니다.  
CSV 파일 네이밍 규칙은 다음과 같습니다.

```text
employee_backup_{backupId}_{timestamp_ms}.csv

예시) employee_backup_31_20260422_113056_345.csv
```

백업 실패 시 로그 파일(.log)을 제공합니다.
로그 파일 네이밍 규칙은 다음과 같습니다.

```text
backup_error_{backupId}_{timestamp_ms}.log

예시) backup_error_33_20260422_134009_619.log
```

백업은 수동 생성뿐 아니라 스케줄러를 통해 주기적으로 자동 실행됩니다.  
기본 백업 주기는 `application.yaml`의 다음 설정으로 관리됩니다.

```yaml
backup:
  interval-ms: 3600000
```

### 대시보드/통계 관리

| Method | Endpoint                            | 설명          |
|--------|-------------------------------------|-------------|
| GET    | `/api/employees/count`              | 조건별 직원 수 조회 |
| GET    | `/api/change-logs/count`            | 수정 이력 건수 조회 |
| GET    | `/api/backups/latest`               | 최근 백업 정보 조회 |
| GET    | `/api/employees/stats/trend`        | 직원 수 추이 조회  |
| GET    | `/api/employees/stats/distribution` | 직원 분포 조회    |

대시보드는 총 직원 수, 최근 일주일 수정 이력 건수, 이번 달 입사자 수, 마지막 백업 시간, 최근 1년 월별 직원 수 변동 추이, 부서별 직원 분포, 직무별 직원 분포 정보를
제공합니다.

### 파일 관리

| Method | Endpoint                   | 설명      |
|--------|----------------------------|---------|
| GET    | `/api/files/{id}/download` | 파일 다운로드 |

직원 프로필 이미지와 백업 파일은 파일 엔티티로 관리되며, 파일 ID를 통해 다운로드할 수 있습니다.