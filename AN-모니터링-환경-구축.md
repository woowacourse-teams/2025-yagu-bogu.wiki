# ✅ 로깅 전략 및 모니터링 환경

## 1. 로깅 시스템 개요

- **Timber** 로깅 라이브러리를 사용하여 일관된 로깅 처리
- **환경별 로그 출력 전략 분리 (Debug / Release)**
- **Crashlytics**를 통한 운영 환경 예외 수집 및 분석

---

## 2. Timber 설정

### 🔹 공통 설정
- Timber 초기화는 `Application.onCreate()`에서 수행
- 커스텀 Tree를 정의하여 환경에 따라 다르게 로깅 처리

### 🔹 Debug 환경 (`BuildConfig.DEBUG == true`)
```kotlin
Timber.plant(YaguBoguDebugTree())
FirebaseCrashlytics.getInstance().isCrashlyticsCollectionEnabled = false
```

- `YaguBoguDebugTree`를 통해 로그 출력
- Crashlytics 자동 수집 비활성화
- 로그 태그는 `파일명:라인번호` 형식으로 출력

```kotlin
class YaguBoguDebugTree : Timber.DebugTree() {
    override fun createStackElementTag(element: StackTraceElement): String =
        "${element.fileName}:${element.lineNumber}"
}
```

### 🔹 Release 환경
```kotlin
Timber.plant(YaguBoguReleaseTree())
```

- `YaguBoguReleaseTree`는 `DEBUG` 이하 로그 무시
- `INFO`, `WARN`, `ERROR` 레벨만 처리
- 로그는 Crashlytics로 전송되며, 예외(`Throwable`)도 함께 기록

```kotlin
class YaguBoguReleaseTree : Timber.Tree() {
    override fun log(priority: Int, tag: String?, message: String, t: Throwable?) {
        if (priority <= Log.DEBUG) return
        FirebaseCrashlytics.getInstance().log("$tag: $message")
        t?.let { FirebaseCrashlytics.getInstance().recordException(it) }
    }
}
```

---

## 3. HTTP 로깅 설정 (OkHttp + Retrofit)

### HttpLoggingInterceptor 구성
```kotlin
HttpLoggingInterceptor().apply {
    level = if (BuildConfig.DEBUG) {
        HttpLoggingInterceptor.Level.BODY
    } else {
        HttpLoggingInterceptor.Level.NONE
    }
}
```

| 환경     | 로그 수준                         |
|----------|----------------------------------|
| Debug    | `BODY`: 요청/응답 전체 로그 출력 |
| Release  | `NONE`: 민감 정보 보호 및 성능 최적화 |

---

## 4. 로그 레벨 및 기준

| 상황 설명                                          | 로그 레벨              | 사용 예시                            |
|---------------------------------------------------|-------------------------|--------------------------------------|
| 앱 흐름, 상태 확인용 일반 로그                      | `Timber.d()`            | 사용자 선택 이벤트, ViewModel 상태   |
| 사용자 입력 오류, 빈번하게 발생하는 처리 가능한 예외 | `Timber.w()`            | 위치 권한 없음, 통신 실패 등         |
| 예측하지 못한 오류, 앱 안정성과 관련된 이슈          | `Timber.e(throwable)`   | API 실패 예외, NPE 등               |

---

## 5. Crashlytics 연동

| 항목                | 내용                                                                 |
|---------------------|----------------------------------------------------------------------|
| 로그 기록            | `YaguBoguReleaseTree`에서 `Crashlytics.log()` 사용                   |
| 예외 전송            | `Crashlytics.recordException()` 호출로 예외 전송                     |
| 수집 조건            | **릴리즈 환경**에서 `priority > DEBUG`이고 `Throwable`이 있는 경우만 |
| 수집 비활성화 (개발) | `FirebaseCrashlytics.getInstance().isCrashlyticsCollectionEnabled = false` |

---

## 6. 보완 및 확장 제안

- **로그 포맷 통일**: `[파일명:라인번호] [레벨] 메시지` 형식으로 통일하면 로그 추적 용이
- **민감 정보 보호**: 사용자 정보, 토큰 등이 로그에 포함되지 않도록 별도 필터링 또는 가공 필요
- **네트워크 레벨 예외 로깅 정제**: 빈번한 API 실패 로그는 WARN 레벨로 구분, 과도한 로그 방지
