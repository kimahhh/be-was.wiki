<h1>HTTP Method: 클라이언트가 서버에게 수행하길 원하는 동작</h1>
<p>참조: <a href="https://developer.mozilla.org/ko/docs/Web/HTTP/Methods/GET">https://developer.mozilla.org/ko/docs/Web/HTTP/Methods/GET</a></p>
<h2>HTTP Request</h2>
<pre><code>**GET** /docs/index.html HTTP/1.1
Host: localhost:8080
Accept: image/gif, image/jpeg, **/**
Accept-Language: en-us
Accept-Encoding: gzip, deflate
User-Agent: Mozilla/4.0 (compatible; MSIE 6.0; Windows NT 5.1)
(blank line)
</code></pre>
<h3>GET</h3>
<ul>
<li>주로 정보를 조회하기 위해 사용</li>
<li>서버의 데이터나 상태를 변경하지 않아야 함(멱등성)</li>
<li>웹 브라우저의 주소창이나, HTML에서 링크를 클릭할 때, 폼 데이터를 조회할 때 사용</li>
</ul>
<h3>POST</h3>
<ul>
<li>서버에 데이터를 제출하기 위해 사용 → 새로운 자원 생성</li>
<li>폼 데이터를 포함하는 요청을 보냄</li>
<li>서버의 상태를 변경하는 비멱등성 동작</li>
</ul>
<h3>PUT</h3>
<ul>
<li>클라이언트가 특정 리소스의 전체 내용을 업데이트 하기 위해 사용</li>
<li>멱등성 → 동일한 요청을 여러 번 보내도 서버의 상태는 첫 요청 이후 변경되지 않음</li>
</ul>
<h3>DELETE</h3>
<ul>
<li>서버의 특정 리소스를 삭제하기 위해 사용</li>
<li>멱등성</li>
</ul>
<h3>PATCH</h3>
<ul>
<li>리소스의 일부를 업데이트 하기 위해 사용</li>
<li>리소스에 적용할 변경사항과 함께 요청을 보냄</li>
</ul>
<h3>HEAD</h3>
<ul>
<li>GET과 비슷 but 응답 본문을 반환하지 않음</li>
<li>리소스의 헤더 정보만을 가져옴</li>
</ul>
<h3>OPTIONS</h3>
<ul>
<li>웹 서버에서 지원하는 메소드의 종류를 반환</li>
<li>클라이언트가 리소스와 상호작용하는 방법을 결정하는 데 사용</li>
</ul>
<h3>CONNECT</h3>
<ul>
<li>네트워크에서 사용</li>
<li>클라이언트가 웹 서버에 대한 네트워크 연결을 설정하거나 변경하는 데 사용</li>
</ul>
<h3>TRACE</h3>
<ul>
<li>요청 메시지를 서버에서 반사하여 클라이언트에게 반환</li>
<li>진단 또는 테스팅 목적으로 사용</li>
</ul>


  | GET | POST | PUT | DELETE | PATCH | HEAD | OPTIONS | CONNECT | TRACE
-- | -- | -- | -- | -- | -- | -- | -- | -- | --
요청에 본문 존재 | NO | YES | YES | MAY | YES | NO | NO | NO | NO
성공 응답에 본문 존재 | YES | YES | NO | MAY | YES | NO | YES | YES | NO
안전함 | YES | NO | NO | NO | NO | YES | YES | NO | YES
멱등성 | YES | NO | YES | YES | NO | YES | YES | NO | YES
캐시 가능 | YES | - | NO | NO | NO | YES | NO | NO | NO
HTML 양식에서 사용 가능 | YES | YES | NO | NO | NO | NO | NO | NO | NO

