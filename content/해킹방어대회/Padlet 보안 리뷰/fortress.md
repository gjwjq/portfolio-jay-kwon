# FORTRESS · 방과 후 탈출 보안 리뷰

- **등록자** 정지훈
- **점검일** 2026년 12월 8일
- **점검 주소** [Padlet에 등록된 페이지](https://fortress-escape.fortress-escape.workers.dev/)

## 점검 결과

등록 주소에 일반 HTTPS GET 요청을 보냈고 `HTTP 200` 응답을 받았다.

| 확인 항목 | 응답에서 관찰한 값 |
| --- | --- |
| HSTS | 응답 헤더 확인 |
| CSP | 응답 헤더 확인 |
| 프레임 삽입 제한 | `frame-ancestors 'none'`, `X-Frame-Options: DENY` |

## 보안 설정 및 개선 방안

점검한 항목에서 보안 헤더 누락이나 인라인 스크립트 허용을 확인하지 못했다. 이 결과는 공개 페이지 응답에 한정된다.

## 미검증 항목

완주 기록이나 진행 상태를 저장한다면 기록 제출과 읽기 권한. 공개 응답을 확인한 범위 밖이다.

출처 [해킹방어대회 등록 게시판](https://padlet.com/junyis/2026-2-2-15-s023rrh6rran94j14ohs)
