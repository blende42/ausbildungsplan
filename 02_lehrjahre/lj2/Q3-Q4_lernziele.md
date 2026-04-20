# Lernziele Q3 und Q4 – Einstieg Softwareentwicklung
## 2. Lehrjahr – Allianz Tech

> Q3 und Q4 sind die **ersten 6 Monate der Softwareentwicklungsphase**. Der Lernende kommt aus den Rotationsphasen DBA/Batch und Datawarehouse und betritt nun die professionelle Softwareentwicklung. Diese Phase legt das technische Fundament für alle weiteren Lehrjahre.

---

## Q3 – Monate 7–9 der Softwareentwicklungsphase

### Einordnung und Ziel

Q3 ist der Einstieg in die Softwareentwicklung bei Allianz Tech. Der Fokus liegt auf der Entwicklungsumgebung, Java-Grundlagen, dem Git-Workflow und dem ersten eigenen Programm. Am Ende von Q3 soll der Lernende selbstständig ein Java-Programm entwickeln, bauen und in GitHub verwalten können.

---

### Hauptlernziele Q3

1. **Entwicklungsumgebung beherrschen**: Eclipse und IntelliJ IDEA installieren, konfigurieren und für Java-Entwicklung nutzen können. Unterschiede kennen, IntelliJ als primäre IDE verwenden.

2. **Java-Grundlagen sicher anwenden**: Datentypen, Operatoren, Kontrollstrukturen (if/else, for, while, switch), Methoden, Arrays und grundlegende String-Verarbeitung eigenständig schreiben können.

3. **Objektorientierung verstehen und anwenden**: Klassen, Objekte, Konstruktoren, Getter/Setter, Vererbung und Interfaces in einfachen Programmen einsetzen.

4. **Maven-Projekstruktur kennen**: Ein Maven-Projekt erstellen, das `pom.xml` verstehen, grundlegende Dependencies hinzufügen und den Build-Lifecycle (`clean`, `compile`, `package`) ausführen.

5. **Git-Grundworkflow beherrschen**: Repository klonen, Branches erstellen, Commits schreiben, Push/Pull und einfache Merge-Konflikte eigenständig lösen. GitHub Enterprise für Allianz-Repos nutzen.

6. **Code-Lesbarkeit**: Variablen und Methoden sinnvoll benennen, Code kommentieren wo nötig (Javadoc für public Methoden), und grundlegende Formatierungsregeln einhalten.

7. **Entwicklungswerkzeuge kennen**: Debugger im IDE nutzen (Breakpoints setzen, Stack Trace lesen), Maven-Output interpretieren, Log-Ausgaben mit `System.out.println` und später `SLF4J/Logback` schreiben.

---

### Technische Themen – Wochenplan Q3

> Hinweis: Der Wochenplan ist ein Richtwert. Je nach BBC-Blockkurs und Teamaufgaben kann sich die Reihenfolge anpassen. Flexibilität ist ausdrücklich erlaubt.

#### Woche 1–2: Onboarding und Entwicklungsumgebung
- Onboarding bei Allianz Tech: Zugänge, Systeme, Team-Prozesse
- Installation und Konfiguration: IntelliJ IDEA, Eclipse, JDK 21, Git, Maven
- Erstes Java-Programm: „Hello World" mit Maven-Build
- GitHub Enterprise: Account einrichten, erstes Repository anlegen, SSH-Key konfigurieren
- Lerntagebuch anlegen (Markdown in privatem GitHub-Repo)
- Team-Normen kennenlernen: Coding Conventions, Branch-Naming, Commit-Message-Format

#### Woche 3–4: Java-Grundlagen I
- Primitive Datentypen (`int`, `long`, `double`, `boolean`, `char`) vs. Wrapper-Klassen
- Strings: Immutability, häufige String-Methoden, `StringBuilder`
- Kontrollstrukturen: `if/else`, ternärer Operator, `switch` (Classic und Expression Switch in Java 21)
- Schleifen: `for`, `while`, `do-while`, `for-each`
- Arrays: eindimensional, zweidimensional, Iteration
- Übung: Programm das eine Liste von Namen einliest, sortiert und gefiltert ausgibt

#### Woche 5–6: Java-Grundlagen II und OOP-Einstieg
- Methoden: Signaturen, Überladung, Rückgabewerte, `static` vs. Instanzmethoden
- Klassen und Objekte: `new`, Konstruktoren, `this`
- Zugriffsmodifikatoren: `public`, `private`, `protected`, Package-Private
- Verkapselung: Getter/Setter, warum Felder `private` sein sollten
- Übung: Klasse `Person` mit Attributen, Methoden und Validierung im Konstruktor

#### Woche 7–8: OOP vertieft und Collections
- Vererbung: `extends`, `super`, `@Override`, `instanceof` (und Pattern Matching in Java 21)
- Abstrakte Klassen vs. Interfaces (Unterschied, wann was?)
- Collections: `ArrayList`, `LinkedList`, `HashMap`, `HashSet` – Grundoperationen
- `Iterator` und `for-each` auf Collections
- Generics: grundlegende Syntax (`List<String>`, `Map<String, Integer>`)
- Übung: Erweiterung des Personen-Programms um `Employee extends Person`, gespeichert in einer Map

#### Woche 9–11: Maven und Git vertieft
- `pom.xml` Struktur: `groupId`, `artifactId`, `version`, `dependencies`, `build`/`plugins`
- Dependency-Scopes: `compile`, `test`, `provided`, `runtime`
- Maven Lifecycle: `validate`, `compile`, `test`, `package`, `install`
- Git branching: Feature-Branches, `git merge`, erste Merge-Konflikte auflösen
- Pull Requests auf GitHub: beschreibende PR-Titel und -Beschreibungen schreiben
- Conventional Commits einüben: `feat:`, `fix:`, `docs:`, `chore:`, `refactor:`
- Praktische Übung: Feature-Branch für P01 erstellen, PR erstellen, Mentor reviewed

#### Woche 12: Reflexion und Konsolidierung Q3
- Gesamtdurchsicht P01-Code mit Mentor: Was ist gut? Was kann verbessert werden?
- Selbstbeurteilung in der Skills-Matrix ausfüllen
- Quartalsreflexion: 1:1-Gespräch mit Mentor (Was gelernt? Was schwierig? Ziele Q4?)
- Lerntagebuch Q3 abschliessen und zusammenfassen

---

### Praktische Aufgaben und Mini-Projekte Q3

#### Übung 1: IDE-Mastery (Woche 1–2)
- IntelliJ IDEA: Keyboard Shortcuts lernen (Navigation, Refactoring, Debug)
- Aufgabe: Eine vorhandene Java-Klasse mit Bugs debuggen (Breakpoints, Watch-Expressions, Step Into/Over)
- Aufgabe: Code mit IntelliJ-Refactoring-Tools überarbeiten (Rename, Extract Method)

#### Übung 2: Java Fundamentals Quiz (Woche 3–4)
- 20 kleine Java-Aufgaben (je 10–30 Minuten), angelehnt an HackerRank/Exercism
- Themen: Typkonvertierung, String-Manipulation, Schleifen, Arrays
- Eigenständige Recherche bei Unklarheiten; Lösung im eigenen GitHub-Repo committen

#### Übungsprojekt P01 – Start (Woche 5–11)
**Thema:** Einfache Kontaktverwaltung als Konsolenprogramm

**Anforderungen:**
- Kontakte können hinzugefügt, gesucht, bearbeitet und gelöscht werden
- Datenhaltung im Arbeitsspeicher (keine Datenbank)
- Optionale Erweiterung: Kontakte in eine CSV-Datei speichern und laden
- OOP-Design: Mindestens die Klassen `Contact`, `ContactRepository`, `ContactService`, `ConsoleUI`
- Maven-Projekt mit sinnvollem `pom.xml`
- GitHub-Repo mit Feature-Branches und Pull Requests

**Woche 5–6:** Architektur skizzieren, Klassen entwerfen, Grundstruktur aufsetzen  
**Woche 7–8:** Kernfunktionen implementieren (CRUD)  
**Woche 9–10:** CSV-Export, Fehlerbehandlung, Input-Validierung  
**Woche 11:** Code bereinigen, README schreiben, PR für finale Version erstellen

---

### Erfolgskriterien Q3

Der Lernende hat Q3 erfolgreich abgeschlossen wenn:

- [ ] Er/sie kann das Programm P01 ohne Hilfe erklären: Architektur, Entscheidungen, Ablauf
- [ ] Der Maven-Build läuft ohne Fehler durch (`mvn clean package`)
- [ ] Der GitHub-Workflow wird konsequent eingehalten (Feature-Branches, Conventional Commits, PRs)
- [ ] Der Debugger wurde selbstständig genutzt um mindestens einen nicht-trivialen Bug zu finden
- [ ] Fragen werden nach mindestens 20–30 Minuten eigener Recherche gestellt (beobachtbar)
- [ ] Die Selbstbeurteilung in der Skills-Matrix liegt für Java Core, OOP und Maven bei Stufe 2
- [ ] Das Lerntagebuch ist mindestens 8 Einträge (wöchentlich) vorhanden

---

### Verbindung zu Projekt P01

P01 wird in Q3 gestartet und in Q4 mit Unit Tests erweitert. Es ist das erste vollständige Programm des Lernenden und dient als:
- Demonstration der OOP-Grundlagen
- Übungsfeld für den Git-Workflow
- Basis für Unit-Test-Einführung in Q4
- Nachweis im Ausbildungsportfolio

**Erwartetes Ergebnis Ende Q3:** P01 läuft vollständig, ist sauber in GitHub versioniert und hat ein verständliches README.

---

## Q4 – Monate 10–12 der Softwareentwicklungsphase

### Einordnung und Ziel

Q4 vertieft die Grundlagen aus Q3 und fügt zwei wichtige neue Dimensionen hinzu: **automatisiertes Testen** und **professioneller Teamworkflow**. Am Ende von Q4 schreibt der Lernende selbstständig Unit Tests, gibt erste Code Reviews ab und versteht, wie seine Arbeit im grösseren Kontext des Teams funktioniert.

---

### Hauptlernziele Q4

1. **Unit Tests mit JUnit 5 und Mockito schreiben**: Eigenständig sinnvolle Tests für bestehenden und neuen Code schreiben. Arrange-Act-Assert konsequent anwenden. Testabdeckung interpretieren.

2. **Mockito für Test-Isolation nutzen**: Dependencies mocken und stubben, Verhalten von Mocks verifizieren. Den Unterschied zwischen Mock, Stub und Spy verstehen.

3. **OOP vertieft und Design Patterns kennenlernen**: SOLID-Prinzipien kennen und bewusst anwenden. Mindestens 4 Design Patterns (Strategy, Factory, Builder, Observer) praktisch eingesetzt haben.

4. **Exceptions richtig behandeln**: Checked vs. Unchecked Exceptions, eigene Exception-Klassen erstellen, sinnvolle Exception-Hierarchien entwerfen, Exception-Handling mit Logging verbinden.

5. **Java Collections und Streams**: `Stream`-API, `Optional`, `Comparator`, `Collectors` in echten Aufgaben einsetzen. Lambdas sicher und lesbar schreiben.

6. **Code-Qualitätsbewusstsein entwickeln**: Clean-Code-Prinzipien kennen und einhalten (sprechende Namen, kurze Methoden, keine Duplikation). Ersten Kontakt mit SonarQube-Regeln.

7. **Erste Code Reviews geben**: Code anderer Lernender konstruktiv reviewen. Zwischen Stil-Präferenz und echtem Problem unterscheiden.

8. **Agile Arbeitsweise vertiefen**: Sprint Planning, Schätzung, Daily Standup aktiver gestalten. Eigene Tickets von Ende zu Ende (inkl. Tests und Doku) abschliessen.

---

### Technische Themen – Wochenplan Q4

#### Woche 1–2: Java vertieft – Streams und Optional
- `Stream`-API: `filter`, `map`, `reduce`, `collect`, `flatMap`, `sorted`, `distinct`
- `Collectors`: `toList`, `toMap`, `groupingBy`, `joining`
- `Optional<T>`: warum es existiert, richtige Verwendung (kein `optional.get()` ohne Check)
- Lambdas: Methoden-Referenzen (`Class::method`, `instance::method`, `Class::new`)
- Functional Interfaces: `Predicate`, `Function`, `Consumer`, `Supplier`
- Übung: P01 bestehende Methoden mit Streams refactoren

#### Woche 3–5: Unit Testing mit JUnit 5
- Warum automatisierte Tests? Testpyramide (Unit, Integration, E2E)
- JUnit 5: `@Test`, `@BeforeEach`, `@AfterEach`, `@BeforeAll`, `@AfterAll`, `@Disabled`
- Assertions mit JUnit 5 und AssertJ: `assertEquals`, `assertThrows`, `assertThat(...).isEqualTo(...)`
- Parameterized Tests: `@ParameterizedTest` mit `@ValueSource`, `@CsvSource`, `@MethodSource`
- Test-Naming-Konventionen: `methodName_scenario_expectedResult`
- Code Coverage mit JaCoCo: Maven-Plugin konfigurieren, Coverage-Bericht anschauen
- Übung: Vollständige Unit-Test-Suite für P01 (ContactService, ContactRepository)

#### Woche 6–7: Mockito
- Was ist Mocking? Warum mocken statt echte Objekte?
- `@Mock`, `@InjectMocks`, `@ExtendWith(MockitoExtension.class)`
- Stubbing: `when(mock.method()).thenReturn(...)`, `thenThrow(...)`, `thenAnswer(...)`
- Verification: `verify(mock).method(...)`, `verifyNoInteractions(...)`, Argument-Matchers
- Spy: wann sinnvoll, wann Anti-Pattern
- Übung: Tests für Service-Klassen mit gemockten Repository-Dependencies schreiben

#### Woche 8–9: Design Patterns
- Einführung: Was sind Design Patterns, warum GoF?
- **Strategy Pattern**: Verschiedene Verhaltensweisen austauschbar machen
  - Anwendung in P02: verschiedene Sortier-/Filterstrategien für Kontakte
- **Factory Method / Factory**: Objekterzeugung abstrahieren
  - Anwendung: `ContactFactory` oder `ReportFactory`
- **Builder Pattern**: Komplexe Objekte schrittweise aufbauen
  - Anwendung: `Contact.Builder` (auch Vergleich mit Lombok `@Builder`)
- **Observer Pattern**: Event-basierte Kommunikation zwischen Objekten
  - Konzeptuell erklären, einfaches Beispiel implementieren
- Übung: P01 mit mindestens 2 Patterns refactoren und im PR erklären warum

#### Woche 10–11: Clean Code und erste Code Reviews
- Clean Code-Prinzipien nach Robert C. Martin:
  - Meaningful Names (keine Abkürzungen, keine Ein-Buchstaben-Variablen ausser Loop-Counter)
  - Small Functions (eine Aufgabe pro Methode)
  - Don't Repeat Yourself (DRY)
  - Kommentare: Wann sie helfen, wann sie ein Code Smell sind
- SonarQube: erste Begegnung – was zeigt SonarQube, wie liest man den Bericht?
- Code-Review-Etikette: Wie schreibt man einen guten Review-Kommentar?
- Übung: Review des P02-Codes eines anderen Lernenden (wenn vorhanden) oder eines vorbereiteten Code-Samples mit bewusst eingebetteten Problemen

#### Woche 12: Abschluss Q4 und Vorbereitung Q5
- P02 finalisieren und abgeben (PR + README + Test-Coverage-Bericht)
- Selbstbeurteilung Skills-Matrix Q4 ausfüllen
- Halbjahrsgespräch vorbereiten (Selbsteinschätzung: Was lief gut, was schwierig, was als nächstes?)
- Ausblick auf Q5: Spring Boot-Vorschau, erstes Spring-Initializr-Projekt aufsetzen

---

### Praktische Aufgaben und Mini-Projekte Q4

#### Übung 1: Refactoring-Kata (Woche 1–2)
- Vorbereitung: Mentor stellt eine 150-Zeilen-Klasse mit Code Smells bereit (lange Methoden, schlechte Namen, duplizierter Code)
- Aufgabe: Den Code mit IntelliJ-Refactoring-Tools und manuellen Anpassungen verbessern
- Nachweis: Vorher/Nachher-PR mit Beschreibung der Verbesserungen

#### Übung 2: Test-Kata – Bowling Game (Woche 3–5)
- Klassische TDD-Kata: Bowling-Score-Kalkulator
- Schrittweises Vorgehen nach TDD: Erst Test schreiben, dann Implementierung
- Mindestens 15 Tests, Coverage > 90 %
- Ziel: Verstehen des Red-Green-Refactor-Zyklus

#### Übungsprojekt P01 Erweiterung → P02 (Woche 3–11)
**Thema:** P01 mit vollständigen Unit Tests, Mockito und Patterns ergänzen

**Anforderungen:**
- Vollständige Unit-Test-Suite für alle Service- und Repository-Klassen (Coverage > 80%)
- Mockito für Repository-Mocking in Service-Tests
- Mindestens 2 Design Patterns integriert und im README erklärt
- Refactoring basierend auf Clean-Code-Prinzipien
- Code-Review durch Mentor mit Kommentaren in GitHub, Lernender bearbeitet Kommentare

**Woche 3–5:** Test-Infrastruktur aufbauen, erste Tests schreiben  
**Woche 6–7:** Mockito-Tests ergänzen  
**Woche 8–9:** Design Patterns integrieren  
**Woche 10–11:** Refactoring, Review-Feedback einarbeiten  
**Woche 12:** Finale PR und Dokumentation

---

### Erfolgskriterien Q4

Der Lernende hat Q4 erfolgreich abgeschlossen wenn:

- [ ] P02 hat eine Unit-Test-Coverage von mindestens 80 % (gemessen mit JaCoCo)
- [ ] Der Lernende kann den Unterschied zwischen Mock, Stub und Spy erklären und demonstrieren
- [ ] Mindestens 2 Design Patterns sind korrekt implementiert und begründet (erklärt im PR)
- [ ] Mindestens 1 Code Review für fremden Code wurde durchgeführt (Kommentare in GitHub)
- [ ] Clean-Code-Verstösse werden im eigenen Code proaktiv gefunden und behoben (nicht erst nach Hinweis)
- [ ] Die Skills-Matrix zeigt Stufe 2–3 für Java Core, OOP, Maven, Git und Unit Testing
- [ ] Im Halbjahrsgespräch kann der Lernende konkrete nächste Lernziele benennen

---

### Verbindung zu Projekten P01 und P02

| Projekt | Phase | Inhalt in Q3/Q4 |
|---------|-------|-----------------|
| **P01** | Q3: Start, Q4: Basis | Konsolenprogramm, OOP-Grundlagen, Maven, Git-Workflow. Wird in Q4 vollständig getestet. |
| **P02** | Q4 | P01 wird zu P02: Unit Tests (JUnit/Mockito), Design Patterns, Refactoring, Code Review. P02 ist das Abgabeprojekt für Q4. |

**Tipp für den Übergang zu Q5:** Am Ende von Q4 sollte P02 sauber dokumentiert und auf GitHub abgeschlossen sein. Es wird in Q5 nicht mehr weiterentwickelt. Es dient jedoch als Referenz und Vergleich wenn Spring Boot eingeführt wird – der Lernende soll erkennen, wie viel Spring Boot vereinfacht.

---

## Ressourcen und Lernmaterial

### Pflichtlektüre (selbst erarbeiten, Fragen im 1:1 besprechen)
- [Offizielle Java 21 Dokumentation (Oracle)](https://docs.oracle.com/en/java/javase/21/)
- [JUnit 5 User Guide](https://junit.org/junit5/docs/current/user-guide/)
- [Mockito Dokumentation](https://site.mockito.org/)
- [Maven Getting Started Guide](https://maven.apache.org/guides/getting-started/index.html)
- Ausgewählte Kapitel aus „Clean Code" von Robert C. Martin (Kapitel 1–5 in Q3, Kapitel 6–10 in Q4)

### Empfohlene Praxis-Plattformen
- [Exercism.io – Java Track](https://exercism.org/tracks/java): Für tägliche Katas (10–20 Min./Tag)
- [Refactoring.Guru](https://refactoring.guru/design-patterns): Design Patterns mit Illustrationen

### Interne Ressourcen
- Allianz Tech Coding Guidelines (intern, Link wird vom Mentor bereitgestellt)
- GitHub Enterprise: Team-Repository für Lernende (Code-Beispiele, Aufgaben)
