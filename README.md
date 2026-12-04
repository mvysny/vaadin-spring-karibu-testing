# Spring Security + Karibu Testing demo

This project demoes the possibility of testing a Spring Security-based app
with [Karibu Testing](https://github.com/mvysny/karibu-testing). See the
test java classes for more details.

Also see [Issue #47](https://github.com/mvysny/karibu-testing/issues/47)
for more details.

See the `AbstractAppTest.java` class and the rest of the test classes, to see how
exactly the app needs to be tested.

Demoes:

- A way to programmatically log in to your app, so that Karibu-Testing can navigate
  to your protected views. See the `AbstractAppTest` class for details.
- Demoes fake/test implementations for services. See the `AbstractAppTest.MyTestConfiguration`
  class for details.

[Live demo running on v-herd](https://vaadin-spring-karibu-testing.v-herd.app).

## Running the application

The project is a standard Maven project. To run it from the command line,
type `mvnw` (Windows), or `./mvnw` (Mac & Linux), then open
http://localhost:8080 in your browser.

You can also import the project to your IDE of choice as you would with any
Maven project. Read more on [how to import Vaadin projects to different 
IDEs](https://vaadin.com/docs/latest/flow/guide/step-by-step/importing) (Eclipse, IntelliJ IDEA, NetBeans, and VS Code).

## Deploying to Production

To create a production build, call `mvnw clean package -Pproduction` (Windows),
or `./mvnw clean package -Pproduction` (Mac & Linux).
This will build a JAR file with all the dependencies and front-end resources,
ready to be deployed. The file can be found in the `target` folder after the build completes.

Once the JAR file is built, you can run it using
`java -jar target/vaadin-spring-karibu-testing-1.0-SNAPSHOT.jar`

### Hosting at v-herd.app

[v-herd.app](https://mvysny.github.io/shepherd-traefik/user/) builds the pushed commit with
the Heroku Java buildpack, ignoring the `Dockerfile`. Three files drive it: `system.properties`
picks Java 21, `.env` adds `-Pproduction` to the `./mvnw` build, and `Procfile` runs the JAR.
The project runs with 400 MB of memory: the JVM gets a 320 MB heap.

## Project structure

- `MainLayout.java` in `src/main/java` contains the navigation setup (i.e., the
  side/top bar and the main menu). This setup uses
  [App Layout](https://vaadin.com/components/vaadin-app-layout).
- `views` package in `src/main/java` contains the server-side Java views of your application.
- `views` folder in `frontend/` contains the client-side JavaScript views of your application.
- `themes` folder in `frontend/` contains the custom CSS styles.

## Useful links

- Read the documentation at [vaadin.com/docs](https://vaadin.com/docs).
- Follow the tutorials at [vaadin.com/tutorials](https://vaadin.com/tutorials).
- Watch training videos and get certified at [vaadin.com/learn/training](https://vaadin.com/learn/training).
- Create new projects at [start.vaadin.com](https://start.vaadin.com/).
- Search UI components and their usage examples at [vaadin.com/components](https://vaadin.com/components).
- Discover Vaadin's set of CSS utility classes that enable building any UI without custom CSS in the [docs](https://vaadin.com/docs/latest/ds/foundation/utility-classes). 
- Find a collection of solutions to common use cases in [Vaadin Cookbook](https://cookbook.vaadin.com/).
- Find Add-ons at [vaadin.com/directory](https://vaadin.com/directory).
- Ask questions on [Stack Overflow](https://stackoverflow.com/questions/tagged/vaadin) or join our [Discord channel](https://discord.gg/MYFq5RTbBn).
- Report issues, create pull requests in [GitHub](https://github.com/vaadin/platform).
