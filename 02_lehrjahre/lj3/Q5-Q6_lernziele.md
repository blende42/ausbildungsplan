# Lernziele Q5 und Q6 – Mittelstufe: Spring Boot, CI/CD, Containerisierung
## 3. Lehrjahr – Allianz Tech

> Q5 und Q6 sind die **mittleren 6 Monate der Softwareentwicklungsphase**. Der Lernende hat solide Java-Grundlagen, schreibt eigenständig Unit Tests und beherrscht den Git-Workflow. Jetzt wird der professionelle Software-Entwicklungsstack eingeführt: Spring Boot, REST APIs, CI/CD mit Jenkins, JFrog Artifactory und erste Containerisierung mit Docker. Am Ende dieser Phase ist der Lernende in der Lage, eine vollständige, getestete und automatisiert deploybare Backend-Applikation zu entwickeln.

---

## Q5 – Monate 13–15 der Softwareentwicklungsphase

### Einordnung und Ziel

Q5 ist das Herzstück der Backend-Ausbildung. Spring Boot wird als zentrales Framework eingeführt – der grösste konzeptionelle Sprung bis zu diesem Punkt. Der Lernende muss verstehen, was Spring Boot „hinter den Kulissen" macht, um es sinnvoll einzusetzen. Am Ende von Q5 betreibt der Lernende eine vollständige Spring Boot REST API mit Datenbankanbindung, Testabdeckung und Swagger-Dokumentation.

---

### Hauptlernziele Q5

1. **Spring Boot verstehen und anwenden**: Den Spring-Kontext, Dependency Injection, Auto-Configuration und den Spring-Lifecycle eigenständig erklären und in eigenen Projekten anwenden.

2. **REST APIs mit Spring MVC entwickeln**: Vollständige CRUD-REST-Endpunkte mit `@RestController`, korrekten HTTP-Status-Codes, Request-Validierung und konsistentem Exception-Handling implementieren.

3. **Datenbankanbindung mit Spring Data JPA**: Entities, Repositories (JpaRepository), einfache Queries und Transaktionen in einer relationalen Datenbank (H2 für Tests, PostgreSQL für Entwicklung) einsetzen.

4. **API-Dokumentation mit OpenAPI/Swagger**: Endpunkte so dokumentieren, dass ein anderer Entwickler die API ohne Rückfragen nutzen kann.

5. **Integrationstests schreiben**: `@SpringBootTest`, `MockMvc` und `@DataJpaTest` einsetzen um über Unit Tests hinaus zu testen.

6. **Spring-Konfiguration externalisieren**: `application.yml`, Spring Profiles (`dev`, `test`, `prod`) und Umgebungsvariablen für Konfiguration einsetzen.

7. **Erste Team-Tickets übernehmen**: Mit unterstützender Begleitung des Mentors ein einfaches Ticket aus dem echten Team-Backlog von Anfang bis Ende (inkl. Tests und PR) umsetzen.

---

### Technische Themen – Wochenplan Q5

#### Woche 1–2: Spring Boot Einstieg
- Was ist Spring Framework? Geschichte und Warum Spring Boot?
- Spring Initializr: Projekt aufsetzen mit Maven, Java 21, gewünschten Dependencies
- Spring Application Context: Beans, `@Component`, `@Service`, `@Repository`, `@Controller`
- Dependency Injection: Konstruktor-Injection vs. `@Autowired` (und warum Konstruktor-Injection bevorzugt wird)
- Auto-Configuration: Was konfiguriert Spring Boot automatisch? `@SpringBootApplication`, `@EnableAutoConfiguration`
- `application.properties` vs. `application.yml`: Struktur, Precedence, häufige Properties
- Übung: Erste Spring Boot Applikation starten, Actuator-Endpoints anschauen (`/actuator/health`, `/actuator/info`)

#### Woche 3–5: Spring MVC und REST APIs
- `@RestController` vs. `@Controller` + `@ResponseBody`
- Request Mapping: `@GetMapping`, `@PostMapping`, `@PutMapping`, `@DeleteMapping`, `@PatchMapping`
- Request/Response: `@PathVariable`, `@RequestParam`, `@RequestBody`, `ResponseEntity<T>`
- HTTP Status Codes: wann 200, 201, 204, 400, 404, 409, 500?
- Bean Validation: `@Valid`, `@NotNull`, `@NotBlank`, `@Size`, `@Min`/`@Max`, `@Email` in Request-DTOs
- Global Exception Handling: `@ControllerAdvice`, `@ExceptionHandler`, eigene Exception-Klassen, einheitliches Error-Response-Format
- DTO-Muster: Warum DTOs statt Entities direkt? `RequestDTO` → Service → `Entity` → `ResponseDTO`
- Swagger/OpenAPI: `springdoc-openapi-starter-webmvc-ui`, Annotations (`@Operation`, `@ApiResponse`, `@Schema`)
- Übung: CRUD-REST-API für eine `Task`-Ressource (TODO-Liste) mit allen Endpunkten, Validierung und Swagger

#### Woche 6–8: Spring Data JPA
- JPA-Grundlagen: `@Entity`, `@Table`, `@Id`, `@GeneratedValue`, `@Column`, `@Transient`
- Beziehungen: `@OneToMany`, `@ManyToOne`, `@ManyToMany` – Cascade, FetchType (`LAZY` vs. `EAGER`)
- Spring Data JPA Repositories: `JpaRepository<T, ID>`, `CrudRepository`, abgeleitete Query-Methoden (`findByName`, `findByAgeGreaterThan`)
- JPQL und native Queries: `@Query` Annotation, NamedQueries
- Transaktionen: `@Transactional`, Propagation, Isolation-Level (konzeptuell)
- N+1-Problem: Erkennen mit Hibernate-SQL-Logging, Lösung mit `JOIN FETCH`
- H2 In-Memory für Tests konfigurieren
- Flyway-Migrationen: `V1__create_tables.sql`, Migration-Versionierung
- Übung: Task-API aus Woche 3–5 mit PostgreSQL verbinden, Flyway-Migrationen hinzufügen, JPA-Beziehung zu `User`-Entity ergänzen

#### Woche 9–10: Spring Boot Testing – Integrationstests
- Testpyramide im Spring-Kontext: Unit (Mockito), Slice Tests, Full Integration Tests
- `@SpringBootTest`: Vollständiger Application Context im Test, `@Autowired` in Tests
- `MockMvc`: HTTP-Requests ohne echten Server simulieren (`perform`, `andExpect`, `andReturn`)
- `@WebMvcTest`: Nur Controller-Layer testen (schnell, kein vollständiger Context)
- `@DataJpaTest`: Nur JPA-Layer testen mit H2
- `@TestContainers`: Echte PostgreSQL-Instanz im Docker-Container für Tests (Einführung)
- Übung: Vollständige Integrationstestabdeckung für Task-API: MVC-Tests für alle Endpunkte, JPA-Tests für Queries

#### Woche 11: Spring Profiles und Konfiguration
- `application-dev.yml`, `application-test.yml`, `application-prod.yml`
- Profile aktivieren: `spring.profiles.active`, Umgebungsvariablen
- `@Value`, `@ConfigurationProperties` für typsichere Konfiguration
- Secrets-Management: Was niemals im Code, was in Umgebungsvariablen gehört
- Übung: P03-Datenbankkonfiguration profilbasiert auslagern

#### Woche 12: Konsolidierung und Übergang P03 → P04
- P03 finalisieren: API komplett, Tests grün, Swagger-Doku vollständig, README aktuell
- Code Review mit Mentor: Architektur-Feedback, Verbesserungsvorschläge für P04
- Selbstbeurteilung Skills-Matrix Q5 aktualisieren
- Ausblick Q6: Jenkins und CI/CD vorstellen

---

### Praktische Aufgaben und Mini-Projekte Q5

#### Übung 1: Spring Boot Dekonstruktion (Woche 1)
- Aufgabe: Eine Spring Boot Applikation wird gestartet und der Lernende dokumentiert in eigenen Worten (Markdown), was beim Start passiert: Welche Beans werden geladen? Was macht `@SpringBootApplication`? Wo kommen die Standard-Konfigurationen her?
- Ziel: Kein „Magic"-Denken – Spring Boot verstehen, nicht nur benutzen.

#### Übung 2: API-Design-Übung (Vor Woche 3)
- Mentor gibt eine fachliche Anforderung (z.B. Buchverwaltung für eine Bibliothek)
- Lernender entwirft die REST-API auf Papier/Whiteboard: Ressourcen, Endpunkte, HTTP-Methoden, Status Codes, Datenmodell
- Review des Entwurfs mit Mentor bevor mit Code begonnen wird
- Lernziel: API-Design kommt vor Implementierung

#### Übungsprojekt P03 – Spring Boot REST API (Woche 1–12)
**Thema:** Aufgabenverwaltung (Task Management) als Spring Boot REST API

**Anforderungen:**
- Vollständige CRUD-API für Tasks und Users
- Tasks haben Status (`TODO`, `IN_PROGRESS`, `DONE`), Priorität, Fälligkeitsdatum, Beschreibung
- Users können Tasks zugewiesen werden (ManyToOne-Beziehung)
- Filterung: Tasks nach Status, Priorität, zugewiesenem User abrufen
- Bean Validation für alle Request-DTOs
- Globales Exception Handling mit sinnvollen Fehlermeldungen
- Swagger/OpenAPI-Dokumentation vollständig
- Spring Profiles: `dev` (H2), `test` (H2), `prod` (PostgreSQL)
- Flyway-Migrationen für alle Datenbankänderungen
- Unit Tests (JUnit/Mockito) für Service-Layer
- Integrationstests (MockMvc) für alle Controller-Endpunkte
- `@DataJpaTest` für Repository-Queries
- README mit Architektur-Diagramm, Setup-Anleitung, API-Übersicht

**Woche 1–2:** Projekt aufsetzen, Architektur entwerfen (Klassen, Schichten, API-Design)  
**Woche 3–5:** Controller und Service implementieren  
**Woche 6–8:** JPA-Entities und Repositories implementieren, Flyway  
**Woche 9–10:** Integrationstests ergänzen  
**Woche 11:** Konfiguration bereinigen, Profile einrichten  
**Woche 12:** Code Review, Feedback einarbeiten, Abgabe

---

### Erfolgskriterien Q5

Der Lernende hat Q5 erfolgreich abgeschlossen wenn:

- [ ] P03 läuft vollständig mit `mvn spring-boot:run -Dspring-boot.run.profiles=dev`
- [ ] Alle CRUD-Endpunkte sind in Swagger dokumentiert und über den Browser testbar
- [ ] Testabdeckung > 75 % (gemessen mit JaCoCo), davon mindestens 8 Integrationstests
- [ ] Der Lernende kann den Spring IoC-Container in eigenen Worten erklären (kein Ablesen)
- [ ] N+1-Problem wurde aktiv identifiziert und gelöst (nachweisbar in Git-History)
- [ ] Mindestens 1 echtes Team-Ticket wurde vollständig (inkl. Tests) umgesetzt und gereviewt
- [ ] Skills-Matrix zeigt Stufe 2–3 für Spring Boot, REST APIs, Datenbanken/SQL

---

---

## Q6 – Monate 16–18 der Softwareentwicklungsphase

### Einordnung und Ziel

Q6 vervollständigt das professionelle Entwicklungswerkzeug: **CI/CD mit Jenkins**, **Artefakt-Management mit JFrog Artifactory** und der Einstieg in **Docker und Kubernetes**. Am Ende von Q6 kann der Lernende eine vollständige Build-Deploy-Pipeline konfigurieren und seine Applikation containerisiert auf einem Kubernetes-Cluster bereitstellen.

---

### Hauptlernziele Q6

1. **Jenkins CI/CD Pipeline konfigurieren**: Eine vollständige Declarative Pipeline (Checkout, Build, Test, SonarQube, Publish, Deploy) als Jenkinsfile im Repository schreiben und betreiben.

2. **JFrog Artifactory integrieren**: Maven so konfigurieren, dass Artefakte in Artifactory veröffentlicht werden. SNAPSHOT- und Release-Prozess verstehen.

3. **SonarQube Quality Gate**: SonarQube in die Pipeline integrieren, Quality Gate-Ergebnisse interpretieren und offene Issues eigenständig beheben.

4. **Docker beherrschen**: Ein produktionstaugliches Dockerfile für die Spring Boot Applikation schreiben. Docker-Layer verstehen und für schnelle Builds optimieren. Docker Compose für lokale Entwicklung einsetzen.

5. **Kubernetes Grundlagen anwenden**: Einfache Kubernetes-Manifeste (Deployment, Service, ConfigMap, Secret) schreiben und auf dem Allianz Azure AKS-Cluster deployen. `kubectl` für Diagnose und Betrieb nutzen.

6. **Code-Qualität auf hohem Niveau halten**: SonarQube-Berichte eigenständig analysieren, Security Hotspots identifizieren und Technical Debt bewusst managen.

7. **Eigenständig im Team-Backlog mitarbeiten**: Regelmässig echte Tickets aus dem Team-Backlog übernehmen und vollständig liefern (Analysis → Implementierung → Tests → PR → Review einarbeiten → Deploy).

---

### Technische Themen – Wochenplan Q6

#### Woche 1–3: Jenkins CI/CD
- CI/CD-Konzepte: Was ist Continuous Integration, Continuous Delivery, Continuous Deployment?
- Jenkins-Architektur: Master, Agents, Workspaces, Build-Queue
- Declarative vs. Scripted Pipeline – warum Declarative?
- Jenkinsfile-Struktur: `pipeline`, `agent`, `stages`, `stage`, `steps`, `post`
- Wichtige Steps: `checkout scm`, `sh 'mvn clean package'`, `junit`, `archiveArtifacts`
- Pipeline-Trigger: GitHub-Webhook für automatische Builds bei Push/PR
- Credentials in Jenkins: `withCredentials`, Jenkins Credentials Store (nie Passwörter im Jenkinsfile)
- Parallele Stages: mehrere Tests gleichzeitig ausführen
- `when`-Conditions: Stages nur auf bestimmten Branches ausführen (z.B. Deploy nur auf `main`)
- Übung: Minimale Pipeline für P03 erstellen: Checkout → Build → Test → Artefakt archivieren

#### Woche 4–5: JFrog Artifactory Integration
- Artifactory-Konzepte: Local Repositories (SNAPSHOT, Release), Remote Repositories (Maven Central Mirror), Virtual Repositories
- Maven `settings.xml` für Artifactory konfigurieren: Mirrors, Servers, Profiles
- JFrog-Zugangsdaten sicher in Jenkins hinterlegen (nicht im `settings.xml`)
- Artifactory Maven Plugin in Jenkins: `rtMavenDeployer`, `rtPublishBuildInfo`
- Artifact Promotion: SNAPSHOT zu Release promoten, wann und warum
- Build-Info in Artifactory: Traceability von Build bis Deployment
- Übung: P03-Pipeline erweitern: nach erfolgreichem Build und Test Artefakt nach Artifactory deployen (SNAPSHOT)

#### Woche 6–7: SonarQube und Code Quality
- SonarQube-Architektur: Server, Scanner, Quality Profiles, Quality Gates
- SonarQube in Maven-Build integrieren: `sonar:sonar` Goal, Konfiguration in `pom.xml`
- SonarQube in Jenkins-Pipeline: Stage nach Tests, `waitForQualityGate()`
- Metriken verstehen: Code Coverage, Duplications, Code Smells, Bugs, Vulnerabilities, Security Hotspots
- Quality Gate: Was ist „Pass"? Was passiert bei „Fail"?
- Übung: P03-Pipeline mit SonarQube-Stage ergänzen. Alle aktuellen SonarQube-Findings in P03 eigenständig beheben.

#### Woche 8–9: Docker
- Container-Grundlagen: Was ist ein Container, wie unterscheidet er sich von einer VM?
- Docker-Architektur: Docker Daemon, Images, Container, Registry
- Dockerfile: `FROM`, `WORKDIR`, `COPY`, `RUN`, `EXPOSE`, `ENTRYPOINT`, `CMD`
- Multi-Stage Builds: Build-Stage (Maven) + Runtime-Stage (JRE) für kleinere Images
- Layer-Caching: Reihenfolge der COPY-Befehle für schnelle Builds optimieren
- Base Images: `eclipse-temurin:21-jre` – warum nicht `eclipse-temurin:21-jdk` in Produktion?
- JVM-Flags für Container: `-XX:MaxRAMPercentage`, `-XX:+UseContainerSupport`
- Docker Compose: Lokale Entwicklungsumgebung mit Spring Boot + PostgreSQL + Adminer
- Docker in Jenkins Pipeline: Image bauen und in JFrog Docker Registry pushen
- Übung: P04 (P03 mit CI/CD) containerisieren: Dockerfile, Multi-Stage Build, Docker Compose für lokale Dev, Image in JFrog pushen via Jenkins

#### Woche 10–11: Kubernetes auf Azure AKS
- Kubernetes-Architektur: Control Plane (API Server, etcd, Scheduler, Controller Manager), Worker Nodes, Pods
- Kubernetes-Objekte in der Praxis:
  - `Pod`: kleinste deploybare Einheit
  - `Deployment`: deklaratives Rolling Update, ReplicaSet
  - `Service` (ClusterIP, NodePort, LoadBalancer): interne und externe Erreichbarkeit
  - `ConfigMap`: Konfiguration als Key-Value (nicht sensitiv)
  - `Secret`: sensitive Konfiguration (Passwörter, Tokens) – Base64-kodiert
  - `Ingress`: HTTP-Routing auf Services
- `kubectl` Grundbefehle: `apply`, `get`, `describe`, `logs`, `exec`, `port-forward`, `rollout status`
- Azure AKS: Kubeconfig herunterladen, auf dem Allianz-Cluster deployen
- Liveness und Readiness Probes: Konfigurieren für Spring Boot Actuator Endpoints
- Resource Requests und Limits: CPU und Memory für Pods konfigurieren
- Rolling Update und Rollback: `kubectl rollout undo deployment/<name>`
- Übung: P04-Applikation auf Azure AKS deployen: Deployment, Service, ConfigMap, Secret und Ingress schreiben und anwenden

#### Woche 12: Vollständige Pipeline und Abschluss Q6
- Ende-zu-Ende-Test der kompletten P04-Pipeline: Code-Commit → Jenkins-Build → SonarQube → JFrog → Docker Build → Push → Kubernetes Deploy
- Pipeline-Dokumentation: Architekturdiagramm der CI/CD-Kette in P04-README
- Selbstbeurteilung Skills-Matrix Q6 aktualisieren
- Halbjahrsgespräch vorbereiten: Rückblick 6 Monate, Ausblick Q7 (Angular, Full Stack)

---

### Praktische Aufgaben und Mini-Projekte Q6

#### Übung 1: Pipeline Debugging (Woche 3)
- Mentor stellt eine absichtlich fehlerhafte Jenkinsfile-Pipeline bereit
- Aufgabe: Fehler eigenständig finden, debuggen und erklären (ohne Googeln des genauen Fehlers für 30 Minuten)
- Ziel: Verständnis für Jenkins-Logs und Fehleranalyse in CI-Umgebungen entwickeln

#### Übung 2: Docker Image Analyse (Woche 8)
- Aufgabe: Ein vorhandenes Java-Docker-Image ohne Multi-Stage-Build vs. eines mit Multi-Stage-Build analysieren
- Tools: `docker history`, `docker inspect`, `dive` (Image-Layer-Analyse)
- Ergebnis: Kurze schriftliche Analyse (Markdown): Grösse, Layer-Aufbau, Verbesserungen

#### Übungsprojekt P04 – Vollständige CI/CD Pipeline für P03 (Woche 1–12)
**Thema:** P03 (Task Management API) mit vollständiger CI/CD-Pipeline, Docker und Kubernetes-Deployment

**Anforderungen:**
- Jenkins Declarative Pipeline mit folgenden Stages:
  1. `Checkout`: GitHub Enterprise, Branch-Informationen loggen
  2. `Build`: `mvn clean package -DskipTests`
  3. `Unit Tests`: `mvn test`, JUnit-Report archivieren
  4. `Integration Tests`: `mvn verify`, separater Report
  5. `SonarQube Analysis`: Scanner ausführen, Quality Gate abwarten
  6. `Publish Artifact`: Maven-Artefakt nach JFrog Artifactory (SNAPSHOT)
  7. `Docker Build & Push`: Image mit semantischem Tag bauen, in JFrog Docker Registry pushen
  8. `Deploy to AKS` (nur `main`-Branch): Kubernetes-Manifeste anwenden, Rollout-Status prüfen
  9. `Notify`: Slack/E-Mail-Benachrichtigung bei Erfolg oder Fehler
- Vollständige Kubernetes-Manifeste: `deployment.yaml`, `service.yaml`, `configmap.yaml`, `secret.yaml`, `ingress.yaml`
- Docker Compose-Datei für lokale Entwicklung
- Alle Secrets in Jenkins Credentials Store (keine hardcodierten Werte)
- Pipeline-Dokumentation im README (Diagramm, Beschreibung jeder Stage)

**Woche 1–3:** Jenkinsfile aufsetzen (Checkout, Build, Test)  
**Woche 4–5:** JFrog-Integration ergänzen  
**Woche 6–7:** SonarQube-Stage, Quality Gate, Findings beheben  
**Woche 8–9:** Dockerfile, Docker Compose, Docker-Stage in Pipeline  
**Woche 10–11:** Kubernetes-Manifeste, Deploy auf AKS  
**Woche 12:** End-to-End-Test, Dokumentation, Review

---

### Erfolgskriterien Q6

Der Lernende hat Q6 erfolgreich abgeschlossen wenn:

- [ ] Ein Commit auf `main` löst automatisch die komplette Pipeline aus (nachweisbar in Jenkins)
- [ ] SonarQube Quality Gate ist grün (keine kritischen Issues, Coverage > 75%)
- [ ] Das Docker-Image verwendet Multi-Stage Build und ist kleiner als 250 MB
- [ ] Die Applikation läuft stabil auf Azure AKS (Liveness Probe grün, Rollout erfolgreich)
- [ ] Alle Secrets sind im Jenkins Credentials Store, keine hardcodierten Werte im Code oder Jenkinsfile
- [ ] Der Lernende kann die Pipeline ohne Notizen von Anfang bis Ende erklären
- [ ] Mindestens 3 echte Team-Tickets wurden in Q6 vollständig geliefert
- [ ] Skills-Matrix zeigt Stufe 2–3 für Jenkins, JFrog, Docker/Kubernetes

---

### Verbindung zu Projekten P03 und P04

| Projekt | Phase | Inhalt in Q5/Q6 |
|---------|-------|-----------------|
| **P03** | Q5: vollständig entwickelt | Spring Boot REST API (Task Management), vollständige Tests, Swagger. Wird Grundlage für P04. |
| **P04** | Q6: vollständig | P03 mit vollständiger CI/CD-Pipeline, JFrog, SonarQube, Docker, Kubernetes-Deployment. P04 ist die wichtigste technische Leistung dieser Phase. |

**Verbindung zum Team:** Ab Q6 wird erwartet, dass der Lernende regelmässig echte Tickets aus dem Team-Backlog übernimmt. P04 ist das letzte reine „Lernprojekt" – ab Q7 steht die echte Arbeit im Vordergrund.

---

## Ressourcen und Lernmaterial

### Pflichtlektüre und Tutorials
- [Spring Boot Reference Documentation](https://docs.spring.io/spring-boot/docs/current/reference/html/)
- [Spring Data JPA Documentation](https://docs.spring.io/spring-data/jpa/docs/current/reference/html/)
- [Jenkins: Pipeline Syntax Reference](https://www.jenkins.io/doc/book/pipeline/syntax/)
- [JFrog Artifactory: Maven Repository Manager](https://www.jfrog.com/confluence/display/JFROG/Maven+Repository)
- [Docker Best Practices für Java](https://docs.docker.com/develop/develop-images/dockerfile_best-practices/)
- [Kubernetes Documentation – Concepts](https://kubernetes.io/docs/concepts/)

### Empfohlene Praxis
- [Spring Guides](https://spring.io/guides): Offizielle How-To-Guides für Spring
- [Play with Kubernetes](https://labs.play-with-k8s.com/): Browser-basiertes Kubernetes-Lab
- [Katacoda Kubernetes Scenarios](https://www.katacoda.com/courses/kubernetes): Interaktive Szenarien

### Interne Ressourcen
- Allianz Tech Azure AKS Onboarding Guide (intern, Mentor stellt Zugang bereit)
- Allianz Tech Jenkins Shared Library Dokumentation (intern)
- JFrog Artifactory Repository-Struktur-Übersicht (intern)
