# Skills-Matrix – Softwareentwicklungsphase
## Applikationsentwickler (EFZ) – Allianz Tech

> Diese Matrix zeigt den erwarteten Kompetenzstand des Lernenden am Ende jedes zweiten Quartals der Softwareentwicklungsphase (Q2, Q4, Q6, Q8). Die Stufen sind kumulativ – eine höhere Stufe schliesst alle niedrigeren ein.

---

## Stufendefinitionen

| Stufe | Bezeichnung | Beschreibung |
|-------|-------------|--------------|
| **0** | Keine Kenntnisse | Thema ist unbekannt oder noch nicht behandelt worden. |
| **1** | Grundkenntnisse | Kennt die Konzepte theoretisch. Kann einfache Aufgaben mit direkter Anleitung (Mentor, Doku) lösen. Braucht viel Unterstützung. |
| **2** | Praktische Kenntnisse | Kann typische Aufgaben in diesem Bereich selbstständig lösen. Schlägt unbekannte Details eigenständig nach. Braucht gelegentlich Rückmeldung. |
| **3** | Fortgeschritten | Löst auch komplexere Aufgaben sicher und effizient. Erkennt Stolperstellen und Anti-Patterns. Kann Teamkollegen bei diesem Thema unterstützen und Fragen beantworten. |
| **4** | Expert | Tiefes, konzeptionelles Verständnis. Kann Architektur- und Designentscheidungen treffen, Code Reviews in diesem Bereich durchführen und das Team aktiv voranbringen. |

---

## Erwartete Entwicklung nach Quartal

### 1. Java Core

**Bereich:** Syntax, Datentypen, Kontrollstrukturen, Collections, Exceptions, Generics, Streams, Lambdas, Java 21 Features (Records, Pattern Matching, Virtual Threads Grundlagen)

| Zeitpunkt | Erwartete Stufe | Konkrete Kompetenz |
|-----------|----------------|---------------------|
| Ende Q2 | **2** | Schreibt eigenständig Java-Programme mit korrekter Syntax. Nutzt Collections (List, Map, Set) und behandelt Exceptions sinnvoll. Versteht Generics und kann einfache Lambdas schreiben. |
| Ende Q4 | **3** | Nutzt Streams, Optional und funktionale Konstrukte sicher. Schreibt lesbaren, idiomatischen Java-Code. Kennt Java 21 Records und Pattern Matching. Erkennt typische Anti-Patterns. |
| Ende Q6 | **3** | Solides Fundament. Schreibt performanten und wartbaren Code. Kennt Concurrency-Grundlagen. |
| Ende Q8 | **4** | Kann Java-Code anderer reviewen und fundiert kommentieren. Erklärt Entscheidungen (z.B. warum Stream vs. for-loop) überzeugend. Kennt JVM-Grundlagen (Garbage Collection, Classloading) auf konzeptioneller Ebene. |

---

### 2. Objektorientierte Programmierung (OOP)

**Bereich:** Klassen, Interfaces, Vererbung, Polymorphismus, Kapselung, Abstraktion, SOLID-Prinzipien

| Zeitpunkt | Erwartete Stufe | Konkrete Kompetenz |
|-----------|----------------|---------------------|
| Ende Q2 | **2** | Entwirft einfache Klassenhierarchien. Wendet Vererbung und Interfaces korrekt an. Versteht den Unterschied zwischen is-a und has-a. |
| Ende Q4 | **3** | Kennt und wendet die SOLID-Prinzipien bewusst an. Erkennt OOP-Verstösse im Code Review. Bevorzugt Komposition gegenüber Vererbung wo sinnvoll. |
| Ende Q6 | **3** | Entwirft kohärente, erweiterbare Klassenstrukturen. Kann Refactorings vorschlagen und begründen. |
| Ende Q8 | **4** | Beurteilt Designentscheidungen kritisch. Erklärt Trade-offs in Klassendesigns. Führt OOP-Reviews eigenständig durch. |

---

### 3. Design Patterns

**Bereich:** GoF-Patterns (Creational, Structural, Behavioral), Einsatzszenarien, Anti-Patterns

| Zeitpunkt | Erwartete Stufe | Konkrete Kompetenz |
|-----------|----------------|---------------------|
| Ende Q2 | **1** | Kennt den Begriff „Design Pattern" und kann 2–3 gängige Patterns (z.B. Singleton, Factory) benennen und grob beschreiben. |
| Ende Q4 | **2** | Erkennt gängige Patterns im bestehenden Code. Kann Strategy, Factory, Builder und Observer in eigenen Mini-Projekten einsetzen. |
| Ende Q6 | **3** | Wählt Patterns situationsgerecht aus. Kennt mindestens 8–10 Patterns und deren Einsatzkontext. Erkennt Pattern-Missbrauch. |
| Ende Q8 | **3–4** | Erklärt Patterns im Code Review. Kennt Patterns die im Spring-Framework eingesetzt werden (Template Method, Proxy, Observer). |

---

### 4. Maven

**Bereich:** POM-Struktur, Dependency Management, Lifecycles, Plugins, Multi-Module-Projekte, Repositories

| Zeitpunkt | Erwartete Stufe | Konkrete Kompetenz |
|-----------|----------------|---------------------|
| Ende Q2 | **2** | Erstellt und pflegt ein `pom.xml` eigenständig. Versteht Dependency-Scope (compile, test, provided). Führt Maven-Lifecycles aus (clean, compile, test, package). |
| Ende Q4 | **3** | Konfiguriert Maven-Plugins (Surefire, Compiler, Shade). Versteht Dependency-Konflikte und kann sie mit `dependency:tree` analysieren. Kennt den Unterschied zwischen SNAPSHOT- und Release-Versionen. |
| Ende Q6 | **3** | Arbeitet mit Multi-Module-Projekten. Konfiguriert JFrog Artifactory als Remote-Repository in Maven-Settings. |
| Ende Q8 | **4** | Kann Maven-Konfigurationen reviewen und optimieren. Erklärt Versionierungsstrategien (SemVer) und deren Umsetzung in Maven. |

---

### 5. Git / GitHub Enterprise

**Bereich:** Grundbefehle, Branching-Strategien, Pull Requests, Merge/Rebase, Konflikte, GitHub Actions Grundlagen, Branch Protection

| Zeitpunkt | Erwartete Stufe | Konkrete Kompetenz |
|-----------|----------------|---------------------|
| Ende Q2 | **2** | Nutzt Git täglich: clone, add, commit, push, pull, branch, merge. Erstellt Pull Requests mit verständlichen Beschreibungen. Löst einfache Merge-Konflikte selbstständig. |
| Ende Q4 | **3** | Versteht und wendet Git-Flow oder Trunk-Based Development an. Nutzt `rebase`, `cherry-pick` und `git log`-Optionen gezielt. Kennt Branch-Protection-Regeln in GitHub Enterprise. |
| Ende Q6 | **3** | Führt eigenständig Code Reviews in GitHub durch. Schreibt präzise, konstruktive Review-Kommentare. Kennt GitHub Enterprise-spezifische Features (CODEOWNERS, required reviews). |
| Ende Q8 | **4** | Kann Branching-Strategien für das Team vorschlagen. Versteht das Zusammenspiel von GitHub Enterprise und Jenkins-Webhooks. |

---

### 6. Unit Testing (JUnit 5 / Mockito)

**Bereich:** Testpyramide, JUnit 5 Annotations, Assertions (AssertJ), Mockito Mocking/Stubbing, Test Coverage, TDD-Grundlagen, Integrationstests

| Zeitpunkt | Erwartete Stufe | Konkrete Kompetenz |
|-----------|----------------|---------------------|
| Ende Q2 | **2** | Schreibt eigenständige Unit Tests mit JUnit 5. Nutzt grundlegende Assertions. Versteht das Arrange-Act-Assert-Muster. |
| Ende Q4 | **3** | Mockt Dependencies mit Mockito (mock, when, verify). Schreibt Tests für Grenzfälle und Fehlerfälle. Kennt und interpretiert Code-Coverage-Berichte. |
| Ende Q6 | **3** | Schreibt Tests nach TDD-Ansatz für neue Features. Unterscheidet Unit-, Integrations- und End-to-End-Tests bewusst. Kennt `@SpringBootTest` für Integrationstests. |
| Ende Q8 | **4** | Bewertet Testqualität in Code Reviews. Erkennt untestbaren Code und kann Refactoring zur Testbarkeit vorschlagen. Kennt Konzepte wie Test Doubles, Contract Testing. |

---

### 7. Spring Boot

**Bereich:** Auto-Configuration, Dependency Injection, Spring Context, Spring Data JPA, Spring Security Grundlagen, Konfiguration (application.yml/properties), Profiles, Actuator

| Zeitpunkt | Erwartete Stufe | Konkrete Kompetenz |
|-----------|----------------|---------------------|
| Ende Q2 | **0** | Noch nicht behandelt. |
| Ende Q4 | **2** | Erstellt eigenständig eine Spring Boot Applikation. Versteht Dependency Injection (`@Component`, `@Service`, `@Repository`, `@Autowired`). Kennt Spring-Profiles und externalisierten Konfiguration. |
| Ende Q6 | **3** | Konfiguriert Spring Data JPA mit Entities, Repositories und Transaktionen. Setzt Spring Security für einfache Authentifizierung ein. Nutzt Spring Boot Actuator für Monitoring-Endpoints. |
| Ende Q8 | **4** | Kann Spring-Boot-Applikationen designen und reviewen. Erklärt Spring-Lifecycle und ApplicationContext. Kennt Performance-Aspekte (Lazy vs. Eager Loading, N+1-Problem). |

---

### 8. REST APIs

**Bereich:** HTTP-Methoden und Status Codes, REST-Prinzipien (Richardson Maturity Model), Spring MVC (`@RestController`), Request/Response Mapping, Exception Handling, Swagger/OpenAPI, Versionierung

| Zeitpunkt | Erwartete Stufe | Konkrete Kompetenz |
|-----------|----------------|---------------------|
| Ende Q2 | **0–1** | Kennt HTTP-Grundlagen (GET, POST, Status Codes). Hat REST-APIs bereits konsumiert. |
| Ende Q4 | **2** | Implementiert CRUD REST-Endpunkte mit Spring MVC. Schreibt korrekte HTTP-Status-Codes. Dokumentiert APIs mit Swagger/OpenAPI. |
| Ende Q6 | **3** | Gestaltet RESTful APIs nach Best Practices (Ressourcen-Naming, HATEOAS-Grundlagen, Versionierung). Implementiert globales Exception-Handling. Schreibt Integrationstests für REST-Endpunkte mit MockMvc. |
| Ende Q8 | **4** | Reviewt API-Designs. Kennt Konzepte wie API-Gateways und Service-to-Service-Kommunikation in Microservices. |

---

### 9. Datenbanken / SQL

**Bereich:** SQL-Grundlagen (DDL/DML), relationale Modellierung, JPA/Hibernate, Flyway/Liquibase Migrationen, Transaktionen, Indizes

| Zeitpunkt | Erwartete Stufe | Konkrete Kompetenz |
|-----------|----------------|---------------------|
| Ende Q2 | **1** | Kennt SQL-Grundlagen (SELECT, INSERT, UPDATE, DELETE) aus dem BBC. Kann einfache Abfragen schreiben. |
| Ende Q4 | **2** | Modelliert einfache relationale Datenbankschemata. Schreibt JOINs, GROUP BY, WHERE-Klauseln sicher. Versteht JPA Entity-Mappings (`@Entity`, `@Column`, `@OneToMany`). |
| Ende Q6 | **3** | Setzt Datenbankmigrationen mit Flyway um. Versteht Transaktionskontrolle in Spring (`@Transactional`). Kennt das N+1-Problem und kann es mit `JOIN FETCH` oder `@BatchSize` lösen. |
| Ende Q8 | **3–4** | Kann Datenbankdesign reviewen. Beurteilt Query-Performance-Probleme. Kennt Unterschiede zwischen verschiedenen Datenbanktypen (relational vs. NoSQL) auf konzeptioneller Ebene. |

---

### 10. Jenkins CI/CD

**Bereich:** Pipeline-Konzepte, Jenkinsfile (Declarative Pipeline), Stages, Steps, Trigger, Credentials-Management, Parallelisierung, Notifications

| Zeitpunkt | Erwartete Stufe | Konkrete Kompetenz |
|-----------|----------------|---------------------|
| Ende Q2 | **0** | Noch nicht behandelt. |
| Ende Q4 | **2** | Versteht CI/CD-Konzepte. Kann ein vorhandenes Jenkinsfile lesen und erklären. Erstellt einfache Declarative Pipelines (Checkout, Build, Test, Deploy). |
| Ende Q6 | **3** | Schreibt vollständige Jenkinsfiles mit parallelen Stages, Conditions (`when`) und Notifications. Konfiguriert GitHub-Webhooks für automatische Pipeline-Trigger. Nutzt Jenkins Credentials-Store sicher. |
| Ende Q8 | **3–4** | Kann Pipeline-Designs reviewen und optimieren. Kennt Konzepte wie Pipeline as Code, Blue/Green Deployments und Rollback-Strategien. |

---

### 11. JFrog Artifactory

**Bereich:** Repository-Typen (Local, Remote, Virtual), Maven-Integration, Docker Registry, Artifact Promotion, Build-Info, Retention-Policies

| Zeitpunkt | Erwartete Stufe | Konkrete Kompetenz |
|-----------|----------------|---------------------|
| Ende Q2 | **0** | Noch nicht behandelt. |
| Ende Q4 | **2** | Versteht die Rolle eines Artefakt-Repositories. Konfiguriert JFrog als Maven-Repository in `settings.xml`. Kann Artefakte in Artifactory suchen und herunterladen. |
| Ende Q6 | **3** | Konfiguriert Artifact Promotion (SNAPSHOT → Release). Nutzt JFrog als Docker Registry. Versteht Repository-Strukturen und Cleanup-Policies. |
| Ende Q8 | **3** | Kann Artifactory-Konfigurationen für neue Projekte einrichten. Versteht Security-Aspekte (Token-Authentifizierung, Permission Targets). |

---

### 12. Docker / Kubernetes

**Bereich:** Docker (Images, Container, Dockerfile, Docker Compose), Kubernetes (Pods, Deployments, Services, ConfigMaps, Secrets, Ingress), Azure AKS, Helm Grundlagen

| Zeitpunkt | Erwartete Stufe | Konkrete Kompetenz |
|-----------|----------------|---------------------|
| Ende Q2 | **0** | Noch nicht behandelt. |
| Ende Q4 | **0–1** | Hat den Begriff Container/Docker gehört. Kennt die Grundidee von Containerisierung. |
| Ende Q6 | **2** | Erstellt eigenständig Dockerfiles für Java-Applikationen. Versteht Docker-Layer und Image-Optimierung. Kann einfache Kubernetes-Deployments (Deployment, Service, ConfigMap) erstellen und deployen. Nutzt `kubectl` für grundlegende Operationen. |
| Ende Q8 | **3** | Deployt eigenständig Applikationen auf Azure AKS. Kennt Kubernetes-Konzepte wie Liveness/Readiness Probes, Resource Limits, Rolling Updates. Kann Helm Charts lesen und anpassen. |

---

### 13. Angular / TypeScript

**Bereich:** TypeScript-Grundlagen, Angular-Architektur (Components, Services, Modules), Routing, HTTP Client, Reactive Forms, RxJS Grundlagen, Angular Material

| Zeitpunkt | Erwartete Stufe | Konkrete Kompetenz |
|-----------|----------------|---------------------|
| Ende Q2 | **0** | Noch nicht behandelt. |
| Ende Q4 | **0** | Noch nicht behandelt. |
| Ende Q6 | **0–1** | Hat grundlegende Web-Kenntnisse (HTML, CSS, JavaScript). Kennt TypeScript als JavaScript-Superset. |
| Ende Q8 | **2–3** | Erstellt Angular-Komponenten und Services. Implementiert Routing und HTTP-Calls. Versteht das Component-Tree-Modell und Change Detection Grundlagen. Kann einfache Formulare mit Validierung umsetzen. |

---

### 14. Code Quality / SonarQube

**Bereich:** Clean Code-Prinzipien, Code Smells, SonarQube-Regeln, Technical Debt, Security Hotspots, Quality Gates, Checkstyle

| Zeitpunkt | Erwartete Stufe | Konkrete Kompetenz |
|-----------|----------------|---------------------|
| Ende Q2 | **1** | Schreibt lesbaren Code mit sinnvollen Variablen- und Methodennamen. Kennt den Begriff „Clean Code". |
| Ende Q4 | **2** | Versteht und nutzt SonarQube-Berichte. Behebt grundlegende Code Smells eigenständig. Versteht Quality Gate-Konzept. |
| Ende Q6 | **3** | Analysiert SonarQube-Ergebnisse kritisch und priorisiert sinnvoll. Erkennt Security Hotspots. Schreibt Code, der Quality Gates von Anfang an erfüllt. |
| Ende Q8 | **3–4** | Kann Code-Quality-Regeln für das Team vorschlagen. Führt Code Reviews mit Fokus auf Qualität und Wartbarkeit durch. |

---

### 15. Agile / Scrum

**Bereich:** Scrum-Rollen, Artefakte (Backlog, Sprint), Ceremonies (Daily, Planning, Review, Retro), User Stories, Story Points, Kanban-Grundlagen, Definition of Done

| Zeitpunkt | Erwartete Stufe | Konkrete Kompetenz |
|-----------|----------------|---------------------|
| Ende Q2 | **1–2** | Nimmt aktiv an Scrum-Ceremonies teil (Daily Standup). Versteht die Grundprinzipien von Scrum. Kann den Status eigener Aufgaben kommunizieren. |
| Ende Q4 | **2** | Schreibt und verfeinert User Stories. Nimmt an Sprint Planning und Retrospektiven aktiv teil. Schätzt Aufgaben in Story Points. |
| Ende Q6 | **3** | Übernimmt Tickets eigenständig vom Backlog bis zur Definition of Done. Identifiziert Abhängigkeiten und blockierende Punkte proaktiv. Trägt konstruktiv zu Retrospektiven bei. |
| Ende Q8 | **3** | Kennt Agile-Prinzipien und kann erklären warum sie in der Praxis wichtig sind. Kann kleinere Aufgaben für jüngere Lernende im Team strukturieren. |

---

## Zusammenfassung: Erwarteter Kompetenzstand

| Skill | Ende Q2 | Ende Q4 | Ende Q6 | Ende Q8 |
|-------|---------|---------|---------|---------|
| Java Core | 2 | 3 | 3 | 4 |
| OOP | 2 | 3 | 3 | 4 |
| Design Patterns | 1 | 2 | 3 | 3–4 |
| Maven | 2 | 3 | 3 | 4 |
| Git / GitHub | 2 | 3 | 3 | 4 |
| Unit Testing | 2 | 3 | 3 | 4 |
| Spring Boot | 0 | 2 | 3 | 4 |
| REST APIs | 0–1 | 2 | 3 | 4 |
| Datenbanken / SQL | 1 | 2 | 3 | 3–4 |
| Jenkins CI/CD | 0 | 2 | 3 | 3–4 |
| JFrog Artifactory | 0 | 2 | 3 | 3 |
| Docker / Kubernetes | 0 | 0–1 | 2 | 3 |
| Angular / TypeScript | 0 | 0 | 0–1 | 2–3 |
| Code Quality / SonarQube | 1 | 2 | 3 | 3–4 |
| Agile / Scrum | 1–2 | 2 | 3 | 3 |

---

## Hinweise zur Nutzung dieser Matrix

- Die Matrix ist ein **Orientierungsrahmen**, kein starres Bewertungsraster. Individuelle Lerngeschwindigkeiten variieren.
- Die Selbstbeurteilung des Lernenden und die Fremdbeurteilung durch den Mentor sollen **gemeinsam besprochen** werden, nicht als Beurteilung von oben nach unten.
- Bei Abweichungen (schneller oder langsamer als erwartet) wird der Plan angepasst, nicht der Lernende bewertet.
- Die Matrix wird **quartalsweise aktualisiert** und in GitHub versioniert.
