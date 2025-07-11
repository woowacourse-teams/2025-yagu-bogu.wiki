Gradle JDK Version: 21

Kotlin: 2.1.0

# SDK

- Android SDK 버전 선정 및 이유 정리
    - 앱이 얼마나 많은 사용자 기기를 지원할지(**`minSdkVersion`**), 최신 안드로이드 기능과 보안을 얼마나 활용할지(**`targetSdkVersion`**) 결정한다.
    - 앱이 어디까지 지원 가능한지 파악할 수 있고 기기 이슈, 지원 정책을 명확히 설명할 수 있어야 한다.

### Android SDK

- **minSdkVersion: 29 (android 10.0)**
    - **충분히 높은 보급률**: 전체 사용자 중 약 88% 이상을 커버할 수 있어 현실적인 선택임
    - **레거시 대응 제거로 인한 개발 효율 향상**: 버전이 낮으면 버전별 조건 분기 증가
    - **새로 도입된 기능 활용**: 다크모드(Dark Theme), 앱 사용 중에만 권한 허용(Foreground Permissions)
- **targetSdkVersion: 36 (최신 버전)**
    - 최신 API 수준을 타겟팅하면 앱에서 플랫폼의 최신 기능을 활용해 사용자 환경을 개선할 수 있음

# 기술 스택 선정

- 기술 스택 선정 및 선정 이유 정리
    - 사용 기술에 대한 이해도를 높이고, 추후 기술적 선택을 설명할 수 있어야 한다.

### **객체 직렬화: Parcelable**

- **빠른 속도**: Reflection 없이 작동해 `Serializable`보다 직렬화 속도가 빠름
- **안드로이드 최적화**: `Intent`, `Bundle` 등 안드로이드 기본 컴포넌트와의 호환성이 뛰어남
- **개발 편의성**: Kotlin의 `@Parcelize`를 활용하면 보일러플레이트 코드 없이 쉽게 사용 가능

### **이미지 로딩 라이브러리: Coil**

- **Kotlin과 Coroutines 기반**으로 최적화되어 있어 Android 프로젝트와 자연스럽게 통합 가능
- **경량화된 구조**로 Glide보다 메모리 사용량이 적고, 빠른 이미지 로딩 성능 제공
- **Jetpack Compose를 공식 지원**하여, 향후 Compose 기반 UI로의 마이그레이션 시에도 유연하게 대응 가능

### **데이터 직렬화: Kotlinx Serialization**

- **컴파일 타임 최적화**: 빌드 시점 코드 생성으로 런타임 오버헤드를 제거, 리플렉션 대신 정적 코드 생성으로 성능 향상과 메모리 사용량 감소 및 GC 압박 완화를 제공
- **타입 안전성**: Kotlin 타입 시스템과 완벽 통합되어 컴파일 타임 오류 검출로 런타임 예외를 방지, Null Safety 및 타입 검증을 자동화
- **개발 효율성**: 최소 보일러플레이트 코드와 직관적인 어노테이션 기반 설정을 제공, JetBrains 공식 지원으로 장기적 안정성을 보장

### **네트워크 및 API 통신**

- **Retrofit**
    - **간결한 구현**: OkHttp 위에 구축된 고수준 추상화 라이브러리로, API 인터페이스만 정의하면 자동으로 HTTP 요청을 처리해주어 **코드 작성이 간단**
    - **확장성**: 다양한 Converter 및 CallAdapter를 지원해 **유연하게 커스터마이징**
- **Retrofit Kotlinx Serialization Converter**
    - **Kotlin 친화적**: Kotlin에서 공식 지원하는 `kotlinx.serialization`을 사용할 수 있어 **언어 일관성과 개발 효율성**을 높임
    - **경량 및 성능**: Gson 대비 **경량화되어 있고 직렬화 속도도 빠르며**, 커스텀 직렬화 로직 구현도 용이

### **네트워크 디버깅 - OkHttp Logging Interceptor**

- **Retrofit과 연동**하여 HTTP 요청 및 응답을 로그로 출력
- API 통신의 **요청/응답 데이터, 헤더, 상태 코드** 등을 모니터링 가능
- 디버깅 및 개발 중 **네트워크 문제 추적에 용이**

### **MVVM 아키텍처 & 상태 관리: LiveData & AAC ViewModel**

- **아키텍처 분리**: MVVM 패턴으로 비즈니스 로직과 UI 완전 분리, 테스트 용이성과 유지보수성 향상, 개발자와 디자이너 독립 작업 환경 제공
- **라이프사이클 인식 상태 관리**: LiveData의 라이프사이클 자동 인식으로 활성 상태에서만 UI 업데이트, 메모리 누수와 크래시 방지
- **구성 변경 대응**: AAC ViewModel의 구성 변경 시 UI 상태 자동 유지, 불필요한 데이터 재로딩 방지, 큰 데이터 저장과 직렬화 없는 처리 지원

### **비동기 처리 - Kotlin Coroutines**

- 비동기 작업을 **간결하고 직관적인 코드**로 작성 가능
- **Main-Safe**하게 UI 스레드와 백그라운드 스레드 간 전환을 지원
- `suspend` 와 같은 구성 요소를 통해 **비동기 흐름 제어 및 예외 처리**에 유리

### **테스트**

- **JUnit4 & JUnit5**
    - **안드로이드 호환성**: JUnit4는 안드로이드에서 기본적으로 지원되며, `@RunWith(AndroidJUnit4::class)` 등을 통해 계측 테스트에 적합
    - **표현력 향상**: JUnit5는 다양한 확장 기능(`@Nested`, `@DisplayName`, 조건부 실행 등`)을 제공하여 **보다 유연하고 읽기 쉬운 테스트 코드 작성**이 가능
- **AssertJ**
    - **가독성 높은 Fluent API**: 자연어에 가까운 체이닝 방식(`assertThat(list).isNotEmpty()`)으로 **테스트 의도를 명확히 표현**
    - **JUnit과의 호환성**: JUnit과 잘 통합되어 있어 함께 사용하기에 적합

### **지도**

- Google Map API
    - [https://mapsplatform.google.com/?utm_experiment=13102543](https://mapsplatform.google.com/?utm_experiment=13102543)
    

### **로그인**

- Google Login
  - [https://developer.android.com/identity/sign-in/credential-manager-siwg?hl=ko](https://developer.android.com/identity/sign-in/credential-manager-siwg?hl=ko)