# Cyber Quiz Arena 보안 리뷰

- **대상** [Cyber Quiz Arena](https://quiz-game-2026.onrender.com/)
- **점검 시각** 2026년 12월 8일 15:40 KST
- **점검 범위** 대회 등록 화면에서 주소를 확인하고 공개 첫 화면에 일반 HTTPS GET 요청을 보냈다. 응답 헤더와 페이지 제목을 확인했다.

## 사이트 개요

공개 첫 화면의 제목은 ‘Cyber Quiz Arena | Security Lab & Quiz Game’이다.

## 확인 결과

| 항목 | 관찰값 |
| --- | --- |
| 첫 화면 | HTTPS로 HTTP 200 응답 |
| HTTPS 강제 정책 | `Strict-Transport-Security` 응답 헤더 미설정 |
| 콘텐츠 보안 정책 | `Content-Security-Policy` 응답 헤더 미설정 |
| 외부 프레임 삽입 제한 | `X-Frame-Options` 응답 헤더 미설정 |

## 보안상 취약한 부분과 개선 방안

1. **HSTS 헤더 누락.** 첫 화면의 HTTPS 응답은 브라우저가 이후 접속에서도 이 호스트에 HTTPS만 사용하도록 지시하지 않는다. 배포 호스트에서 HTTPS 접속이 안정적으로 동작하는지 확인한 뒤 `Strict-Transport-Security` 응답 헤더를 적용한다. HTTP에서 HTTPS로의 리디렉션 동작은 이번 점검에서 검증하지 않았다. [MDN의 HSTS 설명](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Strict-Transport-Security)
2. **외부 프레임 삽입 제한 누락.** 외부 사이트에서 퀴즈 화면을 임베드할 필요가 없다면 `Content-Security-Policy: frame-ancestors 'none'`을 설정한다. 실제 클릭재킹 가능 여부는 이번 점검에서 검증하지 않았다. [MDN의 프레임 삽입 제한 설명](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Content-Security-Policy/frame-ancestors)

변경 후 첫 화면의 HTTPS 응답에 두 정책이 포함되는지 확인한다.
