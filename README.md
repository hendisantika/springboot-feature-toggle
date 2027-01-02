# Spring boot & Feature Toggles

[![Java CI with Gradle](https://github.com/hendisantika/springboot-feature-toggle/actions/workflows/gradle.yml/badge.svg)](https://github.com/hendisantika/springboot-feature-toggle/actions/workflows/gradle.yml)
![Java](https://img.shields.io/badge/Java-25-orange?logo=openjdk)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-4.2.1-brightgreen?logo=springboot)
![Gradle](https://img.shields.io/badge/Gradle-9.9.4-02303A?logo=gradle)
![Dependabot](https://img.shields.io/badge/Dependabot-enabled-blue?logo=dependabot)

Developing applications becomes harder as they grow. We know that. What we don’t know is what’s the best way to deal with it. Watching [Feature Branches and Toggles in a Post-GitHub World • Sam Newman](https://www.youtube.com/watch?v=lqRQYEHAtpk) inspired me to try and explore implementing feature toggles in a micro-services context. *This post has examples for Java with Spring Boot but should be useful for other stacks.*

## Considerations

Feature toggles have some requirements that we need to take into account when thinking about them:

* **difficulty**: one point to consider is the amount of code YOU need to write to make everything awesome
* **default state**: when my app first starts what state will the flags be in? will the features be default-disabled? default-enabled?
* **run-time configuration**: can I change the state of the flags once the app has started?
* **persistence**: what happens when my service restarts? do all the flags reset to their initial state? do they maintain any changes I’ve made?
* *(advanced)* **trigger**: are they enabled/disabled for everyone all the time? or just a subset of users? how do you pick which users / connections / requests / API calls get the feature and which don’t?
* **suitability**: is the solution suited to the problem at hand? (are you over-engineering this? )

## Single instance

Using a single service instance is a good entry level problem for trying out workflows based on feature flags.

**Attempt 1**. Feature flags can be as simple as having a constant global *Map<String, Boolean>* which you can update/check from anywhere in your code. Let’s review our checklist:

* **difficulty**: low
* **default** state: default state is hard-coded
* **run-time** configuration: not without some boilerplate
* **persistence**: no persistence
* **trigger**: no ability to categorize requests differentiate between them
* **suitability**: this solution is suitable for very small, short-lived projects
    
**Attempt 2**. To try and overcome some of the short-comings of the previous attempt we could have a repository that stores the state of the flags when they’re changed. Also have a few strategies that tell us if a flag should or should not be considered for a certain user. Getting back to our list:

* **difficulty**: high. there’s a lot of repository/service methods to implement. not hard in itself, but the code needs to be written, tested and maintained.
* **default** state: default state is hard-coded
* **run-time configuration**: not without some boilerplate
* **persistence**: if implemented adds to the overall complexity
* **trigger**: if implemented adds to the overall complexity
* **suitability**: I don’t think this solution is worth pursuing when considering alternatives
 
**Attempt 3**. What if I want to both have my cake (have persistence and triggers) and eat it (have a low implementation cost)? One solution is to use the [Togglz library](https://www.togglz.org/) . It’s simple to use and [easy to get started with](https://www.togglz.org/documentation/overview.html) . Quick glance at the checklist:

* **difficulty**: low
* **default** state: default state is hard-coded (cold start) or loaded from store (subsequent starts)
* **run-time configuration**: has a nice console that allows you to change all variables
* **persistence**: can be added if needed with minimal code. multiple storage back-ends are available
* **trigger**: has support
* **suitability**: suitable for projects of all sizes

## Tech Stack

| Component      | Version |
|----------------|---------|
| Java (JDK)     | 25      |
| Spring Boot    | 4.2.1   |
| Gradle Wrapper | 9.9.4   |
| Togglz         | 4.6.5   |
| Jedis (Redis)  | 8.1.0   |
| JUnit          | 5 (Jupiter) |

## Prerequisites

* JDK 25 (the Gradle toolchain is pinned to Java 25)
* Redis running on `localhost:6379` (needed at runtime to persist feature states)

Start Redis quickly with Docker:

```shell
docker run -d --name redis -p 6379:6379 redis:latest
```

## Configuration

`src/main/resources/application.properties`:

```properties
redisHost=localhost
redisPort=6379
togglzPrefix=testApp_togglz
togglz.console.secured=false
togglz.console.use-management-port=false
```

## Build, Test & Run

```shell
# build & run the tests
./gradlew clean build

# run the application
./gradlew bootRun
```

## Endpoints

| Endpoint                  | Description                                              |
|---------------------------|----------------------------------------------------------|
| `GET /debug/checkFeature`  | Shows whether `ENABLE_SECRET_FEATURE` is active          |
| `GET /debug/toggleFeature` | Flips the state of `ENABLE_SECRET_FEATURE` (stored in Redis) |
| `/togglz-console`          | Togglz web console to manage features at runtime         |

```shell
curl http://localhost:8080/debug/checkFeature
curl http://localhost:8080/debug/toggleFeature
```

## CI/CD & Dependency Management

* **GitHub Actions** (`.github/workflows/gradle.yml`) builds and tests the project on JDK 25 (Temurin) for every push and pull request to `master`, and submits the dependency graph for Dependabot alerts.
* **Dependabot** (`.github/dependabot.yml`):
  * Gradle dependencies are checked daily at 05:00 (Asia/Jakarta), grouped into `spring`, `togglz`, `redis` and `gradle-minor-patch`.
  * GitHub Actions are checked weekly (Monday) and grouped into a single PR.
  * PRs are labeled (`dependencies`, `java` / `github_actions`) and use conventional commit prefixes (`chore(deps)`, `ci(deps)`).
