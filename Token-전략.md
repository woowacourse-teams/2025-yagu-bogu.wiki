<h1><strong>🔐 Token 전략</strong></h1>
<h2><strong>✅ Access Token</strong></h2>
<ul>
<li><strong>전달 위치</strong>: <code>HTTP Header</code></li>
</ul>
<pre><code class="language-json">Authorization: Bearer {access_token}
</code></pre>
<ul>
<li><strong>목적</strong>: 인증이 필요한 요청에 대해 사용자의 신원을 증명</li>
<li><strong>만료 처리</strong>:
<ul>
<li><strong>만료되었을 경우</strong> → <code>401 Unauthorized</code> 반환</li>
<li>클라이언트는 <code>Refresh Token</code>으로 재발급 요청</li>
</ul>
</li>
</ul>
<hr>
<h2><strong>✅ Refresh Token</strong></h2>
<ul>
<li><strong>전달 위치</strong>: HTTP Body (<code>JSON</code>)</li>
</ul>
<pre><code class="language-json">{
  &quot;refreshToken&quot;: &quot;{token}&quot;
}
</code></pre>
<ul>
<li><strong>전략</strong>: <strong><code>Refresh Token Rotation</code></strong>
<ul>
<li>한 번 사용된 <code>Refresh Token</code>은 즉시 폐기</li>
<li>재사용 시 <code>**403 Forbidden**</code> 반환</li>
<li>탈취 탐지 및 세션 하이재킹 방지</li>
</ul>
</li>
<li><strong>저장소</strong>:
<ul>
<li>현재: <strong><code>DB</code> 저장</strong></li>
<li>추후 확장 가능: <code>**Redis</code>로 이전** (유효기간을 두어 관리가 편함)</li>
</ul>
</li>
</ul>
<hr>
<h2><strong>✅ 에러 응답 규칙</strong></h2>

상황 | 응답 코드 | 설명
-- | -- | --
Access Token 만료 | 401 Unauthorized | 재인증 필요
Refresh Token 만료 또는 형식 오류 | 401 Unauthorized | 재로그인 필요
폐기된 Refresh Token 재사용 | 403 Forbidden | 탈취 가능성 — 강제 로그아웃 등 대응


<blockquote>
<p>토큰 만료 단위는 모두 <strong>초(seconds)</strong></p>
</blockquote>
<!-- notionvc: d26407a5-7cf9-4fff-b9b0-5dde47f8fce6 -->