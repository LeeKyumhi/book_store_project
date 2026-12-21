# book_store_project

코드잇 부트캠프에서 스프링 부트 서버를 Docker 이미지로 만들어 AWS에 자동 배포하는 과정을 연습한 코드입니다.

## 학습 내용
- Docker 멀티 스테이지 빌드: Gradle 빌드 단계와 JRE 실행 단계를 나눠 이미지를 만듭니다.
- GitHub Actions 배포: main에 push하면 이미지를 빌드해 ECR에 올리고 ECS 서비스에 배포합니다. 커밋 해시를 이미지 태그로 쓰고, AWS 인증은 OIDC 역할로 합니다.
- 환경변수 설정: `application.yaml`에서 DB 접속 정보, ddl-auto, S3 버킷, 리전을 환경변수로 덮어쓸 수 있게 합니다.
- 의존성: Spring Data JPA, PostgreSQL 드라이버, AWS SDK S3, Lombok을 추가하고 파일 업로드 크기 제한을 10MB로 설정합니다.
- 간단한 REST 엔드포인트: `GET /v1/hi`가 문자열을 반환합니다.

## 파일
| 파일 | 내용 |
|---|---|
| `src/main/java/com/example/book_store_project/BookStoreProjectApplication.java` | 스프링 부트 시작 클래스 |
| `src/main/java/com/example/book_store_project/HoController.java` | `/v1/hi` 확인용 컨트롤러 |
| `src/main/resources/application.yaml` | DB, JPA, 파일 업로드, S3 설정 |
| `Dockerfile` | 멀티 스테이지 이미지 빌드, 8080 포트, 헬스체크 |
| `.github/workflows/deploy.yml` | ECR push, ECS 태스크 정의 갱신, 배포 워크플로 |
| `qodana.yaml` | Qodana 코드 분석 설정 |

## 실행
PostgreSQL을 `localhost:5432`에 띄운 뒤 IntelliJ에서 `BookStoreProjectApplication`을 실행하거나 `./gradlew bootRun`을 사용합니다. 접속 정보는 `SPRING_DATASOURCE_URL`, `SPRING_DATASOURCE_USERNAME`, `SPRING_DATASOURCE_PASSWORD` 환경변수로 바꿀 수 있습니다.
Docker로는 `docker build -t bookstore .`로 이미지를 만듭니다.
