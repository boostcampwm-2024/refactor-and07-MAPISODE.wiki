# UDF 패턴

## 📌 Flux Architecture - UDF 기원

<img width="580" alt="1" src="https://github.com/user-attachments/assets/fbe138fd-c519-464b-a4d0-5349a0c1e57a" />
<br><br>
<img width="951" alt="2" src="https://github.com/user-attachments/assets/509b7732-1538-4f04-9bb7-3ee87081e17f" />
<br><br>

참고 : [Engineering at Meta](https://www.facebook.com/Engineering/posts/check-out-this-deep-dive-on-flux-the-application-architecture-that-facebook-uses/10152340248672200/)

참고 : [Flux: An Application Architecture for React – React Blog](https://legacy.reactjs.org/blog/2014/05/06/flux.html)

- 2014년 Facebook 에서 공개한 Flux Architecture 에서 Uni-directional data flow 패턴을 공개

- UDF 는 React 를 위한 패턴으로 소개되었음

<br>
<img width="868" alt="3" src="https://github.com/user-attachments/assets/fb9858a1-4edf-4f93-8cc7-65bd278f06d4" />
<br><br>

- Flux Architecture 의 핵심은 UDF

<br>
<img width="872" alt="4" src="https://github.com/user-attachments/assets/fbfba522-7c46-4961-bc79-7e44ce70a0f3" />
<br><br>

- MVC 패턴에서 Model의 동시성 문제를 해결하기 위해 발전된 패턴

- Flux Architecture 는 세가지 주요 파트로 구분 : Stores, Views, Dispatcher ( MVC 의 역할과 유사 )

- Flux Application 의 최상단에서 MVC 패턴이 사용되어 Stores 로부터 데이터를 얻고 자식 컴포넌트에게 데이터를 전달
( 안드로이드의 Activity 에서 MVC 패턴을 사용할 수 있는 것과 유사 )

- Flux 의 UDF의 패턴 흐름
    1. View 에서 유저와 상호작용
    2. View 가 중앙 dispatcher를 통해 action 전파
    3. 데이터와 비지니스 로직을 갖는 Stores 가 action 을 얻음
    4. action 에 대응되는 업데이트를 진행하여 해당되는 뷰를 업데이트

참고 : [In-Depth Overview | Flux](https://web.archive.org/web/20220807201252/https://facebook.github.io/flux/docs/in-depth-overview/#structure-and-data-flow)
<br><br>

## 📌 React - UDF 패턴

- 아카이브 된 React 문서에서는 UDF 라고 항상 언급하지만 최신 React 문서는 절대 언급하지 않음

- 최신 React 문서에서는 Unidrectional Data Flow 대신 0ne-way Data Flow 라고 언급
    
    ( 둘 다 동의어 상관없지만 의도적으로 사용하지 않는 느낌이 있음 )
    ( MVC 를 극복하기 위해 발전된 패턴으로부터 훨씬 많은 변화가 있었기 때문이 아닐까 추측)
    
<br>
<img width="912" alt="5" src="https://github.com/user-attachments/assets/03be9559-3d6a-4b1b-a988-f06faffd47e5" />
<br><br>

- one-way data flow 는 상위 컴포넌트에서 하위 컴포넌트로 데이터를 넘겨주는 것

- 모든 컴포넌트는 state 를 기반으로 렌더링

- state 가 어느 컴포넌트에 위치해야 하는지 결정
    1. state를 사용하는 컴포넌트의 가장 가까운 공통 부모 컴포넌트에 state를 설정
    2. state를 사용하는 컴포넌트의 부모보다 더 위의 컴포넌트에 state를 설정
    3. state를 단독적으로 관리하는 별도 컴포넌트를 만들어 부모 컴포넌트보다 상위에 위치시킴

- useState api 를 사용하여 `state`와 state를 업데이트하는 `set function` (callback) 선언

<br>
<img width="498" alt="6" src="https://github.com/user-attachments/assets/26165202-5248-4cf2-9674-9f432a29737e" />
<br><br>

- updater function을 콜백 함수로 state를 업데이트 하면 해당 state를 사용하는 컴포넌트는 업데이트된 state를 렌더링하여 반영

<br>
<img width="919" alt="7" src="https://github.com/user-attachments/assets/ecfbb896-638d-42c6-a09f-3432b2b928f8" />
<br><br>

- 자식 컴포넌트 내부에서콜백 함수로 state 변경

<br>
<img width="920" alt="8" src="https://github.com/user-attachments/assets/f48703b2-84da-4752-b564-a8d90ddfadb3" />
<br><br>

참고 : [useState – React](https://react.dev/reference/react/useState#setstate)

참고 : [Thinking in React – React](https://react.dev/learn/thinking-in-react#step-4-identify-where-your-state-should-live)

# 안드로이드 UDF 패턴

## 📌 Jetpack Compose - UDF

<br>
<img width="869" alt="9" src="https://github.com/user-attachments/assets/defc868e-8745-4a47-9bae-dea36a4e2898" />
<br><br>

- Composable 컴포넌트는 state 를 받고 event ( user action ) 을 드러냄

- event handler 인 lambda 함수는 React 에서 set function 의 역할

- by remember { } 는 React 의 useState api 에서 상태를 저장하는 기능과 유사

<br>
<img width="866" alt="10" src="https://github.com/user-attachments/assets/edf18647-87a2-4d57-bfb1-424b34b3d003" />
<br><br>

- UDF 패턴 : state 는 아래로 흐르며, 이벤트는 위로 흐름

- UDF 특징 : state 를 띄우는 컴포저블 ( 컴포넌트 ) 와 state 를 저장하고 변경하는 앱의 다른 부분을 분리
    - 다른 부분 : 대표적으로 ViewModel
    - Local State 는 컴포저블 내부에서 둘 다 처리 가능

- UI 에서 오는 이벤트 뿐만 아니라 data layer 에서 오는 이벤트 또한 존재

- UI 에서의 event handler 는 lambda 함수로 처리하며
ViewModel 에서의 envent handler 는 함수 호출로 처리됨

<br>
<img width="863" alt="11" src="https://github.com/user-attachments/assets/90e46078-cc67-4a78-b6a8-d9390e6199da" />
<br><br>

- 모든 입력값은 이벤트로 표현되어야 함

- 이벤트가 상태를 변경할 때, ViewModel 은 이벤트를 처리하고 상태를 업데이트 하는 대표적인 한 가지 방법

- state 는 절대 event handler 외부에서 변경되어서는 안됨

- 자식 컴포저블에게 state 와 람다식의 event handler 을 immutable values 로 인자를 통해 전달

참고 : [Architecting your Compose UI  |  Jetpack Compose  |  Android Developers](https://developer.android.com/develop/ui/compose/architecture)