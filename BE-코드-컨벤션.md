<h1>✅ AnyWhere BE 코드 컨벤션</h1>
<h2>1. 🔧 코드 스타일 및 포맷</h2>
<h3>📌 코드 스타일</h3>
<ul>
<li>Google Java Style Guide 적용
<ul>
<li><a href="https://google.github.io/styleguide/javaguide.html">https://google.github.io/styleguide/javaguide.html</a></li>
</ul>
</li>
</ul>
<h3>📌 Formatter &amp; Linter</h3>
<ul>
<li>IntelliJ Code Style: Wooteco 스타일 적용</li>
<li>Linter: CheckStyle</li>
</ul>
<h3>📌 개행 규칙</h3>
<ul>
<li>클래스 선언 직후 한 줄 개행</li>
<li>파일 마지막 줄 개행 금지</li>
</ul>
<h3>📌 메서드 파라미터 개행</h3>
<ul>
<li>Controller: 파라미터 1개여도 개행</li>
<li>기타: 파라미터 2개 이상일 때 개행</li>
</ul>
<hr>
<h2>2. 🏷 네이밍 컨벤션</h2>
<h3>📌 기능별 메서드 이름</h3>

기능 | Controller/Service | Repository
-- | -- | --
생성 | create | save
조회 | find (Optional/List) |  
get (무조건 있을 때) | find |  
삭제 | remove | delete


<ul>
<li>RestAssured 사용 |</li>
</ul>
<h3>📌 TDD</h3>
<ul>
<li>선택사항이나, 테스트는 반드시 작성</li>
</ul>
<h3>📌 테스트 메서드 네이밍</h3>
<pre><code class="language-java">@Test
@DisplayName(&quot;예약 취소 성공&quot;)
void cancelReservation() { ... }

@Test
@DisplayName(&quot;예약 취소 실패 : 이미 취소된 예약&quot;)
void cancelReservation_alreadyCanceled() { ... }
</code></pre>
<h3>📌 Given-When-Then 주석</h3>
<pre><code class="language-java">// given
// when
// then
</code></pre>
<ul>
<li>주석 뒤에는 한 칸 띄우기</li>
</ul>
<hr>
<h2>3. 🧩 어노테이션 &amp; final</h2>
<h3>📌 어노테이션 순서</h3>
<pre><code class="language-java">@Entity
@NoArgsConstructor(access = AccessLevel.PROTECTED)
@Getter
</code></pre>
<h3>📌 final 키워드</h3>
<ul>
<li>메서드 매개변수에는 final 사용</li>
<li>지역 변수에는 final 사용 ❌</li>
</ul>
<hr>
<h2>4. 📦 Import 규칙</h2>
<ul>
<li>와일드카드 import(*) 사용 금지</li>
</ul>
<hr>
<h2>5. 🏗 구조 및 설계</h2>
<h3>📌 패키지 구조</h3>
<ul>
<li>[추후 논의 필요]</li>
</ul>
<h3>📌 CRUD 작성 순서</h3>
<ul>
<li>create → update → delete → read 순서로 작성</li>
</ul>
<h3>📌 DTO</h3>
<ul>
<li>DTO 내부에 정적 팩토리 메서드(<code>of</code>, <code>from</code>) 사용</li>
</ul>
<h3>📌 정적 팩토리 메서드</h3>
<ul>
<li>기본은 생성자, 필요 시 정팩메 사용</li>
</ul>
<h3>📌 Lombok 사용</h3>
<ul>
<li>사용: <code>@Getter</code>, <code>@NoArgsConstructor(access = AccessLevel.PROTECTED)</code> 등</li>
<li>사용 금지: <code>@Builder</code></li>
</ul>
<hr>
<h2>6. 🧪 테스트</h2>
<h3>📌 테스트 범위</h3>

계층 | 테스트 | 비고
-- | -- | --
Controller | ❌ | 단위 테스트 생략
Service | ✅ | 단위 테스트 필수
Repository | ✅ | H2 DB 사용
E2E | ✅ | - @SpringBootTest(RANDOM_PORT)


<ul>
<li>RestAssured 사용 |</li>
</ul>
<h3>📌 TDD</h3>
<ul>
<li>선택사항이나, 테스트는 반드시 작성</li>
</ul>
<h3>📌 테스트 메서드 네이밍</h3>
<pre><code class="language-java">@Test
@DisplayName(&quot;예약 취소 성공&quot;)
void cancelReservation() { ... }

@Test
@DisplayName(&quot;예약 취소 실패 : 이미 취소된 예약&quot;)
void cancelReservation_alreadyCanceled() { ... }
</code></pre>
<h3>📌 Given-When-Then 주석</h3>
<pre><code class="language-java">// given
// when
// then
</code></pre>
<ul>
<li>주석 뒤에는 한 칸 띄우기</li>
</ul>
<!-- notionvc: d7448261-90f1-4e6d-939e-087e9d8ba1a7 -->
<hr>

<h2>7. ❗ 예외 처리</h2>
<h3>📌 예외 처리 방식</h3>
<ul>
<li>전역 예외 핸들러 사용: <code>@GlobalExceptionHandler</code></li>
<li>도메인 단위 예외 ❌, 상태코드 단위 예외 클래스만 정의</li>
</ul>
<pre><code class="language-java">AniwhereException (최상위 예외)
│
├── BadRequestException          ← HTTP 400
│   ├── InvalidReservationTimeException
│   ├── AlreadyCanceledException
│   └── ...
│
├── UnauthorizedException        ← HTTP 401
│   └── InvalidTokenException
│
├── ForbiddenException           ← HTTP 403
│   └── AccessDeniedException
│
├── NotFoundException            ← HTTP 404
│   ├── ReservationNotFoundException
│   └── UserNotFoundException
│
├── ConflictException            ← HTTP 409
│   └── ReservationConflictException
│
└── InternalServerErrorException ← HTTP 500
    └── ExternalApiFailureException
</code></pre>
<h3>📌 공통 예외 응답 형식</h3>
<pre><code class="language-json">{
  &quot;message&quot;: &quot;요청한 예약을 찾을 수 없습니다.&quot;,
  &quot;timestamp&quot;: &quot;2025-07-10T17:52:33.123+09:00&quot;
}
</code></pre>
<hr>
<h2>8. 🔁 API 응답 및 문서화</h2>
<h3>📌 응답 처리</h3>
<ul>
<li>Controller에서는 <code>ResponseEntity&lt;T&gt;</code>로 응답 처리</li>
</ul>
<h3>📌 문서화 도구</h3>
<ul>
<li>Swagger 사용</li>
</ul>
<h3>📌 로깅 처리 방식 - <strong>SLF4J API + Log4j2 구현체</strong> 사용</h3>
<ul>
<li>클래스 상단에 <code>@Slf4j</code> 어노테이션 추가하여 로깅 수행</li>
</ul>
<!-- notionvc: 24623d7c-6474-4210-9192-c7fb3b6a58eb -->