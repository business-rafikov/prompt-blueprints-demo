# Spring Boot

The rules in `coding/kotlin` apply too. **MUST:** follow the [documentation](https://docs.spring.io/spring-boot/), above all *Structuring Your Code*.

- Injection through the constructor, settings with `@ConfigurationProperties`.
- Spring Security with everything forbidden by default; open addresses are the named exception. Endpoints of Actuator are not reachable from outside, except the health check.
- Controllers return classes of their own, never entities of the database.
- With Kotlin: the compiler plugins `kotlin-spring` and `kotlin-jpa`; entities of JPA are no `data class`.
- Transactions in services, not in controllers. Hibernate: `coding/libs/kotlin`.
