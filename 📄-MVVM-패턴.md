# ☝️ MVVM 패턴
<br>

## 📌 MVVM 패턴 개요
<br>

- `MVVM`의 기반인 `Presentation Model` 은 Microsoft의 Ken Cooper 와 Ted Peters 이 개발.

- `Presentation Model` 목적은 유저 이벤트 주도적인 프로그래밍

- Microsoft의 John Gossman 이 2005년 MVVM 패턴 개발.

- `MVVM` 패턴은 `.NET` (Windows OS 용 소프트웨어 개발 프레임워크) 에 속한 하나의 UI 프레임워크인 Windows Presentation Foundation (WPF) 에 포함됨

<br>
  <img width="927" alt="1" src="https://github.com/user-attachments/assets/22989c31-46f8-4eb3-aeb3-5e15c6af7250" />
  <br><br>

  참고 : [Model–view–viewmodel](https://en.wikipedia.org/wiki/Model%E2%80%93view%E2%80%93viewmodel)

<br><br>

## 📌 MVVM 패턴 역사 및 특징
  
<br>
<img width="700" alt="2" src="https://github.com/user-attachments/assets/020609b9-27b2-48e4-8f85-6aff80d7ca6e" />
<br><br>

- MVP 패턴과 유사하지만 뷰를 추상화한 모델을 갖는 PM 패턴이 2004년에 발표

<br>
<img width="686" alt="3" src="https://github.com/user-attachments/assets/6d9c1ccd-8011-4b83-aa74-f8419c82fa7f" />
<br><br>

- 2005년 PM 모델과 동일한 MVVM 패턴 발표

- 뷰의 상태와 행동을 포함한 뷰의 추상화를 특징으로 하는 공통점을 갖음

- MVVM 패턴은 WPF의 주요 특징으로 유저의 인터페이스를 생성하는데 더 표준화함

<br>
<img width="684" alt="4" src="https://github.com/user-attachments/assets/d313798f-1444-456d-828e-64eb77d2e88e" />
<br><br>

- WPF의 MVVM을 잘 설명한 글에서는 ViewModel이란 언급 없이 PM 만을 언급하지만 이는 MVVM 패턴이라 봐도 무방
    - 좀 더 포괄적인 개념을 갖는 패턴을 언급하고 싶었던 것이 아닐까 추측

<br>
<img width="688" alt="5" src="https://github.com/user-attachments/assets/0063186f-9fa8-48ef-990a-8c5147332a52" />
<br><br>

- ViewModel은 MVP 의 Presenter와 다르게 뷰의 참조값을 갖지 않고 뷰모델의 프로퍼티를 뷰에서 바인드

- ViewModel의 프로퍼티는 Model 의 데이터와 특정 뷰의 상태를 나타냄

- ViewModel의 객체는 뷰의 DataContext 로 설정됨

- data binding을 통해 뷰모델의 프로퍼티 값들이 변하면 변한 값들은 자동으로 뷰에 전파됨
<br>

참고 : [Patterns - WPF Apps With The Model-View-ViewModel Design Pattern](https://learn.microsoft.com/en-us/archive/msdn-magazine/2009/february/patterns-wpf-apps-with-the-model-view-viewmodel-design-pattern#the-evolution-of-model-view-viewmodel)

<br><br>

## 📌 MVVM 정의

<br>
<img width="697" alt="6" src="https://github.com/user-attachments/assets/1b3c7a77-8026-44a4-af13-c1f86ebd10d8" />
<br><br>

- 뷰에서 바인딩의 소스 객체를 DataContext 프로퍼티로 정의하여 이를 통해 객체의 프로퍼티에 접근 가능

- 뷰모델의 인스턴스는 뷰(XML) 에서 data context를 통해 정의
<br>

참고 : [Data binding overview - WPF .NET](https://learn.microsoft.com/en-us/dotnet/desktop/wpf/data/?view=netdesktop-9.0)

<br>
<img width="692" alt="7" src="https://github.com/user-attachments/assets/ca9ad9c0-e686-41dd-8d00-3596cf674962" />
<br><br>

- .NET의 다른 버전인 MAUI 에서는 DataContext 가 아닌 BindingContext 를 통해 뷰모델 객체를 선언
<br>

참고 : [Data binding and MVVM - .NET MAUI](https://learn.microsoft.com/en-us/dotnet/maui/xaml/fundamentals/mvvm?view=net-maui-9.0#simple-mvvm)

<br>
<img width="688" alt="8" src="https://github.com/user-attachments/assets/87d7c22e-7eaa-4fca-a4c7-f887fbaa1b1a" />
<br><br>

- ViewModel 의 초기화는 XAML 파일에서 가능

- ViewModel의 초기화를 code-behind 파일에서도 가능
<br>

참고 : [Data binding and MVVM - .NET MAUI](https://learn.microsoft.com/en-us/dotnet/maui/xaml/fundamentals/mvvm?view=net-maui-9.0#simple-mvvm)

<aside>

    💡 code-behind 란?

      XAML 파일과 연결된 C# 또는 VB.NET 코드 파일을 의미

</aside>

<br>
<img width="686" alt="9" src="https://github.com/user-attachments/assets/a3f3b3f5-a43d-4e24-bd32-9fad16b25e06" />
<br><br>

참고 : [Code-Behind and XAML - WPF .NET Framework](https://learn.microsoft.com/en-us/dotnet/desktop/wpf/advanced/code-behind-and-xaml-in-wpf?view=netframeworkdesktop-4.8)

- 안드로이드 관점에서 code-behind 는 Activity / Fragment. 
이곳에서 ViewModel 을 초기화하며 View와 ViewModel 간의 Data Binding을 연결

- **MVVM 패턴에서 Code-Behind를 써도 되는가?**
    - MVVM 패턴에서는 Code-Behind 를 비워두는 것이 이상적.
    - 하지만 완전히 배제해야 하는 것은 아님. 
    Code-Behind를 사용할 수 있는 경우는 순수하게 UI 관련된 로직만 포함할 때이다.

<br>

참고 : [Why to avoid the codebehind in WPF MVVM pattern?](https://stackoverflow.com/questions/6421372/why-to-avoid-the-codebehind-in-wpf-mvvm-pattern)

<br><br>

# ✌️ 안드로이드 MVVM 패턴
<br>

## 📌 Data Binding
<br>

- Deprecated 된 기능이므로 간단하게 짚고 넘어가기

- WPF 와 유사하게 XML로 구성된 뷰에 업데이트 되는 상태를 렌더링하고, 
뷰에서 감지된 유저 이벤트를 뷰모델로 전달.
이 과정에서 data binding API 사용

- 뷰에서 ViewModel 인스턴스 선언

<br>
<img width="777" alt="10" src="https://github.com/user-attachments/assets/e5dfe99d-de60-44c6-9460-785d04ef6b91" />
<br><br>

- WPF에서는 Binding Engine이 동적으로 바인딩을 수행

- Android에서는 Data Binding 라이브러리가 Binding 클래스를 생성해야 함.
Activity / Fragment 에서 Binding 객체 생성.
XML 를 inflate 하여 뷰 객체로 변환하여 메모리에 로드하여 띄우는 방식.
(setContentView 는 내부에 inflate 존재)

<br>
<img width="774" alt="11" src="https://github.com/user-attachments/assets/ea3c0b99-03f7-4999-9bc1-cd3e84fa4361" />
<br><br>

- data binding 을 통해 ViewModel 의 View State 프로퍼티를 관측하고 User Action 함수를 호출

<br>    
<img width="763" alt="12" src="https://github.com/user-attachments/assets/c2f4a35e-6be7-4380-b157-e9c1ed1c5f42" />
<br><br>

참고 : [(Deprecated) Data Binding in Android  |  Android Developers](https://developer.android.com/codelabs/android-databinding#0)