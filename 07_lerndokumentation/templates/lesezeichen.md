# Lesezeichen & Ressourcen

> Sammle hier alle Links, Bücher und Tools, die dir in der Ausbildung wirklich
> geholfen haben. Kein Müll, keine Duplikate – nur das, was du tatsächlich
> verwendet hast und weiterempfehlen würdest.
>
> Format: `- [Titel](URL) — kurze Beschreibung wofür nützlich`
>
> Ergänze diese Liste laufend. Wenn du etwas Nützliches findest, füge es
> sofort hinzu, solange du noch weisst warum es nützlich war.

---

## Java & Spring

### Offizielle Dokumentation

- [Java SE 21 API Documentation](https://docs.oracle.com/en/java/docs/books/jls/) — Offizielle Java-Sprachspezifikation und API-Referenz (Pflicht-Lesezeichen)
- [Spring Framework Documentation](https://docs.spring.io/spring-framework/reference/) — Offizielle Spring-Referenz, sehr vollständig, gut als Nachschlagewerk
- [Spring Boot Reference Documentation](https://docs.spring.io/spring-boot/docs/current/reference/htmlsingle/) — Alles zu Spring Boot: Auto-Configuration, Properties, Starters
- [Spring Initializr](https://start.spring.io) — Neues Spring-Boot-Projekt in 30 Sekunden aufsetzen

### Tutorials & Guides

- [Baeldung](https://www.baeldung.com) — Die beste Java/Spring Tutorials-Seite überhaupt. Zu jedem Spring-Thema gibt es einen klaren, praxisnahen Artikel. Erste Anlaufstelle bei Fragen.
- [Baeldung – Spring Boot Tutorial](https://www.baeldung.com/spring-boot) — Einstiegspunkt für alle Spring-Boot-Themen auf Baeldung
- [Baeldung – Spring Data JPA](https://www.baeldung.com/the-persistence-layer-with-spring-data-jpa) — Sehr gute Einführung in Spring Data JPA mit praktischen Beispielen
- [Baeldung – REST with Spring](https://www.baeldung.com/rest-with-spring-series) — Komplette Serie zu REST APIs mit Spring, von Basic bis Security
- [Reflectoring.io](https://reflectoring.io) — Tiefgehende Artikel zu Spring Boot, Testing und Software-Architektur; besonders empfehlenswert für Testing-Themen
- [Java Guides](https://www.javaguides.net) — Übersichtliche Schritt-für-Schritt-Tutorials für Spring Boot REST APIs und JPA

### Java Grundlagen

- [Dev.java](https://dev.java) — Offizielle Java-Lernplattform von Oracle, gut strukturiert für Einsteiger und Fortgeschrittene
- [Java Code Geeks](https://www.javacodegeeks.com) — Praxisnahe Java-Artikel und Mini-Tutorials zu vielen Themen
- [OpenJDK](https://openjdk.org) — Quelltexte und technische Dokumente zur Java-Plattform (für Fortgeschrittene)

---

## Testing

- [JUnit 5 User Guide](https://junit.org/junit5/docs/current/user-guide/) — Offizielle JUnit 5 Dokumentation, sehr vollständig
- [Mockito Documentation](https://javadoc.io/doc/org.mockito/mockito-core/latest/org/mockito/Mockito.html) — Offizielle Mockito-Referenz mit vielen Beispielen
- [Baeldung – JUnit 5 Guide](https://www.baeldung.com/junit-5) — Praxisnahe Einführung in JUnit 5 mit `@BeforeEach`, `@ParameterizedTest` etc.
- [Baeldung – Mockito Series](https://www.baeldung.com/mockito-series) — Alles zu Mockito: `@Mock`, `@InjectMocks`, `verify()`, `ArgumentCaptor`
- [Baeldung – Spring Boot Test](https://www.baeldung.com/spring-boot-testing) — Integration Tests mit `@SpringBootTest` und Sliced Tests (`@WebMvcTest`, `@DataJpaTest`)
- [Testing Spring Boot Applications](https://reflectoring.io/unit-testing-spring-boot/) — Sehr guter Artikel über Testing-Strategie (Unit vs. Integration vs. E2E) in Spring
- [AssertJ Documentation](https://assertj.github.io/doc/) — Fluent Assertions – viel lesbarer als plain JUnit-Asserts, sehr empfehlenswert
- [WireMock Documentation](https://wiremock.org/docs/) — HTTP-Mocking für Integration Tests mit externen APIs

---

## Git & GitHub

- [Pro Git Book](https://git-scm.com/book/en/v2) — Das vollständigste kostenlose Buch über Git. Kapitel 1–3 sind Pflicht.
- [GitHub Docs](https://docs.github.com) — Offizielle GitHub-Dokumentation: Actions, Pull Requests, Branching, Permissions
- [Conventional Commits](https://www.conventionalcommits.org) — Standard für Commit-Messages: `feat:`, `fix:`, `docs:`, `chore:` etc. Wir verwenden diesen Standard.
- [Oh Shit, Git!](https://ohshitgit.com) — Kurze, humorvolle Anleitungen für typische Git-Pannen. Sehr praktisch wenn etwas schiefläuft.
- [Learn Git Branching](https://learngitbranching.js.org) — Interaktives, visuelles Git-Tutorial im Browser – ideal um Branching und Rebasing zu verstehen
- [Git Cheat Sheet (GitHub)](https://education.github.com/git-cheat-sheet-education.pdf) — Übersichtliches PDF mit den wichtigsten Git-Befehlen
- [Atlassian Git Tutorials](https://www.atlassian.com/git/tutorials) — Sehr gut erklärte Tutorials zu Workflows, Branching, Merging und Rebasing
- [Semantic Versioning](https://semver.org) — Wie Versionsnummern (MAJOR.MINOR.PATCH) richtig verwendet werden

---

## CI/CD & DevOps

- [GitHub Actions Documentation](https://docs.github.com/en/actions) — Offizielle Doku zu GitHub Actions: Workflows, Jobs, Steps, Secrets, Environments
- [GitHub Actions – Starter Workflows](https://github.com/actions/starter-workflows) — Fertige Workflow-Templates für Maven, Docker, Kubernetes und mehr
- [GitHub Actions Marketplace](https://github.com/marketplace?type=actions) — Community-Actions für häufige CI-Aufgaben (Docker Build, Deploy, Notifications)
- [Baeldung – GitHub Actions with Maven](https://www.baeldung.com/github-actions-spring-boot) — Praxisbeispiel: Spring Boot bauen und testen mit GitHub Actions
- [12factor.net](https://12factor.net) — Die 12 Prinzipien für moderne, deploybare Anwendungen (Pflichtlektüre für DevOps-Verständnis)
- [OWASP Top 10](https://owasp.org/www-project-top-ten/) — Die 10 häufigsten Sicherheitslücken in Webanwendungen – Grundlagenwissen

---

## Angular & TypeScript

- [Angular Documentation](https://angular.dev) — Offizielle Angular-Dokumentation (neu gestaltet ab v17, sehr gut)
- [TypeScript Handbook](https://www.typescriptlang.org/docs/handbook/intro.html) — Offizielle TypeScript-Einführung: Typen, Interfaces, Generics, Module
- [TypeScript Playground](https://www.typescriptlang.org/play) — TypeScript direkt im Browser ausprobieren ohne Setup
- [Angular University Blog](https://blog.angular-university.io) — Tiefgehende Angular-Artikel zu RxJS, NgRx, Signals und Testing
- [RxJS Documentation](https://rxjs.dev/guide/overview) — Offizielle RxJS-Docs, inklusive interaktiver Marble-Diagramme für Operatoren
- [RxJS Marbles](https://rxmarbles.com) — Visuelle, interaktive Darstellung von RxJS-Operatoren – sehr hilfreich zum Verstehen
- [Angular Material](https://material.angular.io) — Offizielle UI-Komponentenbibliothek für Angular mit vollständiger Doku und Beispielen
- [JSON Placeholder](https://jsonplaceholder.typicode.com) — Kostenlose Fake-REST-API zum Testen von HTTP-Calls in Angular

---

## Kubernetes & Docker

- [Docker Documentation](https://docs.docker.com) — Offizielle Docker-Dokumentation: Dockerfile-Referenz, Compose, Networking
- [Docker Hub](https://hub.docker.com) — Öffentliches Docker-Image-Registry: offizielle Images für Java, PostgreSQL, nginx etc.
- [Play with Docker](https://labs.play-with-docker.com) — Docker im Browser ausprobieren ohne lokale Installation (kostenlos)
- [Kubernetes Documentation](https://kubernetes.io/docs/home/) — Offizielle Kubernetes-Doku: Konzepte, Tutorials, API-Referenz
- [Kubernetes – Concepts](https://kubernetes.io/docs/concepts/) — Einstieg in K8s: Pods, Services, Deployments, ConfigMaps, Secrets
- [Play with Kubernetes](https://labs.play-with-k8s.com) — Kubernetes im Browser testen (kostenlos, von Docker)
- [Helm Documentation](https://helm.sh/docs/) — Kubernetes-Paketmanager, den wir für Deployments verwenden
- [Lens – Kubernetes IDE](https://k8slens.dev) — Grafisches Tool zur Verwaltung und Beobachtung von Kubernetes-Clustern
- [Baeldung – Dockerizing Spring Boot](https://www.baeldung.com/dockerizing-spring-boot-application) — Schritt-für-Schritt: Spring Boot in Docker verpacken

---

## Bücher & Kurse

> Diese Bücher sind keine Pflicht, aber sehr empfehlenswert. Du musst sie nicht
> von vorne bis hinten lesen – oft reicht es, ein Kapitel zu lesen wenn du an
> einem bestimmten Thema arbeitest.

### Bücher

- [Clean Code – Robert C. Martin](https://www.oreilly.com/library/view/clean-code-a/9780136083238/) — DAS Standardwerk über sauberes Code schreiben: Benennung, Funktionen, Kommentare, Tests. Kapitel 1–4 unbedingt lesen.
- [Effective Java – Joshua Bloch](https://www.oreilly.com/library/view/effective-java-3rd/9780134686097/) — 90 konkrete Empfehlungen wie man Java richtig und idiomatisch schreibt. Nicht am Stück lesen, sondern nachschlagen.
- [The Pragmatic Programmer – Hunt & Thomas](https://pragprog.com/titles/tpp20/the-pragmatic-programmer-20th-anniversary-edition/) — Zeitloses Buch über die Einstellung und Denkweise von guten Entwicklern. Sehr gut lesbar.
- [Spring Boot in Action – Craig Walls](https://www.manning.com/books/spring-boot-in-action) — Praxisnahe Einführung in Spring Boot, gut als Begleitbuch zu den Projekten.
- [Learning Domain-Driven Design – Vlad Khononov](https://www.oreilly.com/library/view/learning-domain-driven-design/9781098100124/) — Für später (Lehrjahr 2): wie man Software-Architektur um fachliche Domänen herum aufbaut.

### Online-Kurse

- [Spring Academy](https://spring.academy) — Offizielle Spring-Lernplattform mit kostenlosen Kursen direkt von VMware/Broadcom, sehr empfehlenswert
- [JetBrains Academy – Java](https://hyperskill.org/tracks/1) — Interaktive Java-Lernpfade mit Projekten direkt in der IntelliJ-IDE
- [freeCodeCamp – Java](https://www.freecodecamp.org/news/learn-java-free-java-courses-for-beginners/) — Kuratierte Liste kostenloser Java-Kurse für Einsteiger

---

## Nützliche Tools

- [IntelliJ IDEA](https://www.jetbrains.com/idea/) — Unsere primäre Java-IDE. Shortcuts lernen lohnt sich enorm. Tipp: `Strg+Shift+A` öffnet die Action-Suche.
- [Postman](https://www.postman.com) — REST-APIs testen und dokumentieren. Sehr nützlich während der Projektarbeit.
- [Insomnia](https://insomnia.rest) — Alternative zu Postman, leichtgewichtiger, gut für schnelle API-Tests
- [DBeaver](https://dbeaver.io) — Universeller Datenbank-Client für PostgreSQL, H2, MySQL und andere. Kostenfrei.
- [TablePlus](https://tableplus.com) — Eleganter Datenbank-Client (kostenlose Version reicht für Ausbildungszwecke)
- [HTTPie](https://httpie.io) — Kommandzzeilen-HTTP-Client, lesbarer als curl für schnelle API-Tests
- [Regex101](https://regex101.com) — Reguläre Ausdrücke testen und debuggen mit Erklärungen in Echtzeit
- [JSON Formatter](https://jsonformatter.curiousconcept.com) — JSON formatieren, validieren und analysieren
- [Excalidraw](https://excalidraw.com) — Schnelle, handgezeichnet wirkende Diagramme für Architekturskizzen und Erklärungen
- [draw.io / diagrams.net](https://app.diagrams.net) — Professionelle Diagramme: UML, Flussdiagramme, Architekturdiagramme, kostenlos
- [DevDocs](https://devdocs.io) — Offline-fähige Aggregation vieler Dokumentationen in einer einzigen Oberfläche
- [tldr Pages](https://tldr.sh) — Kurzfassungen von man-Pages für häufige Kommandozeilenbefehle (curl, git, docker etc.)
- [Carbon](https://carbon.now.sh) — Code-Snippets als schöne Bilder exportieren (nützlich für Präsentationen)

---

*Zuletzt aktualisiert: *(Datum eintragen)*  | Allianz Technology SE – Ausbildung Software Engineering*
