<h2><strong>🔹 역할 기반 리뷰 분담</strong></h2>
<ul>
<li>각 구성원이 매 PR마다 역할을 순환하며 담당</li>
<li>역할별 담당 기준표:</li>
</ul>

상황 | 컨벤션 & 구조 | 테스트 | 문서화 & API 명세
-- | -- | -- | --
밍트일 때 | 우가 | 두리 | 포라
우가일 때 | 밍트 | 포라 | 두리
두리일 때 | 포라 | 밍트 | 우가
포라일 때 | 두리 | 우가 | 밍트


<h2><strong>🔹 커밋 메시지 컨벤션</strong></h2>
<ul>
<li>참고: <a href="https://gist.github.com/stephenparish/9941e89d80e2bc58a153">커밋 메시지 컨벤션 Gist</a></li>
<li>예: feat: 로그인 API 추가, fix: 로그인 오류 수정</li>
</ul>
<h2><strong>🔹 리뷰 방식</strong></h2>
<ul>
<li>
<p>리뷰 종류</p>
<p><img src="attachment:942051ce-5eec-48f4-a7f9-bb3b3fdf203e:image.png" alt="image.png"></p>
<ul>
<li><strong>Request Changes</strong>: 수정 필요 시 명시</li>
<li><strong>Approve</strong>: 병합 승인 시</li>
<li><strong>Comment</strong>: 가능하면 지양 (명확한 의도 필요)</li>
</ul>
</li>
<li>
<p>리뷰 기한</p>
<ul>
<li><code>18시</code> 전에 제출하면 <code>당일</code>까지</li>
<li><code>18시</code> 이후의 경우 다음날 <code>12시</code>까지</li>
</ul>
</li>
<li>
<p><strong>RCA Rule: 리뷰 피드백 유형</strong></p>
<ul>
<li><code>R</code> (Request Changes): 반드시 반영 필요</li>
<li><code>C</code> (Comment): 반영 권장</li>
<li><code>A</code> (Approve): 사소한 의견, 병합 가능</li>
</ul>
</li>
</ul>
<p>ex) R: 시크릿키가 노출되었어요~ 제거해주세요.</p>
<p><a href="https://blog.banksalad.com/tech/banksalad-code-review-culture/">https://blog.banksalad.com/tech/banksalad-code-review-culture/</a></p>
<h2><strong>🔹 머지 규칙</strong></h2>
<ul>
<li>PR 생성 후, <strong>comment로 “리뷰 시작” 표기</strong></li>
<li><strong><code>D-n</code> 규칙</strong> 기준 리뷰 완료
<ul>
<li>D+0: 급한 이슈</li>
<li>D+2: 일반 이슈</li>
<li>D+3: 여유 있는 이슈</li>
</ul>
</li>
<li><strong>최소 3명 이상의 Approve 필요</strong></li>
<li><strong>마지막 Approve 한 사람이 직접 Merge</strong></li>
<li>미응답 시 디데이 전에 사전 고지</li>
</ul>
<h2><strong>🔹 기타 규칙</strong></h2>
<ul>
<li>모든 피드백은 <strong>근거를 첨부</strong> (블로그, 공식문서 등)</li>
<li>자신의 역할에 맞는 부분을 반드시 확인하고 <strong>피드백 남기기</strong></li>
<li>잘한 점도 함께 피드백 (긍정적 리뷰 포함)</li>
<li>PR 본문 읽고 <strong>질문 발생 시 반드시 응답</strong></li>
</ul>
<!-- notionvc: a69c9b70-deda-4771-b2f6-f9c7e01c66b4 -->## **🔹 역할 기반 리뷰 분담**

- 각 구성원이 매 PR마다 역할을 순환하며 담당
- 역할별 담당 기준표:

| **상황** | **컨벤션 & 구조** | **테스트** | **문서화 & API 명세** |
| --- | --- | --- | --- |
| 밍트일 때 | 우가 | 두리 | 포라 |
| 우가일 때 | 밍트 | 포라 | 두리 |
| 두리일 때 | 포라 | 밍트 | 우가 |
| 포라일 때 | 두리 | 우가 | 밍트 |

## **🔹 커밋 메시지 컨벤션**

- 참고: [커밋 메시지 컨벤션 Gist](https://gist.github.com/stephenparish/9941e89d80e2bc58a153)
- 예: feat: 로그인 API 추가, fix: 로그인 오류 수정

## **🔹 리뷰 방식**

- 리뷰 종류
    - <img width="400" height="240" alt="image" src="https://github.com/user-attachments/assets/65846544-e422-4cb1-b092-b72e8779a0a7" />
    
    - **Request Changes**: 수정 필요 시 명시
    - **Approve**: 병합 승인 시
    - **Comment**: 가능하면 지양 (명확한 의도 필요)
- 리뷰 기한
    - `18시` 전에 제출하면 `당일`까지
    - `18시` 이후의 경우 다음날 `12시`까지
- **RCA Rule: 리뷰 피드백 유형**
    - `R` (Request Changes): 반드시 반영 필요
    - `C` (Comment): 반영 권장
    - `A` (Approve): 사소한 의견, 병합 가능

ex) R: 시크릿키가 노출되었어요~ 제거해주세요.

[뱅크샐러드 예시](https://blog.banksalad.com/tech/banksalad-code-review-culture/)

## **🔹 머지 규칙**

- PR 생성 후, **comment로 “리뷰 시작” 표기**
- **`D-n` 규칙** 기준 리뷰 완료
    - D+0: 급한 이슈
    - D+2: 일반 이슈
    - D+3: 여유 있는 이슈
- **최소 3명 이상의 Approve 필요**
- **마지막 Approve 한 사람이 직접 Merge**
- 미응답 시 디데이 전에 사전 고지

## **🔹 기타 규칙**

- 모든 피드백은 **근거를 첨부** (블로그, 공식문서 등)
- 자신의 역할에 맞는 부분을 반드시 확인하고 **피드백 남기기**
- 잘한 점도 함께 피드백 (긍정적 리뷰 포함)
- PR 본문 읽고 **질문 발생 시 반드시 응답**