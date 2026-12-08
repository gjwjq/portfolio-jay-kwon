# HackPost 보안 리뷰

- **대상** [HackPost 게시판](https://hackpost.vercel.app/)
- **점검 시각** 2026년 12월 8일 15:40 KST
- **점검 범위** 공개 첫 화면에 일반 HTTPS GET 요청을 보내고 응답 헤더와 HTML을 확인했다.

## 사이트 개요

공개 첫 화면의 제목은 ‘게시판’이다. 화면 안내는 로그인한 사용자가 글을 작성하고 자신이 쓴 글을 삭제할 수 있다고 설명한다.

## 확인 결과

| 항목 | 관찰값 |
| --- | --- |
| 첫 화면 | HTTP 200 |
| HTTPS 강제 정책 | `Strict-Transport-Security` 적용 |
| 콘텐츠 보안 정책 | `Content-Security-Policy` 헤더 및 CSP 메타 태그 미확인 |
| 외부 프레임 삽입 제한 | `X-Frame-Options` 헤더 미설정 |

## 보안상 취약한 부분과 개선 방안

첫 화면 응답에는 외부 사이트가 게시판을 프레임에 삽입하는 것을 브라우저에서 차단할 정책이 없다. 로그인 후 게시글을 관리하는 서비스이므로 외부 삽입이 필요 없다면 Vercel 응답에 `Content-Security-Policy: frame-ancestors 'none'`을 설정한다. [MDN의 프레임 삽입 제한 설명](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Content-Security-Policy/frame-ancestors)

배포 후 첫 화면 응답 헤더에서 정책 적용을 확인한다. 로그인 상태에서 클릭재킹이 가능한지, 작성자만 게시글을 삭제할 수 있는지는 이번 점검에서 검증하지 않았다.
