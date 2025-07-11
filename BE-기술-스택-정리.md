<h2>✅ 1. 주요 기술 스택</h2>
<h3>🔸 Java</h3>
<ul>
<li><strong>버전</strong>: <code>Java 21</code></li>
<li><strong>특징</strong>:
<ul>
<li>최신 <strong><code>LTS</code> (Long-Term Support)</strong> 버전 (2023년 9월 출시)
<ul>
<li>보안 패치, 장기 유지보수, 라이브러리 호환성 보장</li>
</ul>
</li>
</ul>
</li>
</ul>
<h3>🔸 Spring</h3>
<ul>
<li><strong>버전</strong>: <code>Spring Boot 3.5.3</code></li>
<li><strong>특징</strong>:
<ul>
<li><strong>공식 릴리스 버전</strong></li>
<li><code>Snapshot</code> 버전은 공식적으로 검증되지 않아 안정성이 떨어짐
<ul>
<li>운영 환경에서는 안정성이 중요하므로 <code>Snapshot</code> 버전은 적합하지 않음</li>
</ul>
</li>
<li>공식 릴리스 버전은 충분한 검증을 거쳐 배포되기 때문에 운영 환경에 적합함</li>
</ul>
</li>
</ul>
<hr>
<h2>✅ 2. 데이터베이스 선택</h2>
<h3>🔸 선택 DB: <strong><code>PostgreSQL</code> + <code>PostGIS</code></strong></h3>
<h3>💡 선택 이유</h3>
<ul>
<li><strong><code>PostGIS</code> : 공간 데이터 검색 및 분석 기능</strong>
<ul>
<li><strong>지구 곡률을 반영한 정확한 거리 계산</strong>을 기본적으로 지원</li>
<li>복잡한 곡률 계산을 <code>PostGIS</code>가 처리해주므로, <strong>핵심 기능 개발에 더 많은 시간을 투자</strong>할 수 있다고 판단</li>
</ul>
</li>
<li><strong><code>PostgreSQL</code></strong>
<ul>
<li><strong>트랜잭션 처리와 정형 데이터 설계에 유리</strong>한 <code>RDBMS</code> 기반</li>
</ul>
</li>
</ul>
<h3>📌 PostGIS 주요 장점</h3>

항목 | 설명
-- | --
공간 쿼리 | 거리 계산, 반경 내 검색, 영역 포함 여부 판단 등
성능 | GiST 인덱스를 통한 빠른 공간 데이터 검색
확장성 | 다양한 공간 함수 및 복잡한 연산 지원
유지보수 | SQL 표준 기반으로 관리 용이 (초기 러닝 커브 존재하지만 극복 가능)


<!-- notionvc: feb9aba9-d6a9-4111-8b99-b492e2610848 -->