## HTTP Response

HTTP 요청에 대한 서버의 응답

```
HTTP/1.1 200 OK
Date: Sun, 18 Oct 2009 08:56:53 GMT
Server: Apache/2.2.14 (Win32)
Last-Modified: Sat, 20 Nov 2004 07:16:26 GMT
ETag: "10000000565a5-2c-3e94b66c2e680"
Accept-Ranges: bytes
Content-Length: 44
Connection: close
Content-Type: text/html
X-Pad: avoid browser bug

<html><body><h1>It works!</h1></body></html>
```

### Status Line

- HTTP version: 클라이언트가 사용한 HTTP 프로토콜의 버전
    - HTTP/1.1
    - HTTP/2.0
- status code: 요청이 성공적인지 혹은 오류가 발생했는지를 나타내는 숫자
    - 200: 성공
    - 404: 요청한 리소스를 찾을 수 없음
    - 500: 서버 오류
- status message: 상태 코드를 설명한 텍스트
    - 200 OK
    - 404 Not Found
    - 500 Internal Server Error

### Headers

- 응답과 관련된 메타 데이터 제공
    - 리소스의 MIME type
    - Content length
    - Cookie

### Body

- 요청한 리소스의 실제 내용 혹은 에러 메시지
    - HTML
    - JSON
    - 이미지
    - 파일

## HTTP Status Code

참조: https://developer.mozilla.org/en-US/docs/Web/HTTP/Status

```java
OK(200, "OK"),
CREATED(201, "Created"),
FOUND(302, "Found"),
NOT_MODIFIED(304, "Not Modified"),
UNAUTHORIZED(401, "Unauthorized"),
NOT_FOUND(404, "Not Found"),
INTERNAL_SERVER_ERROR(500, "Internal Server Error"),
SERVICE_UNAVAILABLE(503, "Service Unavailable");
```

## MIME type

참조: https://developer.mozilla.org/ko/docs/Web/HTTP/Basics_of_HTTP/MIME_types/Common_types

**Multipurpose Internet Mail Extensions**

- 미디어 타입과 서브 타입으로 구성
    - 미디어 타입: 파일이 어떤 일반적인 카테고리에 속하는지 (`text`, `image`, `audio`, `video`, `application` 등)
    - 서브 타입: 미디어 타입 내에서 구체적인 형식이 무엇인지 (미디어 타입이 `text`일 때, `plain`, `html`, `css`, `javascript` 등)
    - 예) text/html → text: 미디어 타입, html → 서브 타입