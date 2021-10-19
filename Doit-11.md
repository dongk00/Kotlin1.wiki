# 11 제트팩 라이브러리

## 11 - 1 제트팩과 androidx 소개

### 플랫폼 API Application Programming Interface

> * ART (Android Runtime) 에서 제공하는 안드로이드 앱의 핵심 라이브러리 (기본 재료)
>
> * 자바 클래스, 안드로이드 클래스 모두 플랫폼 API에 해당
>
> * 사용자 기기의 버전이 달라 호환성 문제 발생 가능

### 제트팩(JetPack)

> * 안드로이드 플랫폼이 기본으로 제공하는 플랫폼 API 외에 따로 추가된 라이브러리
>
> * androidx로 시작하는 패키지명 사용
>
> * 앱을 개발하는 데 필요한 권장 아키텍처 제공
>
> * API 레벨의 호환성 문제 해결
>
> * 플랫폼 API에서 제공하지 않는 다양한 기능 제공
>
> * 제공 라이브러리 : ViewModel, LiveData, Room, Paging 등
>
> * androidx 라이브러리 : appcompat, recyclerview, viewpager2, fragment, drawerlayout ...
>
> * [안드로이드 제트팩 개발자 사이트](https://developer.android.com/jetpack?hl=ko)

## 11 - 2 appcompat 라이브러리

> 안드로이드 앱의 화면을 구성하는 액티비티 만든다.
>
> API 레벨의 호환성 문제를 해결
>
> gradle 파일 dependencies 에 다음 코드 추가 ( 기본으로 추가되어 있음)
~~~
dependencies { 
    implementation 'androidx.appcompat:appcompat:1.2.0' // 버전 입력
}
~~~

### ActionBar
>