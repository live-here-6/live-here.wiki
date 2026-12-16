# 여기살각

전월세 후보 집의 가격·출퇴근·생활시설을 사용자의 기준으로 평가하는 서비스입니다.

## 성능과 운영

### [2026-12-16 · 집 평가 API 부하 테스트 결과](https://github.com/live-here-6/live-here/wiki/Load-Test-2026-12-16)

10·30 VU에서는 실패가 없었고, 50 VU에서 10,710건 중 12건이 시간 초과로 실패했습니다. [구간별 k6 결과와 Grafana 화면, 후속 검증 계획](https://github.com/live-here-6/live-here/wiki/Load-Test-2026-12-16)을 확인할 수 있습니다.

### [집 평가 API 부하 테스트와 모니터링](https://github.com/live-here-6/live-here/wiki/Load-Testing)

동시에 여러 명이 집을 평가할 때 응답이 느려지는 이유를 어떻게 찾는지 정리했습니다.

| 궁금한 내용 | 문서 위치 |
| --- | --- |
| Actuator, Micrometer, Prometheus, Grafana가 각각 하는 일 | 1–2절 · 요청 흐름과 수집 원리 |
| 설정 파일, 메모리 제한, 배포와 테스트 순서 | 3–4절 · 구성과 실행 |
| p95, 실패율, JVM과 DB 지표를 함께 읽는 방법 | 5절 · Grafana 쿼리와 해석 |
| 동시 사용자 수에 따른 성능 변화 | 6절 · 실측 결과 요약 |

[실행 가이드](https://github.com/live-here-6/live-here/blob/dev/load-test/README.md) · [이슈 #372](https://github.com/live-here-6/live-here/issues/372) · [PR #373](https://github.com/live-here-6/live-here/pull/373)
