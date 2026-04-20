# P02 – Maven & Testing: Erweiterung der Bibliotheksverwaltung

| Attribut            | Wert                                       |
|---------------------|--------------------------------------------|
| Projekt-ID          | P02                                        |
| Lehrjahr            | 1. Lehrjahr                                |
| Schwierigkeitsgrad  | Einsteiger bis Fortgeschrittener           |
| Geschätzter Aufwand | 2–3 Wochen                                 |
| Voraussetzungen     | P01 abgeschlossen, Git-Grundkenntnisse     |
| Vorgänger-Projekt   | P01 – Java Grundlagen                      |
| Folge-Projekt       | P03 – Spring Boot REST API                 |

---

## Lernziele

Nach Abschluss dieses Projekts kannst du:

- Ein Maven-Projekt anlegen und die `pom.xml` verstehen und pflegen
- Externe Abhängigkeiten (Dependencies) über Maven einbinden und versionieren
- Unit-Tests mit JUnit 5 schreiben: Testklassen, `@Test`, `@BeforeEach`, `@AfterEach`, parametrisierte Tests
- Test-Dubletten (Mocks, Stubs) mit Mockito erstellen und den Unterschied zwischen echten und gemockten Abhängigkeiten erklären
- Testabdeckung mit JaCoCo messen und einen Report generieren
- Codequalität mit Checkstyle prüfen und Verstösse beheben
- Eine Branching-Strategie mit Feature-Branches und Pull Requests in GitHub Enterprise anwenden
- Aussagekräftige Commit-Nachrichten nach der Conventional-Commits-Konvention schreiben

---

## Projektbeschreibung

In P01 wurde die Bibliotheksverwaltung als reines Java-Projekt entwickelt. In P02 wird das Projekt **auf Maven migriert** und mit einer vollständigen Test-Suite ausgestattet. Das Ziel: Jede fachliche Methode ist durch automatisierte Tests abgesichert, und die Codequalität wird durch statische Analyse überprüft.

Am Ende dieses Projekts liegt ein professionell strukturiertes Maven-Projekt vor, das als Grundlage für P03 (Spring Boot) dient.

---

## Lernziele im Detail

### Maven

Maven ist das Standard-Build-Tool für Java-Projekte bei Allianz Tech. Du lernst:

- **Projektstruktur**: `src/main/java`, `src/test/java`, `src/main/resources`
- **`pom.xml`**: `groupId`, `artifactId`, `version`, `dependencies`, `plugins`
- **Build-Lebenszyklus**: `mvn compile`, `mvn test`, `mvn package`, `mvn verify`
- **Dependency-Scopes**: `compile`, `test`, `provided`, `runtime`
- **Transitive Abhängigkeiten**: Warum zieht ein Dependency noch weitere nach sich?

### JUnit 5

- Unterschied zwischen JUnit 4 und JUnit 5 (Jupiter-API)
- Teststruktur: Arrange – Act – Assert
- Wichtige Annotationen: `@Test`, `@BeforeEach`, `@AfterEach`, `@BeforeAll`, `@AfterAll`, `@DisplayName`, `@Disabled`
- Parametrisierte Tests mit `@ParameterizedTest` und `@ValueSource` / `@CsvSource`
- Erwartete Exceptions testen mit `assertThrows()`
- Assertions: `assertEquals`, `assertTrue`, `assertNotNull`, `assertThrows`, `assertAll`

### Mockito

- Was ist ein Mock, was ist ein Stub, was ist ein Spy?
- `@Mock` und `@InjectMocks` mit `MockitoExtension`
- `when(...).thenReturn(...)` und `when(...).thenThrow(...)`
- Verifikation: `verify(mock).methode(...)`, `verifyNoMoreInteractions()`
- `ArgumentCaptor` zum Prüfen von Argumenten

---

## Aufgaben

### Aufgabe 1: Maven-Migration (ca. 3 Tage)

**Ziel**: Das P01-Projekt wird in eine Maven-Standardstruktur überführt.

1. Lege in IntelliJ ein neues Maven-Projekt an (`File → New Project → Maven`), GroupId: `ch.allianz.youngoitv`, ArtifactId: `bibliothek`, Version: `1.0-SNAPSHOT`.
2. Kopiere alle Quellklassen aus P01 in `src/main/java/ch/allianz/youngoitv/bibliothek/`.
3. Stelle sicher, dass `mvn compile` ohne Fehler durchläuft.
4. Committe den migrierten Stand auf einem Feature-Branch: `git checkout -b feature/maven-migration`.

### Aufgabe 2: JUnit 5 – Erste Tests (ca. 3 Tage)

**Ziel**: Alle Service-Klassen werden mit Unit-Tests abgedeckt.

Schreibe Tests für `BibliothekService` in `src/test/java/ch/allianz/youngoitv/bibliothek/service/BibliothekServiceTest.java`:

- `buchHinzufuegen_erfolgreich()` – prüft, dass ein neues Buch in der Liste ist
- `buchHinzufuegen_doppelteIsbn_wirftException()` – prüft, dass bei doppelter ISBN eine Exception geworfen wird
- `sucheNachTitel_findetTeilstring()` – Suche mit Kleinbuchstaben findet Buch mit Grossbuchstaben im Titel
- `sucheNachTitel_keineTreffer_gibtLeereListeZurueck()`
- `buchLoeschen_nichtAusgeliehen_erfolgreich()`
- `buchLoeschen_ausgeliehen_wirftException()`

Schreibe ausserdem parametrisierte Tests für die ISBN-Validierung:

```java
@ParameterizedTest
@ValueSource(strings = {"", "123", "978-3-16-148410-X", "abc-def-ghi-jkl-0"})
@DisplayName("Ungültige ISBNs werden abgewiesen")
void buchHinzufuegen_ungueltigeIsbn_wirftException(String ungueltigeIsbn) {
    Buch buch = new Buch(ungueltigeIsbn, "Testtitel", "Testautor", 2020);
    assertThrows(IllegalArgumentException.class,
            () -> bibliothekService.buchHinzufuegen(buch));
}
```

### Aufgabe 3: Mockito – Abhängigkeiten mocken (ca. 3 Tage)

**Ziel**: `AusleiheService` wird isoliert getestet, ohne echte Persistenz.

Der `AusleiheService` hat eine Abhängigkeit zu `Persistierbar`. Im Test soll diese Abhängigkeit gemockt werden:

```java
@ExtendWith(MockitoExtension.class)
class AusleiheServiceTest {

    @Mock
    private Persistierbar persistenzMock;

    @InjectMocks
    private AusleiheService ausleiheService;

    @BeforeEach
    void setUp() {
        // Kein echter Dateizugriff – der Mock antwortet mit einer leeren Liste
        when(persistenzMock.laden(anyString())).thenReturn(new ArrayList<>());
    }

    @Test
    @DisplayName("Ausleihe wird korrekt gespeichert")
    void buchAusleihen_verfuegbaresNuch_speichertAusleihe() {
        Buch buch = new Buch("978-3-16-148410-0", "Der Prozess", "Kafka", 1925);

        ausleiheService.ausleihen(buch, "Max Mustermann");

        assertTrue(buch.isAusgeliehen());
        verify(persistenzMock, times(1)).speichern(anyList(), anyString());
    }

    @Test
    @DisplayName("Rückgabe eines nicht ausgeliehenen Buchs wirft Exception")
    void buchZurueckgeben_nichtAusgeliehen_wirftException() {
        Buch buch = new Buch("978-3-16-148410-0", "Der Prozess", "Kafka", 1925);

        assertThrows(BuchNichtAusgiehenException.class,
                () -> ausleiheService.zurueckgeben(buch));
    }
}
```

### Aufgabe 4: JaCoCo – Testabdeckung messen (ca. 1 Tag)

**Ziel**: Testabdeckung wird automatisch gemessen und ein HTML-Report generiert.

Konfiguriere das JaCoCo-Plugin in der `pom.xml` (siehe Abschnitt unten). Führe dann aus:

```bash
mvn verify
```

Der Report liegt danach unter `target/site/jacoco/index.html`. Öffne ihn im Browser und identifiziere ungekürzte Methoden (rot markiert). Erhöhe die Testabdeckung, bis die Mindestanforderung erfüllt ist.

### Aufgabe 5: Checkstyle (ca. 1 Tag)

**Ziel**: Codestil wird maschinell geprüft.

Binde Checkstyle ein (siehe `pom.xml` unten) und lass den Build bei Verstössen fehlschlagen (`<failsOnError>true</failsOnError>`). Passe dann deinen Code an, bis `mvn checkstyle:check` grün ist.

Typische Checkstyle-Regeln:
- Zeilenlänge max. 120 Zeichen
- Keine öffentlichen Felder in Entitätsklassen
- Jede öffentliche Methode hat einen Javadoc-Kommentar
- Keine Magic Numbers (Zahlen direkt im Code ohne Konstante)

### Aufgabe 6: GitHub – Branches und Pull Requests (ca. 2 Tage)

**Ziel**: Professioneller Git-Workflow mit Feature-Branches.

Jede Aufgabe wird auf einem eigenen Branch entwickelt und per Pull Request in `main` gemergt:

```
main
├── feature/maven-migration
├── feature/junit-tests-bibliothekservice
├── feature/mockito-ausleiheservice
├── feature/jacoco-coverage
└── feature/checkstyle
```

**Workflow pro Feature-Branch:**
```bash
# Branch erstellen
git checkout -b feature/junit-tests-bibliothekservice

# Entwickeln und committen
git add src/test/java/...
git commit -m "test: add unit tests for BibliothekService"

# Branch pushen
git push -u origin feature/junit-tests-bibliothekservice

# Pull Request auf GitHub Enterprise erstellen
# → Beschreibung: Was wurde implementiert? Was wurde getestet?
# → Ausbilder als Reviewer hinzufügen
```

---

## `pom.xml` Beispielstruktur

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0
             http://maven.apache.org/xsd/maven-4.0.0.xsd">

    <modelVersion>4.0.0</modelVersion>

    <groupId>ch.allianz.youngoitv</groupId>
    <artifactId>bibliothek</artifactId>
    <version>1.0-SNAPSHOT</version>
    <packaging>jar</packaging>

    <properties>
        <java.version>21</java.version>
        <maven.compiler.source>${java.version}</maven.compiler.source>
        <maven.compiler.target>${java.version}</maven.compiler.target>
        <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>

        <!-- Dependency-Versionen zentral verwalten -->
        <junit.version>5.10.2</junit.version>
        <mockito.version>5.11.0</mockito.version>
        <jacoco.version>0.8.11</jacoco.version>
        <checkstyle.version>3.3.1</checkstyle.version>
    </properties>

    <dependencies>
        <!-- JUnit 5 -->
        <dependency>
            <groupId>org.junit.jupiter</groupId>
            <artifactId>junit-jupiter</artifactId>
            <version>${junit.version}</version>
            <scope>test</scope>
        </dependency>

        <!-- Mockito -->
        <dependency>
            <groupId>org.mockito</groupId>
            <artifactId>mockito-junit-jupiter</artifactId>
            <version>${mockito.version}</version>
            <scope>test</scope>
        </dependency>
    </dependencies>

    <build>
        <plugins>
            <!-- Compiler -->
            <plugin>
                <groupId>org.apache.maven.plugins</groupId>
                <artifactId>maven-compiler-plugin</artifactId>
                <version>3.12.1</version>
            </plugin>

            <!-- Surefire: JUnit 5 Tests ausführen -->
            <plugin>
                <groupId>org.apache.maven.plugins</groupId>
                <artifactId>maven-surefire-plugin</artifactId>
                <version>3.2.5</version>
            </plugin>

            <!-- JaCoCo: Testabdeckung -->
            <plugin>
                <groupId>org.jacoco</groupId>
                <artifactId>jacoco-maven-plugin</artifactId>
                <version>${jacoco.version}</version>
                <executions>
                    <execution>
                        <id>prepare-agent</id>
                        <goals>
                            <goal>prepare-agent</goal>
                        </goals>
                    </execution>
                    <execution>
                        <id>report</id>
                        <phase>verify</phase>
                        <goals>
                            <goal>report</goal>
                        </goals>
                    </execution>
                    <execution>
                        <id>check</id>
                        <phase>verify</phase>
                        <goals>
                            <goal>check</goal>
                        </goals>
                        <configuration>
                            <rules>
                                <rule>
                                    <element>BUNDLE</element>
                                    <limits>
                                        <limit>
                                            <counter>LINE</counter>
                                            <value>COVEREDRATIO</value>
                                            <!-- Build schlägt fehl, wenn < 80 % erreicht -->
                                            <minimum>0.80</minimum>
                                        </limit>
                                    </limits>
                                </rule>
                            </rules>
                        </configuration>
                    </execution>
                </executions>
            </plugin>

            <!-- Checkstyle -->
            <plugin>
                <groupId>org.apache.maven.plugins</groupId>
                <artifactId>maven-checkstyle-plugin</artifactId>
                <version>${checkstyle.version}</version>
                <configuration>
                    <!-- Googles Java Style Guide als Basis -->
                    <configLocation>google_checks.xml</configLocation>
                    <consoleOutput>true</consoleOutput>
                    <failsOnError>true</failsOnError>
                    <linkXRef>false</linkXRef>
                </configuration>
                <executions>
                    <execution>
                        <id>validate</id>
                        <phase>validate</phase>
                        <goals>
                            <goal>check</goal>
                        </goals>
                    </execution>
                </executions>
            </plugin>
        </plugins>
    </build>
</project>
```

---

## Mindestanforderungen für Tests

| Anforderung                                         | Schwellenwert         |
|-----------------------------------------------------|-----------------------|
| Zeilenabdeckung (JaCoCo line coverage)              | >= 80 %               |
| Zweigabdeckung (branch coverage)                    | >= 70 %               |
| Alle `public`-Methoden der Service-Klassen          | mind. 1 positiver Test |
| Alle fachlichen Fehlerfälle (Exceptions)            | mind. 1 negativer Test |
| Parametrisierte Tests für Validierungslogik         | mind. 1 `@ParameterizedTest` |
| Mockito-Einsatz                                     | mind. 1 gemockte Abhängigkeit |

### Was ist ein guter Unit-Test?

Ein guter Unit-Test folgt dem **AAA-Muster**:

```java
@Test
@DisplayName("Suche nach Titel ignoriert Gross-/Kleinschreibung")
void sucheNachTitel_caseInsensitive_findetBuch() {
    // ARRANGE – Ausgangszustand herstellen
    BibliothekService service = new BibliothekService();
    service.buchHinzufuegen(new Buch("978-0-13-468599-1",
            "Clean Code", "Robert Martin", 2008));

    // ACT – Methode unter Test aufrufen
    List<Buch> ergebnis = service.sucheNachTitel("clean code");

    // ASSERT – Ergebnis prüfen
    assertAll(
        () -> assertEquals(1, ergebnis.size()),
        () -> assertEquals("Clean Code", ergebnis.get(0).getTitel())
    );
}
```

**Schlechte Testmethoden erkennen:**
- Testname ist `test1()` oder `testBuch()` – nichtssagend
- Mehrere unabhängige Aspekte in einem Test
- Keine Assertions
- Test testet privaten Zustand direkt (via Reflection) statt öffentliche API

---

## GitHub: Commit-Konventionen und Branching

### Conventional Commits

Bei Allianz Tech gilt die [Conventional Commits](https://www.conventionalcommits.org/)-Konvention. Commit-Nachrichten haben das Format:

```
<typ>(<scope>): <kurze Beschreibung>

[optionaler längerer Text]

[optionale Footer, z. B. BREAKING CHANGE: ...]
```

**Typen:**

| Typ        | Bedeutung                                           |
|------------|-----------------------------------------------------|
| `feat`     | Neues Feature                                       |
| `fix`      | Fehlerbehebung                                      |
| `test`     | Tests hinzugefügt oder geändert                     |
| `refactor` | Code umstrukturiert, ohne fachliche Änderung        |
| `chore`    | Build-Konfiguration, Dependencies, CI               |
| `docs`     | Dokumentation                                       |
| `style`    | Formatierung, Checkstyle-Korrekturen                |

**Beispiele:**
```
feat(bibliothek): add ISBN validation in BibliothekService
test(ausleihe): add unit tests for AusleiheService with Mockito
chore(maven): add JaCoCo plugin and set 80% coverage threshold
fix(persistenz): handle missing CSV file on first startup
style: fix Checkstyle violations in model classes
```

### Branching-Strategie

```
main  ← stabil, alle PRs werden hierhin gemergt
│
├── feature/maven-migration
├── feature/junit-tests
├── feature/mockito-tests
├── feature/jacoco
└── feature/checkstyle
```

**Regeln:**
- Direkter Push auf `main` ist nicht erlaubt
- Jeder Feature-Branch wird per Pull Request gemergt
- Ein PR braucht mindestens eine Reviewer-Freigabe (Ausbilder)
- Der Branch wird nach dem Merge gelöscht

### Pull-Request-Vorlage

Beschreibe jeden PR nach diesem Schema:

```
## Was wurde implementiert?
Unit-Tests für BibliothekService: 8 Tests, alle grün.

## Testabdeckung
JaCoCo-Report: 87 % Zeilenabdeckung (Ziel: 80 %)

## Offene Punkte / bekannte Einschränkungen
- EBook-Klasse hat noch keine Tests (folgt in separatem PR)

## Checkliste
- [x] mvn verify läuft ohne Fehler
- [x] Checkstyle: keine Verstösse
- [x] Commit-Nachrichten folgen Conventional Commits
```

---

## Bewertungskriterien

| Kriterium                          | Gewichtung | Beschreibung                                                          |
|------------------------------------|------------|-----------------------------------------------------------------------|
| Maven-Struktur und `pom.xml`       | 20 %       | Korrekte Projektstruktur, Versionen in Properties, alle Plugins       |
| JUnit-5-Tests Qualität             | 25 %       | AAA-Muster, sprechende Namen, sinnvolle Assertions                    |
| Mockito-Einsatz                    | 20 %       | Korrekte Isolation von Abhängigkeiten                                 |
| Testabdeckung (JaCoCo)             | 20 %       | >= 80 % Zeilenabdeckung, Report vorhanden                             |
| Checkstyle                         | 5 %        | `mvn verify` läuft durch, keine Checkstyle-Fehler                    |
| Git-Workflow                       | 10 %       | Feature-Branches, PRs, Conventional Commits                           |

---

## Tipps und Hinweise

**Teste das Verhalten, nicht die Implementierung.** Ein Test der prüft, dass `buecher.size() == 1` ist, ist fragil. Besser: Prüfe, dass `sucheNachTitel("Kafka")` das richtige Buch zurückgibt.

**Benenne Tests so, dass der Testname die Fehlermeldung ist.** Wenn ein Test mit dem Namen `buchHinzufuegen_doppelteIsbn_wirftIllegalArgumentException` fehlschlägt, weisst du sofort was kaputt ist, ohne den Code zu lesen.

**Starte mit dem einfachsten Test.** Schreibe zuerst den Happy Path, dann die Fehlerfälle. Lass den Build zwischen jedem neuen Test laufen.

**`mvn dependency:tree`** zeigt alle transitiven Abhängigkeiten – hilfreich, wenn unerwartete Bibliotheken auftauchen.

**JaCoCo misst nicht die Qualität deiner Tests**, nur ob Code-Zeilen ausgeführt wurden. 80 % Abdeckung mit schlechten Tests ist wertlos. Konzentriere dich auf sinnvolle Assertions.

---

## Nächster Schritt

Wenn dieses Projekt abgenommen wurde, geht es weiter mit **[P03 – Spring Boot REST API](../P03_spring-boot-api/README.md)**: Die Bibliotheksverwaltung wird von einer Konsolenanwendung zu einem vollständigen Webservice umgebaut.
