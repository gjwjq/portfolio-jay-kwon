# F1 GAME 보안 리뷰

- **대상** [F1 GAME](https://formulagame1.netlify.app/)
- **점검 시각** 2026년 12월 8일 15:40 KST
- **점검 범위** 대회 등록 화면에서 주소를 확인하고 공개 첫 화면에 일반 HTTPS GET 요청을 보냈다. 응답 헤더와 페이지 제목을 확인했다.

## 사이트 개요

Netlify에 배포된 페이지로, 공개 첫 화면의 제목은 ‘F1 GAME’이다.

## 확인 결과

| 항목 | 관찰값 |
| --- | --- |
| 첫 화면 | HTTP 200 |
| HTTPS 강제 정책 | `Strict-Transport-Security` 적용 |
| 콘텐츠 보안 정책 | `Content-Security-Policy` 응답 헤더 미설정 |
| 외부 프레임 삽입 제한 | `X-Frame-Options` 응답 헤더 미설정 |

## 보안상 취약한 부분과 개선 방안

첫 화면 응답에는 브라우저에서 외부 프레임 삽입을 제한하는 헤더가 없다. 게임을 다른 사이트에 임베드하는 기능이 필요한지 확인하고, 필요 없다면 `Content-Security-Policy: frame-ancestors 'none'`을 설정한다. 허용해야 하는 사이트가 있다면 해당 출처만 지정한다. [MDN의 프레임 삽입 제한 설명](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Content-Security-Policy/frame-ancestors)

배포 후 첫 화면에서 정책이 반환되는지 확인한다. 게임 동작에 대한 영향과 실제 클릭재킹 가능 여부는 이번 점검에서 검증하지 않았다.
