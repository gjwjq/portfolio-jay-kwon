# 비공개 문의센터 보안 리뷰

- **등록자** 정서윤
- **점검일** 2026년 12월 8일
- **점검 주소** [Padlet에 등록된 페이지](https://secure-inquiry-center.jeongseoyoon0909.workers.dev/login)

## 점검 결과

등록 주소에 일반 HTTPS GET 요청을 보냈고 `HTTP 200` 응답을 받았다.

| 확인 항목 | 응답에서 관찰한 값 |
| --- | --- |
| HSTS | 응답 헤더에서 누락 |
| CSP | 응답 헤더에서 누락 |
| 프레임 삽입 제한 | 두 헤더에서 제한 확인 안 됨 |

## 보안 설정 및 개선 방안

- **HSTS 헤더 누락.** 첫 응답에서 이 호스트의 이후 연결에 HTTPS를 강제하는 헤더가 빠져 있다. 배포 호스트에서 HTTPS가 정상 동작하는지 확인하고 `Strict-Transport-Security`를 설정한다. [MDN HSTS](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Strict-Transport-Security)
- **CSP 헤더 누락.** 서버 응답으로 전달하는 콘텐츠 보안 정책이 빠져 있다. 정상 동작에 필요한 스크립트·이미지·연결 출처를 확인한 뒤 CSP 응답 헤더에 허용 범위를 지정한다. [MDN 콘텐츠 보안 정책](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/CSP)
- **외부 프레임 삽입 제한 누락.** 응답 헤더에 외부 삽입을 제한하는 정책이 없다. 외부 임베드가 필요 없다면 CSP에 `frame-ancestors 'none'`을 지정하고, 필요한 경우 허용 출처만 명시한다. 클릭재킹에 따른 실제 영향은 미검증이다. [MDN 프레임 삽입 제한](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Content-Security-Policy/frame-ancestors)

## 미검증 항목

문의 작성자와 관리자만 문의 본문에 접근할 수 있는지, 로그인 세션이 적절히 보호되는지. 공개 응답을 확인한 범위 밖이다.

출처 [해킹방어대회 등록 게시판](https://padlet.com/junyis/2026-2-2-15-s023rrh6rran94j14ohs)
