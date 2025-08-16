사용자의 검색 요청 처리 시간을 측정하고 이를 메타데이터로 반환해야 하는 상황에서, 서비스 로직 안에 직접 시간 측정 코드를 넣으면 핵심 기능과 관심사가 뒤섞이는 문제가 발생합니다.  
이를 해결하기 위해 AOP(Aspect-Oriented Programming)를 활용해 검색 요청의 수행 시간을 측정하고 메타데이터 기록을 서비스 로직과 깔끔하게 분리한 사례를 공유하겠습니다.


### 1. AOP 적용 전

AOP를 적용하기 전에는 검색 서비스의 메서드에서 직접 수행 시간을 측정했습니다.

```java
public SearchResponse searchBooksByKeyword(String keyword, Pageable pageable) {
    long start = System.currentTimeMillis();

    BookPageResponse bookPageResponse = keywordSearchUseCase.execute(keyword, pageable);
    updatePopularKeywordUseCase.execute(keyword);

    long executionTime = System.currentTimeMillis() - start;

    return SearchResponse.of(
        keyword,
        bookPageResponse.pageInfo(),
        bookPageResponse.books(),
        SearchMetaData.of(executionTime, SearchOperator.NONE)
    );
}
```
기존 방식의 문제점은 몇 가지로 요약할 수 있습니다.  
* **관심사의 혼합:** 검색 수행과 시간 측정, 메타데이터 기록이 한 메서드 안에 함께 존재하기 때문에 코드의 가독성이 떨어지고 이해하기 어려워집니다.  
* **중복 코드 발생:** 여러 검색 메서드에서 동일한 방식으로 수행 시간을 측정해야 하므로 코드 중복이 생기고 유지보수가 복잡해집니다.  
* **유지보수성 저하:** 수행 시간 측정 방식이나 로깅 방식을 변경해야 할 경우, 관련된 모든 메서드를 일일이 수정해야 하기 때문에 작업 효율이 떨어집니다.



### 2. AOP 적용 후

이 문제를 해결하기 위해 검색 서비스의 수행 시간 측정을 별도로 처리하는 관심사 모듈을 만들었습니다.

```java
@Slf4j
@Aspect
@Component
@RequiredArgsConstructor
public class SearchExecutionTimeAspect {

    @Around("execution(* org.example.booksearchservice.search.application.service.SearchService.*(..))")
    public Object recordExecutionTime(ProceedingJoinPoint joinPoint) throws Throwable {
        // 메서드 시작 전 로그
        log.info("[SearchExecution] {} started", joinPoint.getSignature());

        long start = System.currentTimeMillis();
        Object result = joinPoint.proceed();
        long executionTime = System.currentTimeMillis() - start;

        // 메서드 종료 후 로그
        log.info("[SearchExecution] {} finished in {} ms", joinPoint.getSignature(), executionTime);

        // 수행 시간 메타데이터 포함
        if (result instanceof SearchResponse response) {
            return SearchResponse.of(
                response.searchQuery(),
                response.pageInfo(),
                response.books(),
                SearchMetaData.of(executionTime, response.searchMetaData().strategy())
            );
        }

        return result;
    }
}
```


적용 후에는 서비스 메서드에서 수행 시간 측정과 메타데이터 처리를 제거하고, 검색 처리와 결과 반환에만 집중합니다. 

```java
public SearchResponse searchBooksByKeyword(String keyword, Pageable pageable) {
    BookPageResponse bookPageResponse = keywordSearchUseCase.execute(keyword, pageable);
    updatePopularKeywordUseCase.execute(keyword);

    return SearchResponse.of(
        keyword,
        bookPageResponse.pageInfo(),
        bookPageResponse.books(),
        SearchMetaData.ofDefaultExecutionTime(SearchOperator.NONE)
    );
}
```

* `System.currentTimeMillis()`로 시간을 측정하는 코드가 제거되었습니다.
* 수행 시간 측정은 `SearchExecutionTimeAspect`가 처리합니다.
* 서비스 메서드는 핵심 로직인 검색 수행과 결과 반환에만 집중하게 되어 코드가 간결하고 유지보수가 쉬워집니다.

검색 요청 후 로그를 확인하면, AOP가 메서드 실행 전후에 자동으로 기록한 로그를 통해 수행 시간을 쉽게 확인할 수 있습니다.

```
2025-08-16T14:55:51.550Z  INFO 1 --- [nio-8080-exec-1] o.e.b.s.a.aop.SearchExecutionTimeAspect  : [SearchExecution] searchBooksByKeyword started
2025-08-16T14:55:51.559Z  INFO 1 --- [nio-8080-exec-1] o.e.b.s.a.usecase.KeywordSearchUseCase   : Executing keyword search for keyword: java
2025-08-16T14:55:51.638Z  INFO 1 --- [nio-8080-exec-1] o.e.b.s.a.aop.SearchExecutionTimeAspect  : [SearchExecution] searchBooksByKeyword finished in 87 ms
```

* 첫 번째 로그: 메서드 시작
* 두 번째 로그: 실제 검색 수행 중 (핵심 로직)
* 세 번째 로그: 메서드 종료 및 수행 시간



이처럼 AOP를 활용하면 서비스 로직은 핵심 기능에만 집중할 수 있고, 수행 시간 측정을 별도의 모듈에서 자동으로 처리되어 코드의 가독성과 유지보수성이 크게 향상됩니다.


