## 1️⃣ 전략 패턴 적용을 통한 개방-폐쇄 원칙(Open-Closed Principle, OCP) 준수

![](https://github.com/user-attachments/assets/7ac1430a-f46e-4f78-b8a6-ad06fa2d8b21)


`OperatorSearchUseCase`를 공통 인터페이스로 정의하고,
`OrSearchUseCase`, `NotSearchUseCase` 등 연산자에 따른 검색 동작을 각각의 구현체로 분리하여
**전략 패턴(Strategy Pattern)** 을 적용했습니다.

이를 통해 검색 서비스가 OCP 원칙을 준수하여,

* 새로운 연산자(예: `AND`, `XOR` 등)를 추가할 때, 기존 구현이나 흐름(`SearchService`)을 **수정하지 않고**,
  `OperatorSearchUseCase`의 새로운 구현체만 **추가하면 즉시 적용**할 수 있습니다.
* 연산자 이름 기반으로 전략 구현체를 주입(`@Service("OR")`, `@Service("NOT")`)받는 방식은
  **전략 선택 로직의 변경 없이도** 새로운 기능을 유연하게 연결할 수 있도록 만들었습니다. 

결과적으로, 기능 확장 시 코드의 **변경 범위를 최소화**하고 기존 기능에 대한 **안정성을 유지**한 채 새로운 요구사항에 대응할 수 있는 구조를 갖추게 됐습니다.
 
## 2️⃣ 유스케이스 분리를 통한 단일 책임 원칙 (Single Responsibility Principle, SRP) 준수

`SearchService` 하나에 모든 도서 관련 기능을 포함시키는 대신,
`KeywordSearchUseCase`(키워드 기반 단순 검색), `OperatorSearchUseCase`(연산자 기반 복합 검색) 등과 같이 유스케이스 단위의 서비스로 구성했습니다.

이를 통해 각 유스케이스가 SRP를 따르도록 설계해,

* 수정 대상 클래스가 바로 드러나 **변경 범위를 명확히** 할 수 있도록 했습니다.
* 특정 기능 수정 시 의도치 않게 다른 기능에 미치는 영향을 줄여 **변경 영향을 최소화**했습니다.
* 각 유스케이스가 독립적으로 테스트 가능하도록 **테스트 용이성**을 높였습니다.

이후 `SearchService`는 여러 유스케이스(`KeywordSearchUsecase`, `UpdatePopularKeywordUseCase`)를 **하나의 흐름으로 조합하거나 통합 처리**할 수 있는 역할로 변경했습니다.
이를 통해 `SearchService`는 단순히 유스케이스를 호출하는 **조립자(Orchestrator)** 역할에 집중하게 되었고,

비즈니스 요구사항에 따라 여러 유스케이스를 유연하게 연결하되,
각 유스케이스는 여전히 독립적으로 유지되어 결합도는 낮추고 재사용성을 높일 수 있었습니다.

## 3️⃣ 의존성 역전 원칙 (Dependency Inversion Principle, DIP) 적용을 통한 외부 계층의 의존성 최소화

![](https://github.com/user-attachments/assets/93fae7f9-f148-4e9f-931b-b240c32c74de)


의존성을 역전시켜 상위 수준의 정책이 하위 수준의 구현으로부터 독립성을 유지하도록 보장하고, 이를 통해 **기술적 세부사항의 변경이나 구현 방식에 영향을 받지 않고, 도메인이 오롯이 핵심 비즈니스 문제에만 집중할 수
있는 구조**를 만들었습니다.

위와 같이 서비스 계층(`BookService`)과 데이터 접근 계층(`BookRepository`) 사이에 추상화된 인터페이스(`BookPersistencePort`)를 정의하고, 양쪽 계층 모두 해당 추상화에 의존하도록 설계했습니다.

여기서 추상화된 인터페이스를 구현하는 구현체를 어댑터(`BookPersistenceAdapter`)라 부릅니다. 어댑터는 포트가 정의한 기능만 준수하면 언제든 갈아 끼울 수 있는 부품처럼 동작하기 때문에, 데이터 접근 기술이 변경되더라도
내부의 비즈니스 로직은 전혀 영향을 받지 않게 됩니다.


## 4️⃣ 포트 인터페이스 분리를 통한 인터페이스 분리 원칙 (Interface Segregation Principle, ISP) 준수

![](https://github.com/user-attachments/assets/f998cc3a-32c7-454a-b580-7e55d5e59f52)

`PopularKeywordPort` 하나에 모든 데이터 접근 기능을 정의하는 대신,
`LoadPopularKeywordPort`,`UpdatePopularKeywordPort` 와 같은 세부 포트 인터페이스로 분리했습니다.

이를 통해,

* 서비스는 **자신이 필요한 메서드만 알면 되어, 불필요한 의존성을 가지지 않도록** 했습니다.
* 포트 이름이 **역할을 명확히 드러내 책임 범위를 분명히** 했습니다.
* 테스트 시 어떤 메서드를 **모킹할지 쉽게 판단할 수 있도록 해 테스트 작성이 용이해졌습니다**.


