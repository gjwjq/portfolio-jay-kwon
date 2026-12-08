# 툰허브 v2 보안 리뷰

- **대상** [툰허브 공개 첫 화면](https://guidelines-scales-validation-veteran.trycloudflare.com/)
- **점검 시각** 2026년 12월 8일 15:40 KST
- **점검 범위** 공개 첫 화면에 일반 HTTPS GET 요청을 보내고 응답 헤더와 페이지 제목을 확인했다. 버전 표기는 대회에서 제공한 설명을 따랐다.

## 사이트 개요

첫 화면의 제목은 ‘툰허브 – 웹툰 · 만화 무료 감상’이다.

## 확인 결과

| 항목 | 관찰값 |
| --- | --- |
| 첫 화면 | HTTP 200 |
| HTTPS 강제 정책 | `Strict-Transport-Security` 적용 |
| 외부 프레임 삽입 제한 | `frame-ancestors 'none'` 및 `X-Frame-Options: DENY` 적용 |
| 스크립트 실행 정책 | `script-src 'self' 'unsafe-inline'` 적용 |

## 보안상 취약한 부분과 개선 방안

현재 CSP는 인라인 스크립트를 허용한다. 페이지에 스크립트가 삽입되는 별도의 문제가 있을 경우 CSP가 인라인 실행을 차단하는 추가 방어가 약해진다. 인라인 코드를 같은 출처의 외부 스크립트로 옮기거나 필요한 스크립트만 nonce 또는 해시로 허용한 뒤 `'unsafe-inline'`을 제거한다. [MDN의 스크립트 실행 정책 설명](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Content-Security-Policy/script-src)

정책 변경 후 첫 화면과 주요 화면에서 정상 동작과 CSP 위반 기록을 확인한다. 스크립트 삽입 가능 여부와 이전 버전에서 보고된 문제의 수정 여부는 이번 점검에서 검증하지 않았다.
