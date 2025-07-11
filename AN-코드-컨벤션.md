<h1><strong>🅺 Kotlin Convention</strong></h1>
<h3>Package</h3>
<ul>
<li>package 이름은 소문자로 작성한다.</li>
</ul>
<pre><code class="language-kotlin">package com.aniwhere
</code></pre>
<ul>
<li>underscore(<code>_</code>)는 사용하지 않는다.</li>
</ul>
<pre><code class="language-kotlin">// WRONG!
package com.aniwhere.domain_module
</code></pre>
<ul>
<li>예외적으로 불가피하게 연결된 단어를 붙여서 사용해야 하는 경우에는 camelCase로 처리한다.</li>
</ul>
<pre><code class="language-kotlin">package com.aniwhere.myProject
</code></pre>
<ul>
<li><a href="https://kotlinlang.org/docs/coding-conventions.html#naming-rules">Kotlin의 코딩컨벤션</a> 에서는 <strong>camelCase를 허용</strong>하고 있고, <a href="https://developer.android.com/kotlin/style-guide#package_names">안드로이드의 코딩컨벤션</a> 에서는 <strong>항상 소문자로만 작성</strong>하도록 나와 있으나 팀 내부의 규칙에 따라 카멜 케이스를 허용할 수 있다</li>
</ul>
<h3>File(Class, Interface)</h3>
<ul>
<li>
<p><strong>PascalCase</strong>, 명사 또는 명사구로 시작</p>
<pre><code>// Travel.kt             // TravelActivity.kt            // VisitFragment.kt
class Travel { ... }     class TravelActivity { ... }    class VisitFragment { ... }
</code></pre>
<blockquote>
<p>📂 data</p>
</blockquote>
<ul>
<li>
<p><strong>Dto</strong></p>
<ul>
<li>
<p><code>ResponseBody에 사용될 때</code> : data 이름 + Response</p>
<pre><code class="language-kotlin">data class TravelResponse(...)
</code></pre>
</li>
<li>
<p><code>RequestBody에 사용될 때</code> : data 이름 + Request</p>
<pre><code class="language-kotlin">data class TravelRequest(...)
</code></pre>
</li>
<li>
<p><code>그 외</code> : data 이름 + dto</p>
<pre><code class="language-kotlin">data class TravelVisitDto(...)
</code></pre>
</li>
</ul>
</li>
<li>
<p><strong>Client</strong></p>
<ul>
<li>
<p>서비스명 + Client</p>
<pre><code class="language-kotlin">object StaccatoClient { ... }
</code></pre>
</li>
</ul>
</li>
<li>
<p><strong>ApiService</strong></p>
<ul>
<li>
<p>카테고리명 + ApiService</p>
<pre><code class="language-kotlin">interface TravelApiService { ... }
</code></pre>
</li>
</ul>
</li>
<li>
<p><strong>DataSource</strong></p>
<ul>
<li>
<p><code>interface</code> : 카테고리명 + DataSource</p>
<pre><code class="language-kotlin">interface TravelDataSource { ... }
</code></pre>
</li>
<li>
<p><code>implementation</code> : 카테고리명 + source 타입 + DataSource</p>
<pre><code class="language-kotlin">class TravelRemoteDataSource() { ... }
</code></pre>
</li>
</ul>
</li>
<li>
<p><strong>Repository</strong></p>
<ul>
<li>
<p><code>interface</code> : 카테고리명 + Repository</p>
<pre><code class="language-kotlin">interface TravelRepository { ... }
</code></pre>
</li>
<li>
<p><code>implementation</code> : 카테고리명 + Default + Repository</p>
<pre><code class="language-kotlin">class TravelDefaultRepository() { ... }
</code></pre>
</li>
</ul>
</li>
</ul>
<blockquote>
<p>📂 presentation</p>
</blockquote>
<ul>
<li>
<p><strong>Handler</strong></p>
<ul>
<li>
<p>화면명 + Handler</p>
<pre><code class="language-kotlin">// ex) TravelFragment.kt에 사용되는 Handler
interface TravelHandler { ... }
</code></pre>
</li>
</ul>
</li>
<li>
<p><strong>UiModel</strong></p>
<ul>
<li>
<p>화면명 + UiModel</p>
<pre><code class="language-kotlin">// ex) TravelFragment.kt에 사용되는 UiModel
data class TravelUiModel(...)
</code></pre>
</li>
</ul>
</li>
<li>
<p><strong>ViewModel</strong></p>
<ul>
<li>
<p>화면명 + ViewModel</p>
<pre><code class="language-kotlin">data class TravelViewModel(...)
</code></pre>
</li>
</ul>
</li>
</ul>
<blockquote>
<p>util</p>
</blockquote>
<ul>
<li><strong>Mapper</strong>
<ul>
<li>
<p>카테고리명 + Mapper</p>
<pre><code class="language-kotlin">data class TravelMapper(...)
</code></pre>
</li>
</ul>
</li>
</ul>
</li>
</ul>
<h3>Function</h3>
<ul>
<li>
<p><strong>camelCase</strong>, 동사 또는 동사구로 시작, 요약이 아닌 풀네임으로 작성</p>
<blockquote>
<p>함수 순서</p>
</blockquote>
<ul>
<li>기본적으로 호출 순서</li>
<li><code>override</code></li>
<li><code>public</code></li>
<li><code>private</code>
<ul>
<li>공용 private 함수를 맨 아래에 위치</li>
</ul>
</li>
<li><code>companion object</code></li>
</ul>
<blockquote>
<p>ApiService</p>
</blockquote>
<ul>
<li>
<p><strong>@GET</strong></p>
<pre><code class="language-kotlin">fun getXXX(...)
</code></pre>
</li>
<li>
<p><strong>@POST</strong></p>
<pre><code class="language-kotlin">fun postXXX(...)
</code></pre>
</li>
<li>
<p><strong>@DELETE</strong></p>
<pre><code class="language-kotlin">fun deleteXXX(...)
</code></pre>
</li>
<li>
<p><strong>@PUT</strong></p>
<pre><code class="language-kotlin">fun putXXX(...)
</code></pre>
</li>
</ul>
<blockquote>
<p>DataSource, Repository</p>
</blockquote>
<ul>
<li>
<p><strong>@GET</strong></p>
<ul>
<li>
<p>단수</p>
<pre><code class="language-kotlin">fun getXXX(...)
</code></pre>
</li>
<li>
<p>복수</p>
<pre><code class="language-kotlin">// 조건을 걸어 일부만 가져올 때
fun getXXXs(...)

// 전부 가져올 때
fun getAllXXXs(...)
</code></pre>
</li>
</ul>
</li>
<li>
<p><strong>@POST</strong></p>
<pre><code class="language-kotlin">fun addXXX(...) or fun createXXX(...)
// add 우선시 하되, create 필요할 때 공유 후 사용
</code></pre>
</li>
<li>
<p><strong>@DELETE</strong></p>
<pre><code class="language-kotlin">fun deleteXXX(...)
</code></pre>
</li>
<li>
<p><strong>@PUT</strong></p>
<pre><code class="language-kotlin">fun updateXXX(...)
</code></pre>
</li>
</ul>
<blockquote>
<p>ViewModel</p>
</blockquote>
<ul>
<li>
<p><strong>초기 설정할 때</strong> (ex. observers, bindings…)</p>
<pre><code class="language-kotlin">fun setupXXX(...)
</code></pre>
</li>
<li>
<p><strong>서버에서 데이터를 불러올 때</strong></p>
<pre><code class="language-kotlin">fun fetchXXX(...)
</code></pre>
</li>
<li>
<p><strong>서버에서 데이터를 저장할 때</strong></p>
<pre><code class="language-kotlin">fun saveXXX(...)
</code></pre>
</li>
<li>
<p><strong>return이 있는 데이터를 불러올 때</strong></p>
<pre><code class="language-kotlin">fun getXXX(...)
</code></pre>
</li>
<li>
<p><strong>특정 객체를 찾을 때</strong></p>
<pre><code class="language-kotlin">fun findXXX(...)
</code></pre>
</li>
</ul>
</li>
</ul>
<h3>Variable</h3>
<p><strong>3️⃣ Variable</strong></p>
<ul>
<li>
<p><strong>camelCase</strong>, 명사 또는 명사구로 시작, 요약이 아닌 풀네임으로 작성</p>
<pre><code class="language-kotlin">val userName = &quot;user&quot;
</code></pre>
</li>
<li>
<p>클래스명과 프로퍼티명을 중복하지 않는다.</p>
<pre><code class="language-kotlin">data class User(
	val userName: String, // X
	val name: String, // O
)
</code></pre>
</li>
</ul>
<h3>Constant</h3>
<p><strong>4️⃣ Companion Object 내의 Constant</strong></p>
<ul>
<li>
<p><strong>UPPER_SNAKE_CASE</strong>(모두 대문자), 밑줄로 단어 구분, scalar 값은 const 변경자 사용</p>
<pre><code class="language-kotlin">const val NUMBER = 5
val NAMES = listOf(&quot;Alice&quot;, &quot;Bob&quot;)
val EMPTY_ARRAY = arrayOf()
</code></pre>
</li>
</ul>
<h3>Test</h3>
<h2>이름 짓기</h2>
<h3>테스트 케이스 이름</h3>
<ul>
<li>JUnit5를 사용하는 경우에는 <code>@DisplayName</code>을 통해 테스트 케이스 이름을 정의하고 함수명은 중복되지 않으면서 최대한 유지보수가 필요없도록 만들어준다.</li>
</ul>
<p>Do</p>
<pre><code class="language-kotlin">@DisplayName(&quot;1 더하기 2는 3이어야 한다&quot;)
@Test
fun add() { /* Test Code */ }

@DisplayName(&quot;1 더하기 2는 3이어야 한다&quot;)
@Test
fun test1() { /* Test Code */ }
</code></pre>
<p>Do not</p>
<pre><code class="language-kotlin">@DisplayName(&quot;1 더하기 2는 3이어야 한다&quot;)
@Test
fun `1 더하기 2는 3이어야 한다`() { /* Test Code */ }
</code></pre>
<ul>
<li>JUnit4를 사용하는 경우에는 선택의 여지가 없으므로 무조건 함수명으로 테스트 케이스 이름을 정의한다.</li>
</ul>
<pre><code class="language-kotlin">@Test
fun `1 더하기 2는 3이어야 한다`() { /**/ }
</code></pre>
<ul>
<li>클래스명이나 함수명은 변경될 수 있으므로 테스트 케이스 이름에는 클래스명이나 함수명을 넣는 것을 최대한 지양한다.</li>
</ul>
<p>Do (recommended)</p>
<pre><code class="language-kotlin">@Test
fun `1 더하기 2는 3이어야 한다`() { /**/ }
</code></pre>
<p>Do not (optional)</p>
<pre><code class="language-kotlin">@Test
fun `Calculator에서 add(1, 2)를 호출하면 3을 반환해야 한다`() { /**/ }
</code></pre>
<h3>테스트 클래스 이름</h3>
<ul>
<li>IDE의 기본을 따라 <code>Calculator</code>에 대한 테스트 클래스는 <code>CalculatorTest</code>로 한다.</li>
</ul>
<pre><code class="language-kotlin">// Calculator.kt
class Calculator { /* ... */ }
</code></pre>
<pre><code class="language-kotlin">// CalculatorTest.kt
class CalculatorTest { /* ... */ }
</code></pre>
<h1><strong>🆇 XML Convention</strong></h1>
<h3>ID</h3>
<p><strong>xml IDs</strong></p>
<p><strong>CamelCase의 대문자를 축약</strong>한 형태 단, 축약해서 한 글자라면 풀네임 작성 ex) TextView → <code>tv</code> , Space → <code>space</code></p>

View | 축약형
-- | --
TextView | tv_
ImageView | iv_
CheckBox | cb_
RecyclerView | rv_
EditText | et_
ProgressBar | pb_
FrameLayout | frame_
TableLayout | table_
TabLayout | tab_
NestedScrollView | nsv_
Space | space_
Switch | switch_
AbcDeFgh | adf_
Abcdef | abcdef_
MyCustomView | my_custom_view
YourView | your_view
Button | btn_


<h3>Background</h3>
<ul>
<li>배경색이 pressed상태에 따라서 white -&gt; sky_blue로 변하는 경우는 <code>bg_white_to_sky_blue.xml</code>로 한다.</li>
<li>배경이 white색의 24dp로 테두리를 그리는 경우는 <code>bg_white_radius_24dp.xml</code>로 한다.</li>
<li>배경이 투명하며 배경의 선만을 sky_blue색의 8dp로 테두리를 그리는 경우는 <code>bg_stroke_sky_blue_radius_8dp.xml</code>로 한다.</li>
</ul>
<h3>기타</h3>
<ul>
<li><code>img_xxx</code>의 경우 파일의 크기가 큰경우가 많으므로 <a href="https://tinypng.com/">tinypng</a>에서 파일크기를 줄인뒤에 추가 해주어야 한다. (GitHub <a href="https://github.com/marketplace/imgbot">imgbot</a>을 사용한다면 생략 가능)
<ul>
<li>대부분 용량이 큰 파일이어서 xxxhdpi에만 넣는다.</li>
</ul>
</li>
</ul>
<h3>예시</h3>
<ul>
<li><code>btn_call_normal.png</code>: 전화걸기 버튼 이미지</li>
<li><code>btn_call_pressed.png</code>: 전화걸기 버튼 눌렸을때의 이미지</li>
<li><code>btn_call.xml</code>: 전화걸기 버튼 이미지의 selector xml</li>
<li><code>ic_dealer_gift.png</code>: 딜러가 보내준 기프티콘을 보여줄때 표시되는 이미지</li>
<li><code>img_splash_chart.png</code>: 스플래시 화면에서 보여지는 차트 이미지</li>
</ul>
<h3>Dimension</h3>
<ul>
<li><code>&lt;WHERE&gt;_&lt;DESCRIPTION&gt;_&lt;WHAT&gt;</code></li>
<li>여러 군데에서 재사용되는 개념이라면 변수로 정의해서 <code>@dimen/xxx</code>와 같이 사용</li>
<li>그렇지 않다면 명시적으로 <code>16dp</code>와 같이 작성</li>
</ul>
<h3>Margin/Padding</h3>
<ul>
<li>대부분의 <code>margin/padding</code>은 아래 정의된 <code>space_xxx</code>로만 사용되도록 한다.</li>
</ul>
<pre><code class="language-xml">&lt;dimen name=&quot;space_x_small&quot;&gt;8dp&lt;/dimen&gt;
&lt;dimen name=&quot;space_small&quot;&gt;12dp&lt;/dimen&gt;
&lt;dimen name=&quot;space_medium&quot;&gt;16dp&lt;/dimen&gt;
&lt;dimen name=&quot;space_s_large&quot;&gt;18dp&lt;/dimen&gt;
&lt;dimen name=&quot;space_large&quot;&gt;20dp&lt;/dimen&gt;
&lt;dimen name=&quot;space_x_large&quot;&gt;24dp&lt;/dimen&gt;
</code></pre>
<ul>
<li>그외에 특정 화면에서 위의 값을 따르지 않는경우, <code>&lt;WHERE&gt;_&lt;DESCRIPTION&gt;_&lt;WHAT&gt;</code>의 규칙으로 만든다.</li>
</ul>
<pre><code class="language-xml">&lt;dimen name=&quot;register_car_item_car_model_start_padding&quot;&gt;40dp&lt;/dimen&gt;
&lt;dimen name=&quot;register_car_item_grade_start_padding&quot;&gt;56dp&lt;/dimen&gt;
&lt;dimen name=&quot;register_car_item_car_detail_start_padding&quot;&gt;72dp&lt;/dimen&gt;
</code></pre>
<ul>
<li>2번이상 쓰이는 경우는 dimen에 정의해주는 것을 강제하고 1번만 쓰이는 경우에는 xml코드에 넣어도 괜찮은것으로 한다.</li>
</ul>
<h3>Height/Size</h3>
<ul>
<li>높이만 지정할때는 <code>height</code>, 1:1 비율로 같은 값이 들어갈때는 <code>size</code>로 한다.</li>
</ul>
<pre><code class="language-xml">&lt;dimen name=&quot;toolbar_height&quot;&gt;56dp&lt;/dimen&gt;
&lt;dimen name=&quot;register_input_view_default_height&quot;&gt;280dp&lt;/dimen&gt;
&lt;dimen name=&quot;register_input_view_collapse_height&quot;&gt;200dp&lt;/dimen&gt;
&lt;dimen name=&quot;dealer_profile_image_size&quot;&gt;48dp&lt;/dimen&gt;
</code></pre>
<h3>String</h3>
<ul>
<li><code>&lt;WHERE&gt;_&lt;DESCRIPTION&gt;</code></li>
<li>특정화면에서 쓰이는 텍스트 아니라 여러군데에서 공통으로 재사용될 텍스트라면 <code>all_&lt;DESCRIPTION&gt;</code>로 이름을 짓는다</li>
</ul>
<h3>예시</h3>
<ul>
<li><code>permission_dialog_camera_title</code>: 카메라권한을 요구하는 Dialog의 제목</li>
<li><code>permission_dialog_camera_description</code>: 카메라권한을 요구하는 Dialog의 설명내용</li>
<li><code>all_yes</code>: 네</li>
<li><code>all_ok_understand</code>: 여러 Dialog에서 <code>네, 알겠습니다</code>로 쓰이는 공통의 텍스트</li>
</ul>
<h3>문단</h3>
<ul>
<li>문단형태의 긴 문자열로 개행(<code>\\\\n</code>)이 필요한 경우, <code>\\\\n</code>을 다음줄의 앞에 쓴다.</li>
</ul>
<pre><code class="language-xml"> &lt;string name=&quot;sample&quot;&gt;문단 첫번째줄
        \\\\n문단 두번째줄
        \\\\n문단 세번째줄&lt;/string&gt;
</code></pre>
<h3><strong>Theme/Style</strong></h3>
<ul>
<li>Theme는 <code>theme.xml</code>, Style은 <code>style.xml</code>에 추가한다.</li>
<li>1번만 쓰이는 경우에는 style을 만들지 않는다.
(단, 앞으로 재사용될 가능성이 높은 경우에는 가능)</li>
<li>모든 style은 parent를 갖는다.</li>
</ul>
<h3>Naming</h3>
<ul>
<li>style의 이름은 parent의 이름패턴과 맞춘다</li>
</ul>
<pre><code class="language-xml">&lt;style name=”Widget.HeyDealer.Button” parent=”@style/Widget.AppCompat.Button”&gt;
...
&lt;/style&gt;
</code></pre>
<ul>
<li>parent에서 일부 내용만 수정하고자 하는경우, parent이름 뒤에 달라진 내용의 내용을 추가해준다</li>
</ul>
<pre><code class="language-xml">&lt;style name=&quot;Theme.HeyDealer.Transparent&quot; parent=&quot;Theme.HeyDealer&quot;&gt;
...
&lt;/style&gt;
</code></pre>
<ul>
<li>Base Style과 Theme의 경우는 앞에 <code>Base</code>를 붙인다.</li>
</ul>
<pre><code class="language-xml">&lt;style name=&quot;Base.Theme&quot; parent=&quot;...&quot; /&gt;
&lt;style name=&quot;Base.Theme.Transparent&quot;&gt;...&lt;/style&gt;
&lt;style name=&quot;HeyDealerTheme&quot; parent=&quot;Base.Theme&quot;&gt;...&lt;/style&gt;
&lt;style name=&quot;HeyDealerTheme.Transparent&quot; parent=&quot;Base.Theme.Transparent&quot; /&gt;

&lt;style name=&quot;Base.TextAppearance.HeyDealer&quot; parent=&quot;...&quot;&gt;...&lt;/style&gt;
&lt;style name=&quot;Base.TextAppearance.HeyDealer.Headline&quot;&gt;...&lt;/style&gt;
&lt;style name=&quot;TextAppearance.HeyDealer.Headline1&quot; parent=&quot;Base.TextAppearance.HeyDealer.Headline&quot;&gt;...&lt;/style&gt;
&lt;style name=&quot;TextAppearance.HeyDealer.Headline2&quot; parent=&quot;Base.TextAppearance.HeyDealer.Headline&quot;&gt;...&lt;/style&gt;
</code></pre>
<h3>Attribute</h3>
<ul>
<li>Attribute이름은 <code>camelCase</code>로 한다.</li>
</ul>
<pre><code class="language-xml">&lt;attr name=&quot;numStars&quot; format=&quot;integer&quot; /&gt;
</code></pre>
<ul>
<li>기존에 정의되어있는 <code>android:xxx</code>와 같은 동작을 유도하는 경우, 이 tag를 재사용한다.</li>
</ul>
<pre><code class="language-xml">&lt;declare-styleable name=&quot;SpannedGridLayoutManager&quot;&gt;
 &lt;attr name=&quot;android:orientation&quot; /&gt;
...
&lt;/declare-styleable&gt;
</code></pre>
<h3>기타</h3>
<ul>
<li><code>android:xxxLeft/android:xxxRight</code> 대신 <code>android:xxxStart/android:xxxEnd</code>로 사용한다.(기타 Left/Right로 사용하는 부분 모두)</li>
</ul>
<!-- notionvc: 403f3b4b-d74c-457c-ac62-3991941e1fb0 --># **🅺 Kotlin Convention**

### Package

- package 이름은 소문자로 작성한다.

```kotlin
package com.aniwhere
```

- underscore(`_`)는 사용하지 않는다.

```kotlin
// WRONG!
package com.aniwhere.domain_module
```

- 예외적으로 불가피하게 연결된 단어를 붙여서 사용해야 하는 경우에는 camelCase로 처리한다.

```kotlin
package com.aniwhere.myProject
```

- [[Kotlin의 코딩컨벤션](https://kotlinlang.org/docs/coding-conventions.html#naming-rules)](https://kotlinlang.org/docs/coding-conventions.html#naming-rules) 에서는 **camelCase를 허용**하고 있고, [[안드로이드의 코딩컨벤션](https://developer.android.com/kotlin/style-guide#package_names)](https://developer.android.com/kotlin/style-guide#package_names) 에서는 **항상 소문자로만 작성**하도록 나와 있으나 팀 내부의 규칙에 따라 카멜 케이스를 허용할 수 있다

### File(Class, Interface)

- **PascalCase**, 명사 또는 명사구로 시작
    
    ```
    // Travel.kt             // TravelActivity.kt            // VisitFragment.kt
    class Travel { ... }     class TravelActivity { ... }    class VisitFragment { ... }
    ```
    
    > 📂 data
    > 
    - **Dto**
        - `ResponseBody에 사용될 때` : data 이름 + Response
            
            ```kotlin
            data class TravelResponse(...)
            ```
            
        - `RequestBody에 사용될 때` : data 이름 + Request
            
            ```kotlin
            data class TravelRequest(...)
            ```
            
        - `그 외` : data 이름 + dto
            
            ```kotlin
            data class TravelVisitDto(...)
            ```
            
    - **Client**
        - 서비스명 + Client
            
            ```kotlin
            object StaccatoClient { ... }
            ```
            
    - **ApiService**
        - 카테고리명 + ApiService
            
            ```kotlin
            interface TravelApiService { ... }
            ```
            
    - **DataSource**
        - `interface` : 카테고리명 + DataSource
            
            ```kotlin
            interface TravelDataSource { ... }
            ```
            
        - `implementation` : 카테고리명 + source 타입 + DataSource
            
            ```kotlin
            class TravelRemoteDataSource() { ... }
            ```
            
    - **Repository**
        - `interface` : 카테고리명 + Repository
            
            ```kotlin
            interface TravelRepository { ... }
            ```
            
        - `implementation` : 카테고리명 + Default + Repository
            
            ```kotlin
            class TravelDefaultRepository() { ... }
            ```
            
    
    > 📂 presentation
    > 
    - **Handler**
        - 화면명 + Handler
            
            ```kotlin
            // ex) TravelFragment.kt에 사용되는 Handler
            interface TravelHandler { ... }
            ```
            
    - **UiModel**
        - 화면명 + UiModel
            
            ```kotlin
            // ex) TravelFragment.kt에 사용되는 UiModel
            data class TravelUiModel(...)
            ```
            
    - **ViewModel**
        - 화면명 + ViewModel
            
            ```kotlin
            data class TravelViewModel(...)
            ```
            
    
    > util
    > 
    - **Mapper**
        - 카테고리명 + Mapper
            
            ```kotlin
            data class TravelMapper(...)
            ```
            

### Function

- **camelCase**, 동사 또는 동사구로 시작, 요약이 아닌 풀네임으로 작성
    
    > 함수 순서
    > 
    - 기본적으로 호출 순서
    - `override`
    - `public`
    - `private`
        - 공용 private 함수를 맨 아래에 위치
    - `companion object`
    
    > ApiService
    > 
    - **@GET**
        
        ```kotlin
        fun getXXX(...)
        ```
        
    - **@POST**
        
        ```kotlin
        fun postXXX(...)
        ```
        
    - **@DELETE**
        
        ```kotlin
        fun deleteXXX(...)
        ```
        
    - **@PUT**
        
        ```kotlin
        fun putXXX(...)
        ```
        
    
    > DataSource, Repository
    > 
    - **@GET**
        - 단수
            
            ```kotlin
            fun getXXX(...)
            ```
            
        - 복수
            
            ```kotlin
            // 조건을 걸어 일부만 가져올 때
            fun getXXXs(...)
            
            // 전부 가져올 때
            fun getAllXXXs(...)
            ```
            
    - **@POST**
        
        ```kotlin
        fun addXXX(...) or fun createXXX(...)
        // add 우선시 하되, create 필요할 때 공유 후 사용
        ```
        
    - **@DELETE**
        
        ```kotlin
        fun deleteXXX(...)
        ```
        
    - **@PUT**
        
        ```kotlin
        fun updateXXX(...)
        ```
        
    
    > ViewModel
    > 
    - **초기 설정할 때** (ex. observers, bindings…)
        
        ```kotlin
        fun setupXXX(...)
        ```
        
    - **서버에서 데이터를 불러올 때**
        
        ```kotlin
        fun fetchXXX(...)
        ```
        
    - **서버에서 데이터를 저장할 때**
        
        ```kotlin
        fun saveXXX(...)
        ```
        
    - **return이 있는 데이터를 불러올 때**
        
        ```kotlin
        fun getXXX(...)
        ```
        
    - **특정 객체를 찾을 때**
        
        ```kotlin
        fun findXXX(...)
        ```
        

### Variable

**3️⃣ Variable**

- **camelCase**, 명사 또는 명사구로 시작, 요약이 아닌 풀네임으로 작성
    
    ```kotlin
    val userName = "user"
    ```
    
- 클래스명과 프로퍼티명을 중복하지 않는다.
    
    ```kotlin
    data class User(
    	val userName: String, // X
    	val name: String, // O
    )
    ```
    

### Constant

**4️⃣ Companion Object 내의 Constant**

- **UPPER_SNAKE_CASE**(모두 대문자), 밑줄로 단어 구분, scalar 값은 const 변경자 사용
    
    ```kotlin
    const val NUMBER = 5
    val NAMES = listOf("Alice", "Bob")
    val EMPTY_ARRAY = arrayOf()
    ```
    

### Test

## 이름 짓기

### 테스트 케이스 이름

- JUnit5를 사용하는 경우에는 `@DisplayName`을 통해 테스트 케이스 이름을 정의하고 함수명은 중복되지 않으면서 최대한 유지보수가 필요없도록 만들어준다.

Do

```kotlin
@DisplayName("1 더하기 2는 3이어야 한다")
@Test
fun add() { /* Test Code */ }

@DisplayName("1 더하기 2는 3이어야 한다")
@Test
fun test1() { /* Test Code */ }
```

Do not

```kotlin
@DisplayName("1 더하기 2는 3이어야 한다")
@Test
fun `1 더하기 2는 3이어야 한다`() { /* Test Code */ }
```

- JUnit4를 사용하는 경우에는 선택의 여지가 없으므로 무조건 함수명으로 테스트 케이스 이름을 정의한다.

```kotlin
@Test
fun `1 더하기 2는 3이어야 한다`() { /**/ }
```

- 클래스명이나 함수명은 변경될 수 있으므로 테스트 케이스 이름에는 클래스명이나 함수명을 넣는 것을 최대한 지양한다.

Do (recommended)

```kotlin
@Test
fun `1 더하기 2는 3이어야 한다`() { /**/ }
```

Do not (optional)

```kotlin
@Test
fun `Calculator에서 add(1, 2)를 호출하면 3을 반환해야 한다`() { /**/ }
```

### 테스트 클래스 이름

- IDE의 기본을 따라 `Calculator`에 대한 테스트 클래스는 `CalculatorTest`로 한다.

```kotlin
// Calculator.kt
class Calculator { /* ... */ }
```

```kotlin
// CalculatorTest.kt
class CalculatorTest { /* ... */ }
```

# **🆇 XML Convention**

### ID

**xml IDs**

**CamelCase의 대문자를 축약**한 형태 단, 축약해서 한 글자라면 풀네임 작성 ex) TextView → `tv` , Space → `space`

| **View** | **축약형** |
| --- | --- |
| TextView | tv_ |
| ImageView | iv_ |
| CheckBox | cb_ |
| RecyclerView | rv_ |
| EditText | et_ |
| ProgressBar | pb_ |
| FrameLayout | frame_ |
| TableLayout | table_ |
| TabLayout | tab_ |
| NestedScrollView | nsv_ |
| Space | space_ |
| Switch | switch_ |
| AbcDeFgh | adf_ |
| Abcdef | abcdef_ |
| MyCustomView | my_custom_view |
| YourView | your_view |
| Button | btn_ |

**예외**

- View의 이름에 Material, AppCompat이 있다면 이는 생략
    - ex) MaterialToolbar → `toolbar`
- View의 이름이 Toolbar, Divider 와 같이 1개의 대문자만 존재한다면 풀네임 작성 단, Button은 btn으로 작성
    - ex) Divider → `divider` , Button → `btn`
- Layout View의 경우 Layout 글자는 생략하고 종류 이름만 작성
    - ex) FrameLayout → `frame`

### Layout

- `<WHAT>_<WHERE>`

### WHAT

| Prefix | 설명 |
| --- | --- |
| `activity_` | Activity에서 쓰이는 layout |
| `fragment_` | Fragment에서 쓰이는 layout |
| `dialog_` | Dialog에서 쓰이는 layout |
| `view_` | CustomView에서 쓰이는 layout |
| `item_` | RecyclerView, GridView, ListView등에서 ViewHolder에 쓰이는 layout |
| `layout_` | `<include/>`로 재사용되는 공통의 layout |

### 예시

- `activity_main`: MainActivity의 layout
- `fragment_request`: RequestFragment의 layout
- `dialog_contact`: 문의안내 Dialog의 layout
- `view_rating`: 커스텀으로 만든 RatingView의 layout
- `item_my_car`: 내차량 목록에서 사용되는 각각의 item의 layout
- `layout_dealer_review`: 재사용되는 딜러리뷰 layout

### Drawable

- `<WHAT>(_<WHERE>)_<DESCRIPTION>(_<SIZE>)`
- 이미지가 여러군데에서 활용될 경우, `<WHERE>`는 생략 가능하다.
- 이미지의 크기가 1개밖에 없는 경우, `<SIZE>`는 생략 가능하다.

### What

| Prefix | 설명 |
| --- | --- |
| `btn_` | 버튼으로 쓰이는 이미지 |
| `ic_` | 버튼이 아닌 화면에 보여지는 아이콘 이미지 |
| `bg_` | 버튼이 아닌 화면에 보여지는 배경 이미지 |
| `img_` | 실제사진이거나 아이콘형태가 아닌 일러스트형태의 이미지 |
| `div_` | divider로 활용되는 이미지 |

### Selector

- 배경이나 버튼에서 View의 상태에 따라서 drawable이 변해야 하는 경우에 대한 이름은 아래와 같다.

| 상태 | Suffix |
| --- | --- |
| Normal | `_normal` |
| Pressed | `_pressed` |
| Focused | `_focused` |
| Disabled | `_disabled` |
| Selected | `_selected` |

### Background

- 배경색이 pressed상태에 따라서 white -> sky_blue로 변하는 경우는 `bg_white_to_sky_blue.xml`로 한다.
- 배경이 white색의 24dp로 테두리를 그리는 경우는 `bg_white_radius_24dp.xml`로 한다.
- 배경이 투명하며 배경의 선만을 sky_blue색의 8dp로 테두리를 그리는 경우는 `bg_stroke_sky_blue_radius_8dp.xml`로 한다.

### 기타

- `img_xxx`의 경우 파일의 크기가 큰경우가 많으므로 [[tinypng](https://tinypng.com/)](https://tinypng.com/)에서 파일크기를 줄인뒤에 추가 해주어야 한다. (GitHub [[imgbot](https://github.com/marketplace/imgbot)](https://github.com/marketplace/imgbot)을 사용한다면 생략 가능)
    - 대부분 용량이 큰 파일이어서 xxxhdpi에만 넣는다.

### 예시

- `btn_call_normal.png`: 전화걸기 버튼 이미지
- `btn_call_pressed.png`: 전화걸기 버튼 눌렸을때의 이미지
- `btn_call.xml`: 전화걸기 버튼 이미지의 selector xml
- `ic_dealer_gift.png`: 딜러가 보내준 기프티콘을 보여줄때 표시되는 이미지
- `img_splash_chart.png`: 스플래시 화면에서 보여지는 차트 이미지

### Dimension

- `<WHERE>_<DESCRIPTION>_<WHAT>`
- 여러 군데에서 재사용되는 개념이라면 변수로 정의해서 `@dimen/xxx`와 같이 사용
- 그렇지 않다면 명시적으로 `16dp`와 같이 작성

### Margin/Padding

- 대부분의 `margin/padding`은 아래 정의된 `space_xxx`로만 사용되도록 한다.

```xml
<dimen name="space_x_small">8dp</dimen>
<dimen name="space_small">12dp</dimen>
<dimen name="space_medium">16dp</dimen>
<dimen name="space_s_large">18dp</dimen>
<dimen name="space_large">20dp</dimen>
<dimen name="space_x_large">24dp</dimen>
```

- 그외에 특정 화면에서 위의 값을 따르지 않는경우, `<WHERE>_<DESCRIPTION>_<WHAT>`의 규칙으로 만든다.

```xml
<dimen name="register_car_item_car_model_start_padding">40dp</dimen>
<dimen name="register_car_item_grade_start_padding">56dp</dimen>
<dimen name="register_car_item_car_detail_start_padding">72dp</dimen>
```

- 2번이상 쓰이는 경우는 dimen에 정의해주는 것을 강제하고 1번만 쓰이는 경우에는 xml코드에 넣어도 괜찮은것으로 한다.

### Height/Size

- 높이만 지정할때는 `height`, 1:1 비율로 같은 값이 들어갈때는 `size`로 한다.

```xml
<dimen name="toolbar_height">56dp</dimen>
<dimen name="register_input_view_default_height">280dp</dimen>
<dimen name="register_input_view_collapse_height">200dp</dimen>
<dimen name="dealer_profile_image_size">48dp</dimen>
```

### String

- `<WHERE>_<DESCRIPTION>`
- 특정화면에서 쓰이는 텍스트 아니라 여러군데에서 공통으로 재사용될 텍스트라면 `all_<DESCRIPTION>`로 이름을 짓는다

### 예시

- `permission_dialog_camera_title`: 카메라권한을 요구하는 Dialog의 제목
- `permission_dialog_camera_description`: 카메라권한을 요구하는 Dialog의 설명내용
- `all_yes`: 네
- `all_ok_understand`: 여러 Dialog에서 `네, 알겠습니다`로 쓰이는 공통의 텍스트

### 문단

- 문단형태의 긴 문자열로 개행(`\\n`)이 필요한 경우, `\\n`을 다음줄의 앞에 쓴다.

```xml
 <string name="sample">문단 첫번째줄
        \\n문단 두번째줄
        \\n문단 세번째줄</string>
```

### **Theme/Style**

- Theme는 `theme.xml`, Style은 `style.xml`에 추가한다.
- 1번만 쓰이는 경우에는 style을 만들지 않는다.
(단, 앞으로 재사용될 가능성이 높은 경우에는 가능)
- 모든 style은 parent를 갖는다.

### Naming

- style의 이름은 parent의 이름패턴과 맞춘다

```xml
<style name=”Widget.HeyDealer.Button” parent=”@style/Widget.AppCompat.Button”>
...
</style>
```

- parent에서 일부 내용만 수정하고자 하는경우, parent이름 뒤에 달라진 내용의 내용을 추가해준다

```xml
<style name="Theme.HeyDealer.Transparent" parent="Theme.HeyDealer">
...
</style>
```

- Base Style과 Theme의 경우는 앞에 `Base`를 붙인다.

```xml
<style name="Base.Theme" parent="..." />
<style name="Base.Theme.Transparent">...</style>
<style name="HeyDealerTheme" parent="Base.Theme">...</style>
<style name="HeyDealerTheme.Transparent" parent="Base.Theme.Transparent" />

<style name="Base.TextAppearance.HeyDealer" parent="...">...</style>
<style name="Base.TextAppearance.HeyDealer.Headline">...</style>
<style name="TextAppearance.HeyDealer.Headline1" parent="Base.TextAppearance.HeyDealer.Headline">...</style>
<style name="TextAppearance.HeyDealer.Headline2" parent="Base.TextAppearance.HeyDealer.Headline">...</style>
```

### Attribute

- Attribute이름은 `camelCase`로 한다.

```xml
<attr name="numStars" format="integer" />
```

- 기존에 정의되어있는 `android:xxx`와 같은 동작을 유도하는 경우, 이 tag를 재사용한다.

```xml
<declare-styleable name="SpannedGridLayoutManager">
 <attr name="android:orientation" />
...
</declare-styleable>
```

### 기타

- `android:xxxLeft/android:xxxRight` 대신 `android:xxxStart/android:xxxEnd`로 사용한다.(기타 Left/Right로 사용하는 부분 모두)