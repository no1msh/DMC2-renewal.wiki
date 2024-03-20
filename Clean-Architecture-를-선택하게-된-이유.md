## 지금까지의 상황 (24.03.20)

현재 프로젝트의 상황은 `AppModule`과 `DomainModule`로만 분리가 되어있고 `AppModule` 내에 `Presentation`와 `Data`가 패키지로 구분되어있는 상태입니다.

사실 별다른 문제없이 사용해왔지만, 행여나 다른 안드로이드 개발자가 참여한다고 가정할 때 ~~아키텍처를 쓴다고 말하기가 애매하였습니다.

굳이 따지자면 `DomainModule`에 `Repository interface`를 두고 `DomainModule`에서 다른 `UI Layer` 또는 `Data Layer`를 의존하고 있지 않다보니 `Clean Architecture`가 그나마 가깝다곤 생각하는 중이었습니다.

명확한 아키텍쳐 패턴을 적용하지 않은 이유는 아무래도 빠른 시일 내 배포를 해야했던 데드라인 때문에 최소한의 관심사 분리만 지키자는 생각과 

제가 DMC2를 개발할 당시 아키텍쳐 패턴에 대한 정리가 되어있지 않았던 상황도 한몫하였습니다.

---

## 앞으로의 목표

> 아무래도 아직까지 명확하게 어떤 아키텍쳐 패턴을 지킨다고 할 수 없습니다.

모든 앱에 아키텍쳐 패턴을 적용해야한다는 말에는 동의하지 않지만 다음과 같은 두 사항을 고려하여 아키텍쳐 패턴을 적용할 필요가 있다고 판단하였습니다.

1. 새로운 개발자가 온보딩할 때 혼란스러울 수 있다.
2. 앱의 새 기능이 계속 만들어진다 했을 때 앱의 크기가 커질수록 뒤늦게 아키텍쳐 패턴을 적용하는 것이 번거롭습니다.

> 일종의 기술부채라고 느껴지는 지금, 당장 여유로울 때 개선하는 것이 좋을 것 같습니다.

---

## Clean Architecture vs Android Architecture Guide(이하 안드로이드 권장 아키텍쳐)

> 안드로이드에서 크게 두개의 아키텍쳐 패턴이 대표적으로 제시됩니다.

> 모든 프로그래밍 세계에 은총알은 없듯 개발자가 상황에 맞춰서 장단점을 고려하여 선택해야 합니다.

### Clean Architecture
<img src="https://www.charlezz.com/wordpress/wp-content/uploads/2021/09/www.charlezz.com-mvvm-the-clean-architecture.png" width="40%" height="40%"/>

> 도메인을 가장 고수준으로 생각하여 비즈니스 중점적인 아키텍쳐 패턴입니다.
> Presentation(UI) -> Domain <- Data 와 같은 의존성을 가집니다.

#### 장단점
- `Domain Layer`가 명확하게 존재함을 정해둡니다.
- `UI Layer`와 `Data Layer`에 비즈니스 로직이 존재하지 않습니다.
- 작은 사이즈의 프로젝트에 적합하지 않습니다.

### 안드로이드 권장 아키텍쳐
<img src="https://developer.android.com/static/topic/libraries/architecture/images/mad-arch-overview.png?hl=ko" width="40%" height="40%"/>

> 안드로이드 권장 아키텍쳐는 단방향 의존성을 다음과 같이 가집니다.
> Presentation(UI) -> Domain -> Data

#### 장단점
- `Domain Layer`을 선택적으로 두어 앱의 규모에 맞는 개발이 가능합니다.
- 작은 사이즈의 프로젝트에 적합합니다.
- 서버 API가 클라이언트에 친화적일 때 `Domain Layer`를 두지 않고 `Data Layer`, `UI Layer`로만 이루어진 비교적 간단한 구조에서 개발할 수 있습니다.

---

### 선택한 아키텍쳐 패턴과 이유

결과적으로 제가 선택한 아키텍쳐 패턴은 제목에 적혀있듯이 `Clean Architecture`입니다.

현재의 프로젝트 규모가 작은 편에 속하고 API 또한 현재 기준으로 딱히 큰 변환을 안거쳐도 될만큼 데이터가 클라이언트에 친화적으로 오기 때문에 `안드로이드 권장 아키텍쳐`가 알맞다고 판단하였습니다.

하지만 다음과 같은 이유들로 이번엔 `Clean Architecture`로 선정하였습니다.

- 현재 구조가 `Clean Architecture`와 매우 흡사합니다.
- DMC2가 토이프로젝트인만큼 제가 좀 더 연습해보고자 했던 `Clean Architecture`가 더 선호 되었습니다.