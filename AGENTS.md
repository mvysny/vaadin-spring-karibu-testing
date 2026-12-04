# Spring Security + Karibu Testing demo

## What this is

This project demoes the possibility of testing a Spring Security-based app
with [Karibu Testing](https://github.com/mvysny/karibu-testing). See the
test java classes for more details.

## Promises

- **A demo to copy from.** The tests are the deliverable: each shows one technique plainly enough to lift into another project.
- **Real Spring, real security.** Tests boot the real Spring context and pass through the real `SecurityConfiguration` and Vaadin's view access checks; only the login step and services are faked.
- **A starter-sized app.** The app under test is just enough Vaadin and Spring Security to give the tests something to test.

## Design docs

| File | Owns | Loaded |
|---|---|---|
| `README.md` | the pitch, what the demo shows, how to run and deploy | — |
| `AGENTS.md` (this) | promises, invariants, the module map, conventions, commands | every turn |
| doc comments | what one symbol does and why it is shaped so | at the symbol |

Every fact lives in exactly one of these; the others link to it.

## Invariants

- **A test login sets both Spring's `SecurityContext` and the `FakeRequest`'s principal and roles.** Vaadin's view access check reads the request while `SecurityService` reads the context; set only one and the two disagree about who is logged in.
- **Every route and every layout declares its access: `@AnonymousAllowed`, `@PermitAll` or `@RolesAllowed`.** Vaadin denies a route without one to everyone, and every view inside a layout without one.
- **A static resource needs a `permitAll()` in `SecurityConfiguration`.** Vaadin's configurer denies every URL it isn't told about, and Karibu tests never pass the HTTP filter chain, so only a browser shows the 403.
- **Views live under `com.example.application`.** `AbstractAppTest` discovers routes only there, so a view elsewhere is invisible to the tests.
- **Tests pass in both dev and production mode.** `./mvnw test` runs them in dev mode, CI and the `Dockerfile` with `-Pproduction`, where Vaadin's access-denied exceptions carry no message.

## Module map

- `com.example.application` — `Application`, the Spring Boot entry point and app shell (theme `myapp`, plus the Lumo utility classes the drawer is laid out with).
- `…security` — the `VaadinSecurityConfigurer` filter chain with the login view and two in-memory users; `SecurityService`, static helpers over the `SecurityContext`.
- `…views` — `MainLayout` (drawer menu filtered by access) and one package per view: `helloworld`, `about`, `login`.
- `src/test/java` — mirrors the main packages: `AbstractAppTest`, one test class per view, test-only fake services beside the view they fake.
- `src/main/frontend/themes/myapp` — the theme's CSS.

## Conventions

- **Vaadin Flow on Spring Boot, with Spring Security through `VaadinSecurityConfigurer`; Java 21, Maven wrapper.**
- **Tests: Karibu-Testing on a real `@SpringBootTest` context, no browser.** Every UI test extends `AbstractAppTest` and logs in with its `login(user, pass, roles)`; Java lookups go through `LocatorJ` (`_get`, `_click`, `_setValue`, `_assertOne`).
- **A fake service is a test-source subclass of the real one, bound as a `@Primary` bean in `AbstractAppTest.MyTestConfiguration`.**

## Commands

- `./mvnw` — runs the app (default goal `spring-boot:run`) on http://localhost:8080, `PORT` overrides; a debugger attaches on port 5005.
- `./mvnw test` — all tests, in dev mode.
- `./mvnw test -Dtest='HelloWorldViewTest#sayHelloWithMockBean'` — one test; `-Dtest=HelloWorldViewTest` for one class.
- `./mvnw clean package -Pproduction` — the production jar, `target/vaadin-spring-karibu-testing-1.0-SNAPSHOT.jar`.
- `./mvnw -C -B -e -V clean install -Pproduction` — what CI runs on push and pull request (`.github/workflows/maven.yml`, Temurin 21).
- `design/verify_design_tripwires.sh` — checks this doc layer; CI runs it in a job of its own.
- `Dockerfile` — builds and tests with `-Pproduction` inside the image; its header has the build and run commands.
- `Procfile`, `system.properties`, `.env` — the v-herd.app build (Heroku Java buildpack through `./mvnw`, `-Pproduction`, tests skipped) and run; v-herd.app never reads the `Dockerfile`.

## Skills this project follows

- **Karibu-Testing:** browserless Vaadin tests — the `MockVaadin` lifecycle, lookups, notifications, which `karibu-testing-*` artifact fits which Vaadin version; the `karibu-testing` skill.
- **Component-oriented:** views are self-sufficient components that reach their services directly, no MVP layers; the `cop` skill has the rules.

## Maintenance of this file

Loaded every turn; cap 34 KB. Over it, in this order:
delete what has no home — status, history, class lists, what the code already says; trim
each line to its fact plus one clause and send the explanation home — why →
`design/decisions.md`, how across symbols → `design/architecture.md`, how in one symbol →
its doc comment, what upstream does → `design/research.md`; only then a module's own
`AGENTS.md`, peripheral modules first, never the core. Never paraphrase a lazy entry into a
line here. `design/verify_design_tripwires.sh` checks the cap and the cites.
