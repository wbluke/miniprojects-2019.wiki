# Bean의 이름은 고유해야 한다

### 거두절미하고 결론부터 말하자면

스프링은 컴포넌트 탐색과정에서 발생하는 오버헤드를 감소시키기 위한 정책 중 하나로 Bean을 덮어쓰는 상황을 강제적으로 제한한다.

따라서 같은 이름의 bean을 등록하려고 하면 `BeanDefinitionOverrideException`을 발생시킨다.

만약 같은 이름으로 bean을 등록하게 되는 경우가 생긴다면 이름을 지어 주도록 하자!

---

### 방법

@Bean 애너테이션의 name 또는 value 애트리뷰트를 사용
`@Bean(value = "bean")`

name과 value의 차이
**name**: The name of this bean, or if several names, a primary bean name plus aliases.
**value**: Alias for name().

---

### 삽질의 경위 I: 문제 발생

1. 게시글 관련 테스트를 위해서 S3 라이브러리인 AmazonS3 빈을 테스트용으로 등록한 후

    ![2-724361a8-066e-4f59-9de9-8e96232a3c7c](https://user-images.githubusercontent.com/25656510/63653057-d5f8ea00-c7a2-11e9-957b-9fb3ed1a9ff3.png)

2. 테스트를 돌려보면,

    `java.lang.IllegalStateException: Failed to load ApplicationContext`라는 에러 메시지에 이어 다음과 같이 출력이 됨

    ![3-b2bc8183-73a3-432c-9d9e-024d2cd34370](https://user-images.githubusercontent.com/25656510/63653058-d6918080-c7a2-11e9-9270-3cdf40914df8.png)

    org.springframework.beans.factory.support.BeanDefinitionOverrideException: Invalid bean definition with name 'amazonS3' defined in class path resource [com/woowacourse/zzazanstagram/config/WebConfig.class]: blah blah.............

### 삽질의 경위 II: 상황 분석

1. 프로덕션 코드에서 이미 AmazonS3 bean을 등록해 놓았던 상황

    ![1-9a754d0c-15ca-4737-bd57-503a5b75b181](https://user-images.githubusercontent.com/25656510/63653056-d5f8ea00-c7a2-11e9-8441-7edf87df362f.png)

2. 프로덕션의 WebConfig 클래스에서 등록했던 `amazonS3` 빈과 테스트의 S3MockConfig에서 등록했던 `amazonS3` 빈이 충돌이 나서 `BeanDefinitionOverrideException`이 발생

        ├── ./main/java/.../config
        │                    └── ./WebConfig.java -> @Bean == amazonS3
        └── ./test/java/.../config
                             └── ./S3MockConfig.java -> @Bean == amazonS3

### 삽질의 경위 III: 문제 해결

1. @Bean 애너테이션의 `value` 애트리뷰트로 빈의 이름을 지정해 줌. (이 문제를 해결할 때에는 value로 했지만 '이름'을 지정한다는 개념이라면 `name` 애트리뷰트가 더 적합하지 않을까 싶어요. 하지만 둘 다 해 본 결과 별 차이 없는 것 같다고 아직은 그렇게 느끼고 있습니당)

    ![4-8d6afe7f-0b54-457e-aade-d2497257b2b5](https://user-images.githubusercontent.com/25656510/63653059-d6918080-c7a2-11e9-9a18-8a2363142335.png)

2. 문제 해결! 🐥

    ![5-87aa93ae-9e81-4a20-918a-a6ae3ba45e88](https://user-images.githubusercontent.com/25656510/63653060-d6918080-c7a2-11e9-8ed8-1f52b52e693c.png)
---
### 출처

- [https://java.ihoney.pe.kr/530](https://java.ihoney.pe.kr/530)
- [https://docs.spring.io/spring-framework/docs/current/javadoc-api/org/springframework/context/annotation/Bean.html](https://docs.spring.io/spring-framework/docs/current/javadoc-api/org/springframework/context/annotation/Bean.html)