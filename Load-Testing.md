# 여기살각 집 평가 API 부하 테스트와 모니터링

**여러 사용자가 동시에 집을 평가하면 어느 시점부터 느려지고, 그때 서버 안에서는 무슨 일이 일어날까?** 이 질문에 답하기 위해 k6로 요청을 보내고, 같은 시간대의 응답 지연과 서버 자원 사용량을 비교한다.

[이슈 #372](https://github.com/live-here-6/live-here/issues/372) · [구현 PR #373](https://github.com/live-here-6/live-here/pull/373) · [실행 가이드](https://github.com/live-here-6/live-here/blob/41d97b6855b09ee38446fce60c18386390be859b/load-test/README.md) · [테스트 코드](https://github.com/live-here-6/live-here/blob/41d97b6855b09ee38446fce60c18386390be859b/load-test/evaluation.js)

> **검증 범위 · 2026-12-16 · 기준 커밋 `41d97b6`**
> 로컬 PostgreSQL 16에서 백엔드 테스트 500개가 통과했다. 별도 실행 옵션이 필요한 벤치마크 1개는 제외했다. Docker k6로 평가 1건을 실행하고 응답과 히스토그램 생성을 확인했다.
> [PR #373](https://github.com/live-here-6/live-here/pull/373)이 dev에 병합됐고 [앱 배포](https://github.com/live-here-6/live-here/actions/runs/49732253249)가 성공했다. EC2에서 Prometheus와 Grafana를 설치하고 [10·30·50 VU 측정](https://github.com/live-here-6/live-here/wiki/Load-Test-2026-12-16)을 마쳤다.

## 1. 집 평가에서 무엇을 측정하나

사용자가 집 조건을 제출하면 [총평가 서비스](https://github.com/live-here-6/live-here/blob/41d97b6855b09ee38446fce60c18386390be859b/backend/src/main/java/com/livehere/backend/domain/evaluation/service/TotalEvaluationService.java)가 다음 순서로 처리한다.

1. 사용자의 직장, 선택 시설, 중요도를 DB에서 읽는다.
2. 주변 실거래를 조회하고 환산월세를 비교해 가격 점수를 계산한다.
3. 출퇴근과 생활시설 조회를 병렬로 진행한다. 두 작업이 모두 끝나면 유효한 항목의 비중으로 점수를 합산한다.
4. 총점과 판정을 반환한다. 결과 화면에서 중요도만 바꾸면 프론트가 다시 계산하므로 이 동작은 부하 대상에서 제외한다.

측정 대상은 **`POST /api/evaluations` 한 경로**다. 로그인, 지도 렌더링, 저장, 동네 추천은 포함하지 않는다. 카카오 호출은 고정 응답으로 바꾸고 인증·DB·점수 계산은 유지한다. 외부 API 대기 시간과 한도 소모를 줄이고, 같은 입력에서 서버 처리 비용이 어떻게 달라지는지 비교할 수 있다.

## 2. 요청 하나가 그래프로 보이기까지

```mermaid
flowchart TD
    K["Mac · k6"] -->|"평가 요청과 응답 시간 측정"| A["Spring Boot · 집 평가 API"]
    A --> D["PostgreSQL · 내 기준과 실거래"]
    A --> M["카카오 모의 응답 · 출퇴근과 생활시설"]
    A --> I["Micrometer · 요청 시간과 JVM 지표 기록"]
    I --> E["Actuator · 지표 조회 경로 제공"]
    P["Prometheus · 시계열 저장"] -->|"30초마다 지표 읽기"| E
    G["Grafana · 대시보드"] -->|"PromQL로 기간별 조회"| P
```

| 도구 | 어디에서 동작하나 | 무엇을 알 수 있나 |
| --- | --- | --- |
| k6 | Mac의 Docker | 요청을 보낸 쪽이 얼마나 기다렸고, 실제로 올바른 평가 결과를 받았는가 |
| Micrometer | Spring Boot 앱 내부 | API가 몇 번 호출됐고 처리 시간이 어떤 구간에 분포하는가. JVM 힙과 DB 풀 상태는 어떤가 |
| Actuator | Spring Boot 앱 내부 | 앱 상태와 Micrometer가 기록한 지표를 어느 경로로 읽을 수 있는가 |
| Prometheus | 서버의 별도 컨테이너 | 일정 간격으로 읽은 지표가 시간에 따라 어떻게 변했는가 |
| Grafana | 서버의 별도 컨테이너 | 지연이 커진 시간대에 CPU·힙·GC·DB 대기가 함께 변했는가 |

**예를 들어 평가 한 건이 0.8초 걸렸다면** Micrometer는 요청 수와 누적 시간, 0.8초를 포함하는 히스토그램 구간의 누적 건수를 갱신한다. Actuator가 이 값을 노출하고 Prometheus가 읽어 저장한다. Grafana에서 기간을 선택하면 Prometheus가 쿼리를 계산하고 Grafana가 결과를 그린다.

30초마다 읽어도 그 사이에 완료된 요청은 누적 카운터에 반영된다. 다만 수집 사이의 짧은 메모리 급증은 놓칠 수 있다. 앱이 재시작하면 카운터도 초기화되므로 재시작 시각을 기록한다.

## 3. 설정 파일은 어디에 있나

파일 링크는 테스트 기준 커밋에 고정했다. [일반 앱 배포](https://github.com/live-here-6/live-here/blob/41d97b6855b09ee38446fce60c18386390be859b/.github/workflows/deploy.yml)는 백엔드 JAR와 프론트 빌드 결과를 전송한다. **모니터링 컨테이너, Nginx 설정과 대시보드는 별도 적용 대상**이다.

| 파일 | 역할과 확인할 값 |
| --- | --- |
| [build.gradle](https://github.com/live-here-6/live-here/blob/41d97b6855b09ee38446fce60c18386390be859b/backend/build.gradle) | Actuator와 Prometheus용 Micrometer 레지스트리를 앱에 추가한다. |
| [application.yaml](https://github.com/live-here-6/live-here/blob/41d97b6855b09ee38446fce60c18386390be859b/backend/src/main/resources/application.yaml) | 관리 포트를 `127.0.0.1:9091`로 분리한다. `health`와 `prometheus`를 노출하고 HTTP 요청 시간 히스토그램을 켠다. |
| [SecurityConfig.java](https://github.com/live-here-6/live-here/blob/41d97b6855b09ee38446fce60c18386390be859b/backend/src/main/java/com/livehere/backend/domain/auth/config/SecurityConfig.java) | 두 관리 경로의 GET 요청은 루프백에서 허용한다. 그 외 Actuator 경로는 차단한다. |
| [nginx-livehere.conf](https://github.com/live-here-6/live-here/blob/41d97b6855b09ee38446fce60c18386390be859b/deploy/nginx-livehere.conf) | 외부의 `/actuator`와 하위 경로를 차단하는 템플릿이다. 기존 배포 확인 경로 `/api/health`는 유지한다. |
| [docker-compose.yml](https://github.com/live-here-6/live-here/blob/41d97b6855b09ee38446fce60c18386390be859b/deploy/monitoring/docker-compose.yml) | Linux 호스트 네트워크를 사용해 앱의 루프백에 접근한다. 두 서비스 모두 루프백에만 바인딩하고 데이터는 각각 별도 볼륨에 보관한다. |
| [prometheus.yml](https://github.com/live-here-6/live-here/blob/41d97b6855b09ee38446fce60c18386390be859b/deploy/monitoring/prometheus.yml) | `livehere` 대상에서 30초마다 `/actuator/prometheus`를 읽고 7일 보관한다. |
| [datasources.yml](https://github.com/live-here-6/live-here/blob/41d97b6855b09ee38446fce60c18386390be859b/deploy/monitoring/datasources.yml) | Grafana 시작 시 Prometheus를 기본 데이터 소스로 등록한다. 조회 간격 기준은 30초다. |
| [application-load-test.yaml](https://github.com/live-here-6/live-here/blob/41d97b6855b09ee38446fce60c18386390be859b/backend/src/main/resources/application-load-test.yaml) | 테스트 앱을 `127.0.0.1:18080`에서 실행한다. 한도 기본값은 하루 100,000회, 분당 30,000회다. 기존 환경 변수가 있으면 실제 적용값을 확인한다. |
| [LoadTestConfig.java](https://github.com/live-here-6/live-here/blob/41d97b6855b09ee38446fce60c18386390be859b/backend/src/main/java/com/livehere/backend/global/config/LoadTestConfig.java) | 테스트 프로필에서 주소·대중교통·시설 조회에 고정 응답을 사용한다. |
| [LoadTestController.java](https://github.com/live-here-6/live-here/blob/41d97b6855b09ee38446fce60c18386390be859b/backend/src/main/java/com/livehere/backend/global/LoadTestController.java) | 인증된 `GET /api/load-test`가 테스트 프로필에서만 확인 문자열을 반환한다. |
| [evaluation.js](https://github.com/live-here-6/live-here/blob/41d97b6855b09ee38446fce60c18386390be859b/load-test/evaluation.js) | 프로필 확인, 평가 요청, 응답 검증, 성공 시간과 실패율 집계, 중단 조건을 정의한다. |

### 설치 후 어떻게 확인하나

| 구성 | 설정값 | 확인 기준 |
| --- | --- | --- |
| 앱 | 일반 8080 / 테스트 18080 / 관리 9091 | 일반 서비스의 `/api/health`는 정상이고 관리 포트에서 `health`가 UP이다. 외부의 관리 경로는 차단된다. |
| Prometheus | v3.13.7 · 9090 · 메모리 상한 256MiB | `up{job="livehere"}`가 1이다. 0이면 최근 수집 실패, 결과가 비어 있으면 대상과 쿼리 조건부터 확인한다. |
| Grafana | 13.4.0 · 3000 · 메모리 상한 192MiB | SSH 터널을 통해 접속하고 Explore에서 같은 쿼리가 1인지 확인한다. |

저장소의 Compose는 **데이터 소스**를 등록한다. 별도 전달용 설치 스크립트에는 **대시보드**를 자동으로 불러오는 `provider.yml`과 패널을 정의한 `dashboard.json`도 들어 있다. 저장소 설정만 적용했다면 5절 쿼리로 패널을 만들 수 있다.

두 컨테이너의 메모리 상한 합계는 448MiB다. 실제 사용량은 달라진다. [배포 구성](https://github.com/live-here-6/live-here/blob/41d97b6855b09ee38446fce60c18386390be859b/deploy/README.md)상 2GB 인스턴스에 앱·DB·Nginx도 함께 있으므로 테스트 전후 `free -m`의 available과 스왑, `docker stats --no-stream`, `df -h`를 같이 확인한다. JVM 힙 그래프만으로 서버 전체 메모리를 판단할 수 없다. 7일 보관 설정에도 별도 디스크 용량 상한은 없다.

## 4. EC2에서 실행하는 순서

**배포와 부하 테스트는 서로 다른 작업이다.** `dev`에 머지하면 소스가 합쳐진다. GitHub Actions의 [Deploy](https://github.com/live-here-6/live-here/actions/workflows/deploy.yml)에서 `dev`를 선택해 **Run workflow**를 누르면 해당 브랜치의 프론트와 백엔드를 빌드하고 EC2의 웹 파일과 JAR를 교체한다. Spring Boot를 재시작하고 최대 2분 동안 `/api/health`를 확인한다. 재시작 중 요청이 잠시 실패할 수 있다. 이 작업은 모니터링 설치나 k6 실행을 포함하지 않는다.

| 순서 | 담당 위치 | 다음 단계로 넘어갈 기준 |
| --- | --- | --- |
| 1. 점검 | EC2 | 서비스 응답, 포트 충돌, 메모리와 디스크 여유를 확인한다. |
| 2–3. 백업·재부팅 | AWS와 EC2 | 점검 시간을 확보하고 백업 대상 볼륨, 스냅샷 완료, 재부팅 후 앱과 DB 상태를 확인한다. |
| 4. 앱 배포 | GitHub Actions | 대상 커밋의 Deploy 성공을 확인한다. 같은 커밋이 이미 배포됐다면 중복 실행하지 않는다. |
| 5. 모니터링 | EC2와 Mac | Nginx 설정 백업·검사 후 차단 규칙을 반영한다. 관리 경로 차단, Prometheus 수집, Grafana 그래프를 확인한다. |
| 6. 평가 테스트 | Mac → SSH 터널 → EC2 | 확인 요청 1건 성공 후 10·30·50 VU를 각 1분씩 따로 실행한다. 구간마다 결과와 서버 상태를 확인한다. |
| 7. 복구 | EC2와 실제 서비스 | 테스트 앱 종료, 기존 프로필·한도와 운영 앱 응답, 사이트 로그인, 테스트 경로 비활성화를 확인한다. |

> [!WARNING]
> 전달용 스크립트의 6번은 같은 EC2에서 **운영 앱을 멈추고** 테스트 앱을 실행한다. DB는 계속 사용하지만 Nginx가 바라보는 8080이 비어 일반 사용자의 API 요청이 실패한다. 점검 시간에만 실행하고, 서비스 중단이 어렵다면 별도 환경을 사용한다. 자동 복구 타이머가 있더라도 복구 결과를 직접 확인한다. 7번은 이전 배포 버전이나 DB를 복원하지 않는다.

### 누가 어디서 실행하나

- **개발 담당자**는 앱 계측, 테스트 프로필, k6 시나리오와 로컬 검증을 맡는다. [프로필 테스트](https://github.com/live-here-6/live-here/blob/41d97b6855b09ee38446fce60c18386390be859b/backend/src/test/java/com/livehere/backend/global/config/LoadTestProfileTests.java)는 인증과 고정 응답을, [접근 제한 테스트](https://github.com/live-here-6/live-here/blob/41d97b6855b09ee38446fce60c18386390be859b/backend/src/test/java/com/livehere/backend/global/config/MonitoringTests.java)는 일반 프로필에서의 테스트 경로 비활성화와 관리 경로 접근 제한을 확인한다.
- **서버 담당자**는 본인의 SSH 접근 권한으로 EC2 상태와 백업을 확인하고 모니터링을 설치한다. Mac에서 k6를 실행하고 테스트 직후 운영 상태를 확인한다. 개인키를 공유할 필요는 없다.
- **팀**은 k6 결과와 Grafana 지표를 비교하고 다음 개선 과제를 정한다.

### k6가 검증하는 조건

- 테스트 계정에 직장과 생활시설을 하나 이상 등록한다. [Mac 실행 가이드](https://github.com/live-here-6/live-here/blob/41d97b6855b09ee38446fce60c18386390be859b/load-test/README.md)에 따라 전용 계정의 액세스 토큰을 사용한다. 토큰과 화면에 표시되는 비밀번호는 결과에 첨부하지 않는다.
- 시작 전에 인증한 `GET /api/load-test`가 `load-test`를 반환해야 한다. 평가 응답에서는 숫자형 표시 점수, 출퇴근 30분, 첫 시설 도보 7분을 확인한다. 7분은 [기존 계산식](https://github.com/live-here-6/live-here/blob/41d97b6855b09ee38446fce60c18386390be859b/backend/src/main/java/com/livehere/backend/domain/score/ScoreCalculator.java)에 따라 400m × 1.3 ÷ 80을 반올림한 값이다.
- VU는 가상 사용자다. 각 VU는 요청이 끝나면 0.2초 쉬고 다시 요청한다. **50 VU가 초당 50건을 뜻하지 않는다.** 응답이 느려지면 같은 VU에서 초당 처리량이 줄 수 있다.
- 모든 VU가 같은 계정과 집 조건을 사용한다. 여러 계정과 다양한 지역에서 발생하는 실제 트래픽을 대표하지 않는다. 가격 자료가 부족해도 평가가 성공할 수 있으므로 거래 건수와 가격 점수 유무도 기록한다.
- 인증·한도 오류나 예상과 다른 정상 응답이면 즉시 중단한다. 누적 실패율이 5% 이상이면 k6가 임계값을 평가할 때 중단한다. **5%는 중단 기준**이다. 서버 메모리가 급감하거나 스왑 사용이 급증하면 수동으로 중단하고 복구한다.

## 5. 결과를 읽는 방법

### 왜 평균과 함께 p95를 보나

**p95가 800ms**라는 말은 관측한 요청 중 약 95%가 0.8초 이내에 끝났다는 뜻이다. 성공률은 별도 지표다.

예를 들어 요청 100건 중 90건은 0.1초, 10건은 5초라면 평균은 0.59초, 중앙값은 0.1초, p95는 5초다. 평균이 1초 미만이어도 10건은 5초를 기다렸다. 이 예시는 지표를 설명하기 위한 가상의 값이다.

| 질문 | 먼저 볼 값 | 해석할 때 주의할 점 |
| --- | --- | --- |
| 요청한 쪽이 얼마나 기다렸나 | k6 `evaluation_duration`의 p(95) | 성공한 평가만 집계한다. SSH 터널과 네트워크 시간이 포함된다. 기본 `http_req_duration`에는 프로필 확인도 섞인다. |
| 올바른 결과를 받았나 | k6 `evaluation_failed` | HTTP 오류와 응답 내용 검증 실패를 모두 센다. 실패가 늘면 성공 p95만 좋아 보일 수 있다. |
| 앱 처리도 느려졌나 | Prometheus HTTP 히스토그램 | 버킷별 누적 건수로 추정한 값이다. 동일 경로·상태 코드·시간대를 맞춰 비교한다. |
| 어떤 자원이 부족했나 | 힙·GC 정지 시간·DB 풀·CPU·서버 메모리 | 시간대가 겹치면 원인 후보로 기록하고 같은 조건에서 한 변수씩 바꿔 재측정한다. |

### Grafana Explore에서 바로 쓸 수 있는 PromQL

**성공한 평가 API의 최근 2분 p95(초)**

```promql
histogram_quantile(
  0.95,
  sum by (le) (
    rate(http_server_requests_seconds_bucket{
      job="livehere", method="POST", uri="/api/evaluations", status=~"2.."
    }[2m])
  )
)
```

`rate`는 누적 건수의 초당 증가율을 계산한다. `le`는 각 구간의 상한이다. 구간별 증가율을 모으면 `histogram_quantile`이 95% 지점을 추정한다. HTTP 200이지만 본문 검증에 실패한 응답은 이 쿼리에 포함될 수 있다.

**상태 코드별 초당 요청 수**

```promql
sum by (status) (
  rate(http_server_requests_seconds_count{job="livehere",method="POST",uri="/api/evaluations"}[2m])
)
```

30초 수집에 1분 테스트라 구간당 새 표본은 약 2개다. 2분 이동 구간에는 직전 부하 단계나 준비 요청이 섞일 수 있다. **단계별 비교표는 k6 결과로 채우고** Grafana는 같은 시간대의 흐름을 확인할 때 사용한다.

| 관찰한 현상 | 다음에 확인할 내용 |
| --- | --- |
| p95가 오르고 DB 대기 수가 늘었다 | `hikaricp_connections_active`와 `hikaricp_connections_pending`을 비교한다. 풀 상한과 쿼리 실행 시간을 함께 확인한다. |
| 힙이 반복해서 늘었다 줄어든다 | 정상적인 GC 주기일 수도 있다. `jvm_memory_used_bytes{area="heap"}`의 회수 후 기준선과 `jvm_gc_pause_seconds_sum` 증가량을 비교한다. |
| k6만 느리고 서버 지표는 비슷하다 | SSH 터널, Mac 자원 사용량, 집계 구간 차이를 먼저 확인한다. |
| 401 또는 429가 많다 | 토큰 만료, 테스트 프로필, 한도 설정부터 확인한다. 이 구간으로 서버의 최대 처리량을 판단하지 않는다. |
| 그래프가 비어 있다 | 수집 상태와 시간 범위, 실제 지표 이름, 평가 요청 발생 여부를 확인한다. 빈 그래프를 0으로 기록하지 않는다. |

## 6. 측정 기록

### [2026-12-16 · EC2 부하 테스트 결과와 Grafana 분석](https://github.com/live-here-6/live-here/wiki/Load-Test-2026-12-16)

| VU | 평가 요청 | 초당 평가 건수 | 성공 p95 | 실패 |
| ---: | ---: | ---: | ---: | ---: |
| 10 | 2,269 | 37.70 | 106.75ms | 0건 |
| 30 | 6,843 | 113.49 | 121.32ms | 0건 |
| 50 | 10,710 | 160.30 | 179.46ms | 12건 (0.11%) |

50 VU에서 발생한 타임아웃 12건은 성공 p95에 포함되지 않는다. [상세 보고서](https://github.com/live-here-6/live-here/wiki/Load-Test-2026-12-16)에서 실행 조건, 구간별 자원 사용량, DB 대기와 타임아웃의 관측 시각, 다음 검증 항목을 확인할 수 있다.

### 공식 문서

- [Spring Boot의 Micrometer 지표와 자동 설정](https://docs.spring.io/spring-boot/reference/actuator/metrics.html)
- [Prometheus 히스토그램과 분위수 계산](https://prometheus.io/docs/practices/histograms/)
- [Grafana의 Prometheus 데이터 소스](https://grafana.com/docs/grafana/latest/datasources/prometheus/)
- [k6 실행 중단 조건과 임계값](https://grafana.com/docs/k6/latest/using-k6/thresholds/)
