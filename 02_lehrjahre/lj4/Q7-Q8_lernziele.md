# Lernziele Q7 und Q8 – Fortgeschrittene Phase: Full Stack, Architektur, Abschluss
## 4. Lehrjahr – Allianz Tech

> Q7 und Q8 sind die **abschliessenden 6 Monate der Softwareentwicklungsphase** und der gesamten Ausbildung. Der Lernende ist kein Einsteiger mehr – er/sie entwickelt eigenständig Features in einem realen Produktionsumfeld, trifft fundierte Architekturentscheidungen, begleitet jüngere Lernende und bereitet sich auf die betriebliche Abschlussprüfung (IPA) vor. Der Fokus verschiebt sich von „ich lerne Technologien" zu „ich setze Technologien professionell und reflektiert ein".

---

## Q7 – Monate 19–21 der Softwareentwicklungsphase

### Einordnung und Ziel

Q7 bringt zwei wichtige Neuerungen: **Angular/TypeScript** für die Frontend-Entwicklung und ein vertieftes **Architekturverständnis** für den gesamten Stack. Der Lernende entwickelt sein erstes Full-Stack-Feature: Angular-Frontend, das eine Spring Boot REST API konsumiert, containerisiert und auf Kubernetes läuft. Ausserdem beginnt die aktive Rolle als Mentor für jüngere Lernende.

---

### Hauptlernziele Q7

1. **Angular und TypeScript Grundlagen beherrschen**: Components, Services, Routing, HTTP Client und Reactive Forms in einer echten Applikation einsetzen. TypeScript-Typsystem sicher nutzen.

2. **Full-Stack-Architektur verstehen**: Das Zusammenspiel von Angular-Frontend, Spring Boot Backend, REST API, Datenbank und Kubernetes-Deployment als Gesamtsystem verstehen und erklären können.

3. **Architekturentscheidungen treffen und begründen**: Für neue Features eigenständig eine technische Lösung vorschlagen, Alternativen abwägen und die Entscheidung in einem Architecture Decision Record (ADR) dokumentieren.

4. **Sicherheitskonzepte anwenden**: Grundlegende Authentifizierung und Autorisierung mit Spring Security und JWT im Backend, CORS-Konfiguration für Angular, HTTPS-Grundlagen.

5. **Performance-Bewusstsein entwickeln**: Häufige Performance-Anti-Patterns erkennen (N+1, übermässige API-Calls, fehlende Paginierung, fehlende Indizes). Profiling-Tools im Ansatz kennen.

6. **Jüngere Lernende begleiten**: Als informeller Mentor für Lernende in Q1–Q4 agieren: Fragen beantworten, Code Reviews durchführen, Wissensinhalte weitergeben.

7. **IPA-Vorbereitung starten**: Abschlussthema abklären oder eingrenzen. Anforderungen der IPA verstehen. Technische Dokumentation und Präsentation üben.

---

### Technische Themen – Wochenplan Q7

#### Woche 1: TypeScript-Einstieg
- TypeScript als JavaScript-Superset: Was kommt dazu, was ändert sich nicht?
- Typen: Primitives, `any` (und warum meiden), `unknown`, Union Types (`string | number`), `type` vs. `interface`
- Klassen in TypeScript: Access Modifiers (`public`, `private`, `readonly`), Konstruktor-Shorthand
- Generics: `function identity<T>(arg: T): T`
- Moderne JavaScript-Syntax (ES2020+): Destructuring, Spread, Optional Chaining (`?.`), Nullish Coalescing (`??`)
- Übung: TypeScript-Kata-Serie (10 kleine Aufgaben in TypeScript ohne Framework)

#### Woche 2–4: Angular Grundlagen
- Angular-Architektur: Module (NgModule vs. Standalone Components in Angular 17+), Components, Services, Directives, Pipes
- **Standalone Components** (aktuell bevorzugt): `@Component` ohne Modul, `imports` direkt im Decorator
- Template-Syntax: Interpolation (`{{ }}`), Property Binding (`[property]`), Event Binding (`(event)`), Two-Way Binding (`[(ngModel)]`)
- Built-in Directives: `*ngIf` / `@if`, `*ngFor` / `@for`, `*ngSwitch`
- **Angular Signals** (Angular 17+): `signal()`, `computed()`, `effect()` als modernere Alternative zu `BehaviorSubject`
- Component Communication: `@Input()`, `@Output()` mit `EventEmitter`
- Angular Router: `RouterModule`, `RouterLink`, `RouterOutlet`, Route Guards (`CanActivate`)
- Übung: Angular-Applikation mit 3 Routen, einer Komponenten-Hierarchie und dynamischem Routing aufbauen

#### Woche 5–6: Angular Services und HTTP
- Services und Dependency Injection in Angular: `@Injectable({ providedIn: 'root' })`
- `HttpClient`: GET, POST, PUT, DELETE – typisierte Requests
- RxJS-Grundlagen für Angular: `Observable`, `Subject`, `BehaviorSubject`
- Wichtige RxJS-Operatoren: `map`, `filter`, `switchMap`, `catchError`, `finalize`, `takeUntilDestroyed`
- Error Handling im HTTP Layer: HTTP-Interceptoren für globales Error-Handling und Auth-Header
- Umgebungskonfigurationen: `environment.ts` / `environment.development.ts` für API-URL
- Übung: Angular Service schreiben, der die P03/P04 Task Management API konsumiert (alle CRUD-Operationen)

#### Woche 7–8: Angular Forms und UI
- Template-driven Forms vs. Reactive Forms – Unterschiede und wann was?
- Reactive Forms: `FormGroup`, `FormControl`, `FormBuilder`, `Validators`
- Custom Validators schreiben
- Form-Feedback: FehlerMessages nur nach `touched` oder `dirty` anzeigen
- Angular Material oder Bootstrap einbinden für konsistentes UI
- Übung: Formular für Task erstellen/bearbeiten mit vollständiger Validierung (required, minLength, custom)

#### Woche 9–10: Full Stack Integration und CORS
- CORS: Was ist es, warum tritt es auf, wie konfiguriert man es in Spring Boot?
- `@CrossOrigin` vs. globale `CorsConfiguration` in Spring Security
- Spring Security Grundlagen: Authentication vs. Authorization
- JWT-basierte Authentifizierung: Wie funktioniert JWT? `jjwt`-Library in Spring Boot einsetzen
- Login-Endpunkt, Token generieren, Token validieren, geschützte Endpunkte
- Angular HTTP Interceptor: JWT-Token aus LocalStorage lesen und als `Authorization: Bearer <token>` Header senden
- Auth Guard in Angular: Route nur für eingeloggte User zugänglich
- HTTPS-Konzepte: TLS-Terminierung im Kubernetes Ingress (kein manuelles Zertifikat in der App)
- Übung: Login-Fluss implementieren in P06: Angular Login-Seite → Spring Boot JWT → geschützte Routen in Angular

#### Woche 11: Architektur und ADRs
- Was sind Architecture Decision Records (ADR)? Warum sind sie wichtig?
- ADR-Format: `# Entscheidung`, `## Kontext`, `## Entscheidung`, `## Konsequenzen`, `## Alternativen`
- Architekturmuster: Layered Architecture, Hexagonale Architektur (Ports & Adapters), Event-driven (konzeptuell)
- Wann welches Muster? Trade-offs erkennen und kommunizieren
- Microservices vs. Monolith: keine religiöse Debatte, sondern pragmatische Abwägung
- Übung: Für P06 mindestens 2 ADRs schreiben (z.B. „Warum JWT statt Session?", „Warum Angular standalone components?")
- Team: Vorhandene ADRs im Team-Repository lesen und diskutieren

#### Woche 12: Mentoring und IPA-Vorbereitung
- Rolle als informeller Mentor formalisieren: Welchen Lernenden begleite ich? Wie oft 1:1? Welche Themen?
- IPA-Anforderungen durchgehen (mit Berufsbildner): Umfang, Zeitraum, Dokumentationsanforderungen, Präsentation
- Mögliche Abschlussthemen brainstormen: Eigenes Interesse? Realer Bedarf im Team?
- Selbstbeurteilung Skills-Matrix Q7 aktualisieren
- Quartalsreflexion mit Mentor

---

### Praktische Aufgaben und Mini-Projekte Q7

#### Übung 1: API-Konsumierung ohne Framework (Woche 1)
- Aufgabe: Eigene P03-API via Fetch API in vanilla TypeScript (kein Angular) konsumieren
- Ziel: Verstehen was Angular's `HttpClient` abstrahiert – Framework-unabhängiges Denken

#### Übung 2: Angular-Komponenten-Komposition (Woche 4)
- Aufgabe: Eine komplexere Komponenten-Hierarchie aufbauen (Smart/Presentational Component Pattern)
- Ziel: `@Input`/`@Output`-Kommunikation sicher beherrschen, Single Responsibility in Components

#### Übung 3: ADR-Schreiben lernen (Woche 11)
- Mentor zeigt eine technische Entscheidung aus der Teamhistorie und das zugehörige ADR
- Lernender schreibt ein ADR für eine Entscheidung aus P06
- Review und gemeinsame Überarbeitung mit Mentor

#### Übungsprojekt P05 – Erweiterter Microservice mit Docker/Kubernetes (aus Q6 übernommen)
P05 wurde in Q6 begonnen (erste Containerisierung) und wird in Q7 als Basis für P06 verwendet. Der Fokus in Q7 liegt auf der Frontend-Anbindung.

#### Übungsprojekt P06 – Full-Stack-Applikation (Woche 1–12)
**Thema:** Angular-Frontend für die Task Management API (P03/P04) mit Authentifizierung

**Anforderungen:**
- Angular 17+ Applikation mit Standalone Components
- Authentifizierung: Login/Logout mit JWT
- Funktionen: Task-Liste anzeigen, Task erstellen/bearbeiten/löschen, Filter nach Status/Priorität
- User-Management: Eigenes Profil anzeigen
- Routing: Login-Seite, Dashboard, Task-Detail, geschützte Routen mit Auth Guard
- Reactive Forms mit vollständiger Validierung für Task-Formulare
- Error Handling: Fehlermeldungen bei HTTP-Errors anzeigen (nicht nur Console)
- Angular Material für UI-Komponenten
- Environments: Dev-Umgebung zeigt auf lokale API, Prod auf Kubernetes
- Dockerisierung: Nginx-basierter Multi-Stage Build (Node build → Nginx serve)
- Kubernetes: Deployment, Service, ConfigMap für Angular-App ergänzen
- Jenkins-Pipeline: Frontend-Build in bestehende P04-Pipeline integrieren
- ADRs: Mindestens 2 Architekturentscheidungen dokumentiert

**Woche 1–2:** TypeScript + Angular Setup, Routing-Struktur  
**Woche 3–4:** Components, Services, HTTP-Integration  
**Woche 5–6:** Auth-Fluss (Login, JWT, Interceptor, Guard)  
**Woche 7–8:** Forms, Validierung, UI-Polishing  
**Woche 9–10:** Full-Stack-Integration, CORS, End-to-End-Test  
**Woche 11:** Dockerisierung Frontend, Kubernetes-Integration  
**Woche 12:** Code Review, ADRs schreiben, Dokumentation

---

### Erfolgskriterien Q7

Der Lernende hat Q7 erfolgreich abgeschlossen wenn:

- [ ] P06 ist vollständig deployed: Angular-Frontend und Spring Boot Backend laufen beide auf Kubernetes, kommunizieren über REST/JWT
- [ ] Der Login-Fluss funktioniert End-to-End: Login → JWT-Token → geschützte Route → CRUD-Operationen
- [ ] Mindestens 2 ADRs sind für P06 geschrieben und versioniert
- [ ] Der Lernende hat mindestens 1 Pair-Programming-Session mit einem jüngeren Lernenden geleitet
- [ ] IPA-Thema ist abgeklärt oder eingegrenzt (spätestens Ende Q7)
- [ ] Der Lernende kann Angular-Konzepte (Components, Services, RxJS, Routing) ohne Nachschlagen erklären
- [ ] Skills-Matrix zeigt Stufe 2 für Angular/TypeScript, Stufe 3 für Docker/Kubernetes, Stufe 4 für Java Core und Spring Boot

---

---

## Q8 – Monate 22–24 der Softwareentwicklungsphase (Abschlussquartal)

### Einordnung und Ziel

Q8 ist das letzte Quartal der Ausbildung. Es steht im Zeichen des **Abschlussprojekts (P07)**, der **Abschlussprüfung (IPA)** und der persönlichen Übergabe: Der Lernende übergibt sein Wissen, seine Projekte und seine Arbeit so, dass das Team gut ohne ihn/sie weiterarbeiten kann. Gleichzeitig reflektiert der Lernende seine gesamte Entwicklung und bereitet sich auf den Berufseinstieg oder die Weiterbildung vor.

> **Wichtiger Hinweis zum Zeitplan:** Der genaue IPA-Zeitplan wird vom Kanton und Berufsbildner vorgegeben. Q8 ist entsprechend flexibel zu planen. Typischerweise findet die IPA in den letzten 6–8 Wochen des Lehrjahres statt.

---

### Hauptlernziele Q8

1. **Abschlussprojekt P07 eigenständig umsetzen**: Ein vollständiges, professionelles Software-Projekt von der Anforderungsanalyse bis zum Deployment eigenständig planen, implementieren und dokumentieren.

2. **Technische Präsentation meistern**: Architekturentscheidungen, Implementierungsdetails und Learnings vor einem gemischten Publikum (Entwickler, Management, Prüfer) überzeugend präsentieren.

3. **Wissenstransfer und Mentoring**: Jüngere Lernende aktiv und strukturiert begleiten. Persönliche Wissensdatenbank (Lerntagebuch, ADRs, READMEs) so aufbereiten, dass andere darauf aufbauen können.

4. **Fortgeschrittene Kubernetes-Konzepte anwenden**: Helm Charts verstehen und anpassen, Monitoring-Grundlagen (Prometheus/Grafana), HorizontalPodAutoscaler, Multi-Container-Pods.

5. **Gesamtarchitektur beurteilen**: Den eigenen Code und Architekturvorschläge mit dem Wissen eines Seniors bewerten. Code-Quality-Reviews für das Team eigenständig durchführen.

6. **Berufseinstieg vorbereiten**: Eigene Stärken und Entwicklungsfelder kennen. Nächste Schritte (Stelle, Weiterbildung, Zertifizierungen) klären.

---

### Technische Themen – Wochenplan Q8

#### Woche 1–2: Fortgeschrittene Kubernetes-Konzepte
- **Helm**: Was ist ein Helm Chart? Struktur (`Chart.yaml`, `values.yaml`, `templates/`)
  - Vorhandene Helm Charts für eigene Applikationen anpassen
  - `helm install`, `helm upgrade`, `helm rollback`, `helm template`
  - Warum Helm statt rohe Manifeste in Produktion?
- **HorizontalPodAutoscaler**: Automatisches Skalieren basierend auf CPU/Memory
  - Konfigurieren und testen (manuell Last erzeugen mit `kubectl run`)
- **Kubernetes Probes vertieft**: Startup Probe (langsam startende Apps), Liveness vs. Readiness – was ist der Unterschied in der Praxis?
- **Resource Management**: `requests` vs. `limits`, was passiert bei Überschreitung (OOMKill, CPU Throttling)?
- **Namespaces**: Isolation, RBAC-Grundlagen (wer darf was auf welchem Namespace?)
- Übung: P07-Deployment als Helm Chart verpacken und ausrollen

#### Woche 3: Monitoring und Observability (Überblick)
- Drei Säulen der Observability: Metrics, Logging, Tracing
- **Prometheus/Grafana**: Grundkonzept, wie werden Metrics aus Spring Boot exportiert? (`micrometer-registry-prometheus`)
- **Structured Logging**: JSON-Logs mit Logback, Korrelations-ID (MDC) für Request-Tracing
- **Spring Boot Actuator** vertieft: `/actuator/metrics`, `/actuator/prometheus`, custom Health Indicators
- Übung: Spring Boot Applikation mit Prometheus-Metrics-Endpoint, einfaches Grafana-Dashboard ansehen und interpretieren

#### Woche 4–5: Abschlussprojekt P07 – Planung und Anforderungsanalyse
- Anforderungsanalyse: Fachliche Anforderungen dokumentieren (User Stories, Akzeptanzkriterien)
- Technische Architektur: System-Übersichtsdiagramm, Komponentendiagramm, Datenbankschema
- ADRs für alle grösseren Architekturentscheidungen
- Tech-Stack-Entscheidung begründen: Warum dieser Stack für dieses Problem?
- Zeitplanung: Arbeitspaket-Breakdown, realistische Schätzung (mit Puffer für IPA-Vorbereitung)
- Risikoanalyse: Was könnte schiefgehen? Wie wird damit umgegangen?
- Review mit Mentor: Architektur und Plan freigeben lassen

#### Woche 6–8: Abschlussprojekt P07 – Implementierung
- Sprint 1 (Woche 6): Grundstruktur, Datenmodell, API-Skeleton mit Tests
- Sprint 2 (Woche 7): Kernfunktionalität, Services, Repositories, vollständige Test-Coverage
- Sprint 3 (Woche 8): Frontend (falls Angular), Integration, CI/CD-Pipeline, Kubernetes-Deployment
- Tägliches Check-In mit Mentor (5–10 Minuten): Fortschritt, Blocker, nächste Schritte
- Weekly Code Review: Mentor reviewed aktuellen Stand, gibt architekturelles Feedback

#### Woche 9–10: Abschlussprojekt P07 – Qualitätssicherung und Dokumentation
- Vollständiger Testlauf: Unit Tests, Integrationstests, manueller End-to-End-Test
- SonarQube Quality Gate muss grün sein (keine kritischen Issues)
- Dokumentation finalisieren:
  - README: Projektübersicht, Setup-Anleitung, Architektur-Diagramm
  - ADRs: alle Entscheidungen dokumentiert
  - API-Dokumentation: Swagger vollständig
  - Deployment-Guide: Schritt-für-Schritt für Kubernetes-Deployment
- Code Freeze: Keine neuen Features mehr nach Ende Woche 10

#### Woche 11: IPA-Vorbereitung und Abschlusspräsentation üben
- Präsentation aufbauen: Struktur (Problem → Lösung → Architektur → Demo → Learnings → Ausblick)
- Technische Demo vorbereiten: Applikation live zeigen (Fallback: Screen Recording als Backup)
- Übungspräsentation vor Mentor und Team: Feedback einholen, einarbeiten
- Zweite Übungspräsentation vor Berufsbildner und/oder anderen Ausbildern
- Häufige IPA-Fragen antizipieren:
  - „Warum haben Sie diese Architektur gewählt?"
  - „Was würden Sie beim nächsten Mal anders machen?"
  - „Wie haben Sie das Problem X gelöst?"
  - „Welche Risiken sehen Sie in Ihrem Ansatz?"

#### Woche 12: Abschluss, Übergabe und Rückblick
- **Wissenstransfer**: Jüngere Lernende final einweisen (Übergabe von Projekten, Wissensartikeln, Lessons Learned)
- **Offboarding als Lernender**: Team-Repositories aufräumen, Dokumentation aktualisieren, persönliches Lerntagebuch abschliessen
- **Persönlicher Rückblick** (gemeinsam mit Mentor): Was waren die grössten Meilensteine? Was war die schwierigste Herausforderung? Welche Fähigkeiten wurden am meisten entwickelt?
- **Ausblick Berufsleben**: Nächste Schritte klären (Festanstellung, Weiterbildung, Zertifizierungen wie Oracle Java Certification, AWS/Azure Certification)
- Abschlussgespräch mit Berufsbildner

---

### Praktische Aufgaben und Mini-Projekte Q8

#### Aufgabe 1: Helm-Chart-Analyse (Woche 1)
- Aufgabe: Ein bekanntes Open-Source-Helm-Chart (z.B. Bitnami PostgreSQL) analysieren
- Dokumentation: Was macht dieses Chart? Welche Konfigurationsoptionen gibt es? Wie wird es in einem Allianz-Kontext angepasst?
- Ziel: Helm-Strukturen lesen und verstehen, nicht nur kopieren

#### Aufgabe 2: Code-Quality-Review (Woche 3)
- Aufgabe: Ein vollständiges Mini-Projekt (vom Mentor vorbereitet, ca. 500–1000 Zeilen Java) eigenständig reviewen
- Abgabe: GitHub Pull Request Review mit kommentierten Findings (Bugs, Code Smells, Security Issues, Architectural Concerns)
- Ziel: Zeigen, dass Code Reviews auf Expert-Niveau durchgeführt werden können

#### Aufgabe 3: Tech-Talk für das Team (Woche 3 oder 4)
- Thema: Frei wählbar, muss technisch relevant sein (z.B. eine neue Java-21-Feature, Kubernetes-Operator-Konzept, Angular Signals, ein interessantes Open-Source-Tool)
- Format: 20–30 Minuten, Slides und/oder Live-Demo
- Ziel: Wissen professionell vermitteln, Diskussion anregen

#### Mentoring-Aufgabe (Woche 1–12, kontinuierlich)
- Wöchentliches 30-minütiges 1:1 mit einem Lernenden in Q1–Q4
- Mindestens 3 Code Reviews für jüngere Lernende
- Kurzes Lernmodul (Markdown, 1–2 Seiten) zu einem selbst gewählten Thema erstellen, das in die Ausbildungsunterlagen aufgenommen wird

#### Abschlussprojekt P07 (Woche 4–10, Hauptarbeit)
**Thema:** Eigenständig gewählt oder in Absprache mit Mentor/Team – realer Nutzen bevorzugt

**Mögliche Themen (Beispiele, nicht abschliessend):**
- Internes Developer-Tool (z.B. Deployment-Status-Dashboard für AKS-Cluster)
- Erweiterung eines bestehenden Team-Projekts um eine signifikante neue Funktion (Full Stack)
- Monitoring-Dashboard für interne Services (Spring Boot + Angular + Prometheus-Daten)
- Interner API-Katalog (Übersicht über alle internen REST-APIs des Teams)

**Mindestanforderungen P07:**
- Vollständiger Tech-Stack: Java/Spring Boot Backend + Angular Frontend (oder begründete Abweichung)
- CI/CD-Pipeline mit Jenkins (Checkout → Build → Test → SonarQube → Publish → Deploy)
- Kubernetes-Deployment mit Helm Chart
- Vollständige Test-Coverage (> 75 %), SonarQube Quality Gate grün
- Architektur-Dokumentation (Systemdiagramm, Komponentendiagramm, ADRs)
- Deployment-Guide
- Abschlusspräsentation (20–30 Minuten + Demo)

**Bewertungskriterien P07:**

| Kriterium | Gewichtung |
|-----------|-----------|
| Funktionalität (alles laut Anforderung vorhanden, funktioniert) | 30 % |
| Code-Qualität (Clean Code, Tests, SonarQube) | 25 % |
| Architektur und Dokumentation | 20 % |
| CI/CD und DevOps (Pipeline, Kubernetes) | 15 % |
| Präsentation und Kommunikation | 10 % |

---

### Erfolgskriterien Q8

Der Lernende hat Q8 und damit die Softwareentwicklungsphase erfolgreich abgeschlossen wenn:

- [ ] P07 ist vollständig deployed, dokumentiert und im GitHub-Repository versioniert
- [ ] SonarQube Quality Gate ist grün, Coverage > 75 %, keine kritischen Security Issues
- [ ] Die Abschlusspräsentation wurde erfolgreich vor dem Mentor, Berufsbildner und Team gehalten
- [ ] Architekturentscheidungen in P07 können überzeugend begründet werden (warum, nicht nur was)
- [ ] Mindestens ein jüngerer Lernender wurde aktiv begleitet (dokumentierbar durch 1:1-Protokolle)
- [ ] Das Lerntagebuch ist vollständig und für Nachfolger nutzbar
- [ ] Die Skills-Matrix zeigt am Ende:
  - Stufe 4 für Java Core, OOP, Maven, Git, Unit Testing, Spring Boot, REST APIs
  - Stufe 3–4 für Datenbanken, Jenkins, JFrog, Code Quality, Agile
  - Stufe 3 für Docker/Kubernetes
  - Stufe 2–3 für Angular/TypeScript

---

### Verbindung zu Projekten P05, P06 und P07

| Projekt | Phase | Inhalt in Q7/Q8 | Abgabe |
|---------|-------|-----------------|--------|
| **P05** | Q6 abgeschlossen, Q7 Basis | Microservice auf Kubernetes (aus Q6). Wird als Backend-Basis für P06 genutzt. | Ende Q6 |
| **P06** | Q7 vollständig entwickelt | Full-Stack: Angular-Frontend für Task-API, JWT-Auth, vollständig deployed | Ende Q7 |
| **P07** | Q8 vollständig | Abschlussprojekt, eigenständig geplant und umgesetzt | Ende Q8 (IPA) |

---

## IPA – Individuelle praktische Arbeit (Abschlussprüfung)

### Was ist die IPA?

Die IPA (Individuelle Praktische Arbeit) ist die betriebliche Abschlussprüfung des Lernenden. Sie findet im letzten Lehrjahr statt und besteht aus:

1. **Planungsphase** (ca. 1 Tag): Aufgabe erhalten, Planung dokumentieren
2. **Realisierungsphase** (ca. 5–10 Arbeitstage je nach Kanton): Aufgabe eigenständig umsetzen
3. **Dokumentationsphase** (parallel zur Realisierung): Vollständige technische Dokumentation schreiben
4. **Präsentation und Fachgespräch** (ca. 1 Stunde): Vor Experten präsentieren und Fragen beantworten

### Typische IPA-Aufgabe bei Allianz Tech

Eine typische IPA-Aufgabe liegt im Bereich einer überschaubaren aber vollständigen Softwareentwicklungsaufgabe:
- Neue Feature-Entwicklung für ein bestehendes System
- Erstellung einer neuen API oder eines neuen Services
- Erstellung oder Erweiterung einer CI/CD-Pipeline
- Kleineres Full-Stack-Feature mit Frontend und Backend

### Vorbereitung ab Q6

| Aktivität | Q6 | Q7 | Q8 |
|-----------|----|----|-----|
| IPA-Anforderungen kennen | Einführung | Vertiefung | Anwendung |
| Technische Dokumentation schreiben | ADR-Einführung | ADRs für P06 | Vollständige Doku für P07 |
| Präsentationstechnik üben | Sprint Reviews | Tech-Talk | Übungspräsentationen |
| Zeitmanagement unter Druck | – | – | Simulationen, Zeitplanung P07 |

---

## Ressourcen und Lernmaterial Q7/Q8

### Pflichtlektüre
- [Angular Documentation (angular.dev)](https://angular.dev/): Offizielle Doku mit Tutorials und API-Referenz
- [Helm Documentation](https://helm.sh/docs/): Charts erstellen und verwalten
- [Spring Security Reference](https://docs.spring.io/spring-security/reference/): JWT und OAuth2
- Ausgewählte Kapitel aus „Designing Data-Intensive Applications" von Martin Kleppmann (Kapitel 1–2)
- Ausgewählte Kapitel aus „Clean Architecture" von Robert C. Martin (Kapitel 1–5)

### Empfehlungen für die IPA-Vorbereitung
- Alte IPA-Aufgaben (vom Berufsbildner zur Verfügung gestellt) analysieren und Musterlösungen skizzieren
- Erklärungsübungen: Technik-Konzepte einem Nicht-Techniker erklären üben (Familie, Freunde)
- Zeit-Boxing üben: Aufgaben bewusst mit Timer lösen

### Zertifizierungsoptionen nach Abschluss (Orientierung)
- **Oracle Certified Professional: Java SE 21 Developer** – logischer nächster Schritt für Java-Vertiefung
- **Microsoft Certified: Azure Fundamentals (AZ-900)** – Cloud-Grundlagen, gut vereinbar mit Kubernetes/Azure-Erfahrung
- **Certified Kubernetes Application Developer (CKAD)** – für Lernende mit ausgeprägtem DevOps-Interesse
- **Angular-Zertifizierungen** – aktuell weniger standardisiert, aber Udemy/Pluralsight-Abschlüsse als Nachweis
