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
<h3>🔸 Docker</h3>
<ul>
  <li>
    <strong>빠르게 개발하고 피드백 받는 애자일 환경에 적합</strong>
    <ul>
      <li>빠른 개발과 반복적인 피드백 사이클을 지향하는 팀 특성상, 초기 환경 설정과 배포 과정이 간단한 도커가 적합하다.</li>
      <li>운영 중 설정 파일이 변경될 때, Notion 등으로 수동 관리하는 것보다 도커 이미지로 일괄 관리하는 방식이 훨씬 안정적이다.</li>
    </ul>
  </li>
  <li>
    <strong>환경 설정 이슈로 인한 시간 낭비를 줄일 수 있음</strong>
    <ul>
      <li>개발 환경 차이로 발생하는 실행 오류나 버그 해결에 시간을 소비하고 싶지 않다.</li>
    </ul>
  </li>
  <li>
    <strong>실무 적응력을 고려한 전략적 선택</strong>
    <ul>
      <li>실무에서도 대부분의 팀이 도커를 사용하므로, 지금부터 익숙해지는 것이 장기적으로 도움이 된다.</li>
    </ul>
  </li>
</ul>

<hr>
<h2>✅ 2. 데이터베이스 선택</h2>
<h3>🔸 선택 DB: MySQL</h3>
<li><strong>버전</strong>: <code>MySQL 8.0.42 (LTS)</code></li>
<h3>💡 선택 이유</h3>
<ul>
<li><strong>정형 데이터 설계와 관리</strong>에 최적화된 RDBMS 구조</li>
<li><strong>팀원 전체가 익숙한 기술 스택</strong>으로 러닝 커브 최소화</li>
<li><strong>오픈소스 라이선스</strong>로 라이선스 비용 부담 없음</li>
<li><strong>방대한 커뮤니티</strong>를 통한 빠른 문제 해결</li>
</ul>
<h3>📌 MySql 주요 장점</h3>

항목 | 설명
-- | --
성능 | InnoDB 스토리지 엔진의 효율적인 인덱싱과 쿼리 최적화
안정성 | 검증된 안정적인 데이터베이스 시스템
호환성 | 대부분의 프레임워크와 라이브러리에서 우수한 지원
유지보수 | 직관적인 관리 도구와 간단한 설정으로 운영 부담 최소화

### PostgreSQL을 사용하지 않게 된 이유

- 배경 : 사용자 위치 기반으로 반경 내 야구장이 있는지 확인하는 기능을 구현하기 위해 **PostgreSQL과 PostGIS 확장을 도입**
    
    - PostGIS는 지구 곡률을 반영한 정밀한 거리 계산이 가능해, 위치 오차를 최소화한다.
- 문제 : 대한민국에서는 위치 정보를 저장하지 않더라도, **서버로 위치 정보를 전송하는 것 자체**만으로도 **위치기반서비스사업 신고 대상**
    
    - 이를 위해 사업자 등록증 등 복잡한 절차와 서류가 필요하다.
- 결론 : 사용자 위치 정보는 안드로이드 클라이언트에서만 처리하고, 서버에는 **방문 인증 성공 여부만 전달**하는 방식으로 변경
    
    - 이로 인해 서버에서의 위치 기반 계산이 불필요해졌고, **PostgreSQL과 PostGIS 사용도 중단한다**.
