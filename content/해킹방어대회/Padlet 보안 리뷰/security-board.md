# SECURITY BOARD 보안 리뷰

- **등록자** 김민준
- **점검일** 2026년 12월 8일
- **점검 주소** [Padlet에 등록된 페이지](https://school-security-board.school-security-board.workers.dev/)

## 점검 결과

등록 주소에 일반 HTTPS GET 요청을 보냈고 `HTTP 200` 응답을 받았다.

| 확인 항목 | 응답에서 관찰한 값 |
| --- | --- |
| HSTS | 응답 헤더에서 누락 |
| CSP | 응답 헤더 확인 |
| 프레임 삽입 제한 | 두 헤더에서 제한 확인 안 됨 |

## 보안 설정 및 개선 방안

- **HSTS 헤더 누락.** 첫 응답에서 이 호스트의 이후 연결에 HTTPS를 강제하는 헤더가 빠져 있다. 배포 호스트에서 HTTPS가 정상 동작하는지 확인하고 `Strict-Transport-Security`를 설정한다. [MDN HSTS](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Strict-Transport-Security)
- **외부 프레임 삽입 제한 누락.** 응답 헤더에 외부 삽입을 제한하는 정책이 없다. 외부 임베드가 필요 없다면 CSP에 `frame-ancestors 'none'`을 지정하고, 필요한 경우 허용 출처만 명시한다. 클릭재킹에 따른 실제 영향은 미검증이다. [MDN 프레임 삽입 제한](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Content-Security-Policy/frame-ancestors)
- **인라인 스크립트 허용.** `script-src`에 `'unsafe-inline'`이 포함되어 인라인 스크립트 실행을 허용한다. 필요한 코드를 외부 파일로 옮기거나 nonce 또는 해시로 허용하고 이 옵션을 제거한다. 스크립트 삽입 가능 여부는 미검증이다. [MDN 스크립트 정책](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Content-Security-Policy/script-src)

## 미검증 항목

게시물 작성·수정·삭제 권한과 게시글의 출력 인코딩 여부. 공개 응답을 확인한 범위 밖이다.

출처 [해킹방어대회 등록 게시판](https://padlet.com/junyis/2026-2-2-15-s023rrh6rran94j14ohs)
