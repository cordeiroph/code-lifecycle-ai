# Java Skill

## Test Runner

```
mvn test
```

## BDD Framework

`Cucumber-JVM` — Gherkin scenarios run via JUnit 5 platform

## File Naming Conventions

| Artifact | Pattern |
|---|---|
| Unit test | `*Test.java` |
| Integration test | `*IT.java` |
| BDD feature file | `*.feature` |
| Step definitions | `*Steps.java` |

## Assertion Style

```java
// JUnit 5 + AssertJ
assertThat(actual).isEqualTo(expected);           // equality
assertThat(actual).isNotNull();
assertThat(list).containsExactly(a, b, c);
assertThatThrownBy(() -> fn()).isInstanceOf(IllegalArgumentException.class);
```

## Mocking

```java
// Mockito
@Mock
private MyDependency dep;

when(dep.method()).thenReturn(value);
verify(dep, times(1)).method();
doThrow(new RuntimeException()).when(dep).method();
```

## context7 Library IDs

| Library | context7 ID | Notes |
|---|---|---|
| Spring Boot | `/spring-projects/spring-boot` | Application framework, DI, REST |
| Spring Data JPA | `/spring-projects/spring-data-jpa` | Repository pattern, ORM |
| JUnit 5 | `/junit-team/junit5` | Test runner and assertions |
| Mockito | `/mockito/mockito` | Mocking framework |
| Cucumber-JVM | `/cucumber/cucumber-jvm` | BDD Gherkin support |
| AssertJ | `/assertj/assertj-core` | Fluent assertion library |
| Hibernate | `/hibernate/hibernate-orm` | ORM and database mapping |
