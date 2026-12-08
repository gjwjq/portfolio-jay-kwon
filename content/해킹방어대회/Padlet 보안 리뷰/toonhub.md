# TOONHUB 보안 리뷰

- **등록자** 김현준
- **점검일** 2026년 12월 8일
- **점검 주소** [Padlet에 등록된 페이지](https://guidelines-scales-validation-veteran.trycloudflare.com/)

## 점검 결과

등록 주소에 일반 HTTPS GET 요청을 보냈고 `HTTP 200` 응답을 받았다.

응답 HTML의 페이지 제목은 ‘툰허브 – 웹툰 · 만화 무료 감상’이다.

| 확인 항목 | 응답에서 관찰한 값 |
| --- | --- |
| HSTS | 응답 헤더 확인 |
| CSP | 응답 헤더 확인 |
| 프레임 삽입 제한 | `frame-ancestors 'none'`, `X-Frame-Options: DENY` |

## 보안 설정 및 개선 방안

- **인라인 스크립트 허용.** `script-src`에 `'unsafe-inline'`이 포함되어 인라인 스크립트 실행을 허용한다. 필요한 코드를 외부 파일로 옮기거나 nonce 또는 해시로 허용하고 이 옵션을 제거한다. 스크립트 삽입 가능 여부는 미검증이다. [MDN 스크립트 정책](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Content-Security-Policy/script-src)

## 미검증 항목

회원과 운영자의 접근 권한 및 비공개 기능의 서버 검증 여부. 공개 응답을 확인한 범위 밖이다.

출처 [해킹방어대회 등록 게시판](https://padlet.com/junyis/2026-2-2-15-s023rrh6rran94j14ohs)
