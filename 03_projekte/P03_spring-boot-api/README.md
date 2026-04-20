# P03 – Spring Boot REST API: Bibliothek als Webservice

| Attribut            | Wert                                                  |
|---------------------|-------------------------------------------------------|
| Projekt-ID          | P03                                                   |
| Lehrjahr            | 1.–2. Lehrjahr                                        |
| Schwierigkeitsgrad  | Fortgeschrittener                                     |
| Geschätzter Aufwand | 4–5 Wochen                                            |
| Voraussetzungen     | P02 abgeschlossen, Grundverständnis HTTP              |
| Vorgänger-Projekt   | P02 – Maven & Testing                                 |
| Folge-Projekt       | P04 – CI/CD Pipeline                                  |

---

## Lernziele

Nach Abschluss dieses Projekts kannst du:

- Ein Spring Boot 3.x-Projekt mit Spring Initializr anlegen und die Projektstruktur erklären
- REST-Prinzipien (Ressourcen, HTTP-Methoden, Statuscodes, Zustandslosigkeit) erklären und anwenden
- Entitäten mit Spring Data JPA modellieren und mit einer Datenbank persistieren
- Die Schichten einer Spring-Boot-Anwendung korrekt aufteilen: Controller → Service → Repository
- DTOs (Data Transfer Objects) einsetzen und den Unterschied zur Entität erklären
- Eine einheitliche Fehlerbehandlung mit `@ControllerAdvice` implementieren
- Eine REST-API mit Springdoc/OpenAPI dokumentieren
- Integrationstests mit `MockMvc` und `@SpringBootTest` schreiben
- Die Anwendung von H2 (In-Memory) auf PostgreSQL umstellen

---

## REST-Grundlagen

Bevor du anfängst, lies folgende Konzepte durch und halte in eigenen Worten fest, was sie bedeuten:

| Konzept              | Beschreibung                                                                               |
|----------------------|--------------------------------------------------------------------------------------------|
| Ressource            | Ein Objekt, über das die API spricht (z. B. ein Buch, ein Autor)                          |
| URI                  | Eindeutige Adresse einer Ressource (`/api/buecher/978-3-16-148410-0`)                     |
| HTTP-Methoden        | `GET` lesen, `POST` anlegen, `PUT` ersetzen, `PATCH` teilweise ändern, `DELETE` löschen  |
| Statuscodes          | 200 OK, 201 Created, 204 No Content, 400 Bad Request, 404 Not Found, 409 Conflict         |
| Idempotenz           | Mehrfaches Ausführen der gleichen Operation ändert nichts am Ergebnis (z. B. `PUT`)       |
| Zustandslosigkeit    | Jede Anfrage enthält alle Informationen – der Server merkt sich keine Session              |

---

## API-Design

### Ressourcen

Die API verwaltet drei Ressourcen: **Bücher**, **Autoren** und **Ausleihen**.

### Basis-URL

```
http://localhost:8080/api
```

### Endpunkte: Bücher

| Methode | Pfad                          | Beschreibung                                 | Request-Body      | Erfolgs-Status |
|---------|-------------------------------|----------------------------------------------|-------------------|----------------|
| GET     | `/api/buecher`                | Alle Bücher abrufen (paginiert)              | –                 | 200            |
| GET     | `/api/buecher/{isbn}`         | Einzelnes Buch per ISBN abrufen              | –                 | 200            |
| GET     | `/api/buecher?titel={suche}`  | Bücher nach Titel filtern                    | –                 | 200            |
| POST    | `/api/buecher`                | Neues Buch anlegen                           | `BuchAnfrageDto`  | 201            |
| PUT     | `/api/buecher/{isbn}`         | Buch vollständig ersetzen                    | `BuchAnfrageDto`  | 200            |
| DELETE  | `/api/buecher/{isbn}`         | Buch löschen (nur wenn nicht ausgeliehen)    | –                 | 204            |

### Endpunkte: Autoren

| Methode | Pfad                          | Beschreibung                                 | Request-Body        | Erfolgs-Status |
|---------|-------------------------------|----------------------------------------------|---------------------|----------------|
| GET     | `/api/autoren`                | Alle Autoren abrufen                         | –                   | 200            |
| GET     | `/api/autoren/{id}`           | Einzelnen Autor abrufen                      | –                   | 200            |
| POST    | `/api/autoren`                | Neuen Autor anlegen                          | `AutorAnfrageDto`   | 201            |
| PUT     | `/api/autoren/{id}`           | Autor aktualisieren                          | `AutorAnfrageDto`   | 200            |
| DELETE  | `/api/autoren/{id}`           | Autor löschen (nur wenn keine Bücher)        | –                   | 204            |

### Endpunkte: Ausleihen

| Methode | Pfad                          | Beschreibung                                 | Request-Body          | Erfolgs-Status |
|---------|-------------------------------|----------------------------------------------|-----------------------|----------------|
| GET     | `/api/ausleihen`              | Alle aktiven Ausleihen                       | –                     | 200            |
| GET     | `/api/ausleihen/{id}`         | Einzelne Ausleihe                            | –                     | 200            |
| POST    | `/api/ausleihen`              | Buch ausleihen                               | `AusleiheAnfrageDto`  | 201            |
| PUT     | `/api/ausleihen/{id}/rueckgabe` | Buch zurückgeben                           | –                     | 200            |

### Request/Response-Beispiele

**POST `/api/buecher` – Buch anlegen**

Request:
```json
{
  "isbn": "978-3-16-148410-0",
  "titel": "Der Prozess",
  "erscheinungsjahr": 1925,
  "autorId": 1
}
```

Response (201 Created):
```json
{
  "isbn": "978-3-16-148410-0",
  "titel": "Der Prozess",
  "erscheinungsjahr": 1925,
  "ausgeliehen": false,
  "autor": {
    "id": 1,
    "vorname": "Franz",
    "nachname": "Kafka"
  }
}
```

**POST `/api/ausleihen` – Buch ausleihen**

Request:
```json
{
  "buchIsbn": "978-3-16-148410-0",
  "lesername": "Max Mustermann",
  "leserEmail": "max.mustermann@example.com"
}
```

Response (201 Created):
```json
{
  "id": 42,
  "buch": {
    "isbn": "978-3-16-148410-0",
    "titel": "Der Prozess"
  },
  "lesername": "Max Mustermann",
  "ausleihdatum": "2026-04-16",
  "rueckgabedatum": null,
  "status": "AUSGELIEHEN"
}
```

**GET `/api/buecher/978-3-16-148410-0` – Buch bereits ausgeliehen**

Response (200 OK):
```json
{
  "isbn": "978-3-16-148410-0",
  "titel": "Der Prozess",
  "erscheinungsjahr": 1925,
  "ausgeliehen": true,
  "autor": {
    "id": 1,
    "vorname": "Franz",
    "nachname": "Kafka"
  }
}
```

**POST `/api/ausleihen` – Buch bereits ausgeliehen**

Response (409 Conflict):
```json
{
  "status": 409,
  "fehler": "Conflict",
  "nachricht": "Das Buch mit ISBN 978-3-16-148410-0 ist bereits ausgeliehen.",
  "zeitstempel": "2026-04-16T10:23:00"
}
```

**GET `/api/buecher/000-0-00-000000-0` – Buch nicht gefunden**

Response (404 Not Found):
```json
{
  "status": 404,
  "fehler": "Not Found",
  "nachricht": "Kein Buch mit ISBN 000-0-00-000000-0 gefunden.",
  "zeitstempel": "2026-04-16T10:24:00"
}
```

---

## Aufgaben

### Aufgabe 1: Projekt anlegen mit Spring Initializr (0,5 Tage)

Gehe auf [start.spring.io](https://start.spring.io) (oder das interne Äquivalent) und wähle:

- **Project**: Maven
- **Language**: Java
- **Spring Boot**: 3.x (aktuellste stabile Version)
- **Group**: `ch.allianz.youngoitv`
- **Artifact**: `bibliothek-api`
- **Java**: 21
- **Dependencies**: Spring Web, Spring Data JPA, H2 Database, Validation, Springdoc OpenAPI

Importiere das Projekt in IntelliJ und starte es einmal (`mvn spring-boot:run`). Die Konsolenausgabe sollte mit `Started BibliothekApiApplication` enden.

### Aufgabe 2: Entitäten und Datenbankschema (ca. 3 Tage)

Lege die JPA-Entitäten unter `ch.allianz.youngoitv.bibliothek.model` an:

```java
@Entity
@Table(name = "buecher")
public class Buch {

    @Id
    @Column(name = "isbn", length = 17, nullable = false, unique = true)
    private String isbn;

    @Column(nullable = false)
    private String titel;

    @Column(name = "erscheinungsjahr", nullable = false)
    private int erscheinungsjahr;

    @Column(name = "ausgeliehen", nullable = false)
    private boolean ausgeliehen = false;

    @ManyToOne(fetch = FetchType.LAZY)
    @JoinColumn(name = "autor_id", nullable = false)
    private Autor autor;

    @OneToMany(mappedBy = "buch", cascade = CascadeType.ALL)
    private List<Ausleihe> ausleihen = new ArrayList<>();

    // Konstruktoren, Getter, Setter ...
}
```

```java
@Entity
@Table(name = "autoren")
public class Autor {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(nullable = false)
    private String vorname;

    @Column(nullable = false)
    private String nachname;

    @OneToMany(mappedBy = "autor")
    private List<Buch> buecher = new ArrayList<>();
}
```

```java
@Entity
@Table(name = "ausleihen")
public class Ausleihe {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @ManyToOne(fetch = FetchType.LAZY)
    @JoinColumn(name = "isbn", nullable = false)
    private Buch buch;

    @Column(nullable = false)
    private String lesername;

    @Column(name = "leser_email")
    private String leserEmail;

    @Column(name = "ausleihdatum", nullable = false)
    private LocalDate ausleihdatum;

    @Column(name = "rueckgabedatum")
    private LocalDate rueckgabedatum;

    @Enumerated(EnumType.STRING)
    @Column(nullable = false)
    private AusleiheStatus status;
}
```

Erstelle das Enum `AusleiheStatus` mit den Werten `AUSGELIEHEN` und `ZURUECKGEGEBEN`.

Konfiguriere H2 in `src/main/resources/application.properties`:

```properties
spring.datasource.url=jdbc:h2:mem:bibliothek
spring.datasource.driver-class-name=org.h2.Driver
spring.datasource.username=sa
spring.datasource.password=
spring.jpa.database-platform=org.hibernate.dialect.H2Dialect
spring.jpa.hibernate.ddl-auto=create-drop
spring.h2.console.enabled=true
spring.h2.console.path=/h2-console
```

Starte die Anwendung und öffne `http://localhost:8080/h2-console` – du solltest die Tabellen sehen.

### Aufgabe 3: Repository-Schicht (ca. 1 Tag)

Lege Interfaces unter `ch.allianz.youngoitv.bibliothek.repository` an. Spring Data JPA generiert die Implementierung automatisch:

```java
public interface BuchRepository extends JpaRepository<Buch, String> {

    List<Buch> findByTitelContainingIgnoreCase(String titel);

    List<Buch> findByAutorId(Long autorId);

    boolean existsByIsbnAndAusgeliehenTrue(String isbn);
}
```

```java
public interface AutorRepository extends JpaRepository<Autor, Long> {
    boolean existsByVornameAndNachname(String vorname, String nachname);
}
```

```java
public interface AusleiheRepository extends JpaRepository<Ausleihe, Long> {

    List<Ausleihe> findByStatus(AusleiheStatus status);

    Optional<Ausleihe> findByBuchIsbnAndStatus(String isbn, AusleiheStatus status);
}
```

### Aufgabe 4: DTOs anlegen (ca. 1 Tag)

DTOs (Data Transfer Objects) trennen das interne Domänenmodell von der API. Niemals eine JPA-Entität direkt als Request/Response verwenden!

```java
// Request-DTO: Eingehende Daten beim Anlegen eines Buchs
public record BuchAnfrageDto(
    @NotBlank(message = "ISBN darf nicht leer sein")
    @Pattern(regexp = "\\d{3}-\\d-\\d{2}-\\d{6}-\\d",
             message = "ISBN muss dem Format 978-X-XX-XXXXXX-X entsprechen")
    String isbn,

    @NotBlank(message = "Titel darf nicht leer sein")
    @Size(max = 255)
    String titel,

    @Min(value = 1000, message = "Erscheinungsjahr muss vierstellig sein")
    @Max(value = 2100)
    int erscheinungsjahr,

    @NotNull(message = "Autor-ID muss angegeben werden")
    Long autorId
) {}

// Response-DTO: Ausgehende Daten
public record BuchAntwortDto(
    String isbn,
    String titel,
    int erscheinungsjahr,
    boolean ausgeliehen,
    AutorKurzDto autor
) {}

public record AutorKurzDto(Long id, String vorname, String nachname) {}
```

Schreibe einen `BuchMapper` (oder nutze MapStruct), der zwischen `Buch` und `BuchAntwortDto` umwandelt:

```java
@Component
public class BuchMapper {

    public BuchAntwortDto zuDto(Buch buch) {
        AutorKurzDto autorDto = new AutorKurzDto(
            buch.getAutor().getId(),
            buch.getAutor().getVorname(),
            buch.getAutor().getNachname()
        );
        return new BuchAntwortDto(
            buch.getIsbn(),
            buch.getTitel(),
            buch.getErscheinungsjahr(),
            buch.isAusgeliehen(),
            autorDto
        );
    }
}
```

### Aufgabe 5: Service-Schicht (ca. 4 Tage)

Die Service-Schicht enthält die fachliche Logik und Transaktionsverwaltung:

```java
@Service
@Transactional
public class BuchService {

    private final BuchRepository buchRepository;
    private final AutorRepository autorRepository;
    private final BuchMapper buchMapper;

    public BuchService(BuchRepository buchRepository,
                       AutorRepository autorRepository,
                       BuchMapper buchMapper) {
        this.buchRepository = buchRepository;
        this.autorRepository = autorRepository;
        this.buchMapper = buchMapper;
    }

    @Transactional(readOnly = true)
    public List<BuchAntwortDto> alleBuecher() {
        return buchRepository.findAll().stream()
                .map(buchMapper::zuDto)
                .toList();
    }

    @Transactional(readOnly = true)
    public BuchAntwortDto buchPerIsbn(String isbn) {
        return buchRepository.findById(isbn)
                .map(buchMapper::zuDto)
                .orElseThrow(() -> new BuchNichtGefundenException(isbn));
    }

    public BuchAntwortDto buchAnlegen(BuchAnfrageDto dto) {
        if (buchRepository.existsById(dto.isbn())) {
            throw new BuchBereitsVorhandenException(dto.isbn());
        }
        Autor autor = autorRepository.findById(dto.autorId())
                .orElseThrow(() -> new AutorNichtGefundenException(dto.autorId()));

        Buch buch = new Buch(dto.isbn(), dto.titel(), dto.erscheinungsjahr(), autor);
        return buchMapper.zuDto(buchRepository.save(buch));
    }

    public void buchLoeschen(String isbn) {
        Buch buch = buchRepository.findById(isbn)
                .orElseThrow(() -> new BuchNichtGefundenException(isbn));
        if (buch.isAusgeliehen()) {
            throw new BuchIstAusgiehenException(isbn);
        }
        buchRepository.delete(buch);
    }
}
```

### Aufgabe 6: REST-Controller (ca. 2 Tage)

```java
@RestController
@RequestMapping("/api/buecher")
public class BuchController {

    private final BuchService buchService;

    public BuchController(BuchService buchService) {
        this.buchService = buchService;
    }

    @GetMapping
    public ResponseEntity<List<BuchAntwortDto>> alleBuecher(
            @RequestParam(required = false) String titel) {
        if (titel != null && !titel.isBlank()) {
            return ResponseEntity.ok(buchService.sucheNachTitel(titel));
        }
        return ResponseEntity.ok(buchService.alleBuecher());
    }

    @GetMapping("/{isbn}")
    public ResponseEntity<BuchAntwortDto> buchPerIsbn(@PathVariable String isbn) {
        return ResponseEntity.ok(buchService.buchPerIsbn(isbn));
    }

    @PostMapping
    public ResponseEntity<BuchAntwortDto> buchAnlegen(
            @Valid @RequestBody BuchAnfrageDto dto) {
        BuchAntwortDto ergebnis = buchService.buchAnlegen(dto);
        URI location = URI.create("/api/buecher/" + ergebnis.isbn());
        return ResponseEntity.created(location).body(ergebnis);
    }

    @PutMapping("/{isbn}")
    public ResponseEntity<BuchAntwortDto> buchAktualisieren(
            @PathVariable String isbn,
            @Valid @RequestBody BuchAnfrageDto dto) {
        return ResponseEntity.ok(buchService.buchAktualisieren(isbn, dto));
    }

    @DeleteMapping("/{isbn}")
    public ResponseEntity<Void> buchLoeschen(@PathVariable String isbn) {
        buchService.buchLoeschen(isbn);
        return ResponseEntity.noContent().build();
    }
}
```

### Aufgabe 7: Globale Fehlerbehandlung (ca. 1 Tag)

Ohne zentrale Fehlerbehandlung gibt Spring bei nicht gefundenen Ressourcen einen unstrukturierten 500er zurück. Erstelle einen `GlobalExceptionHandler`:

```java
@RestControllerAdvice
public class GlobalExceptionHandler {

    @ExceptionHandler(BuchNichtGefundenException.class)
    public ResponseEntity<FehlerAntwortDto> handleBuchNichtGefunden(
            BuchNichtGefundenException ex) {
        FehlerAntwortDto fehler = new FehlerAntwortDto(
            HttpStatus.NOT_FOUND.value(),
            "Not Found",
            ex.getMessage(),
            LocalDateTime.now()
        );
        return ResponseEntity.status(HttpStatus.NOT_FOUND).body(fehler);
    }

    @ExceptionHandler(BuchBereitsVorhandenException.class)
    public ResponseEntity<FehlerAntwortDto> handleBuchBereitsVorhanden(
            BuchBereitsVorhandenException ex) {
        FehlerAntwortDto fehler = new FehlerAntwortDto(
            HttpStatus.CONFLICT.value(),
            "Conflict",
            ex.getMessage(),
            LocalDateTime.now()
        );
        return ResponseEntity.status(HttpStatus.CONFLICT).body(fehler);
    }

    @ExceptionHandler(MethodArgumentNotValidException.class)
    public ResponseEntity<FehlerAntwortDto> handleValidierungsfehler(
            MethodArgumentNotValidException ex) {
        String nachricht = ex.getBindingResult().getFieldErrors().stream()
                .map(fe -> fe.getField() + ": " + fe.getDefaultMessage())
                .collect(Collectors.joining(", "));
        FehlerAntwortDto fehler = new FehlerAntwortDto(
            HttpStatus.BAD_REQUEST.value(),
            "Bad Request",
            nachricht,
            LocalDateTime.now()
        );
        return ResponseEntity.badRequest().body(fehler);
    }
}
```

Lege das DTO an:

```java
public record FehlerAntwortDto(
    int status,
    String fehler,
    String nachricht,
    LocalDateTime zeitstempel
) {}
```

### Aufgabe 8: API-Dokumentation mit Springdoc/OpenAPI (ca. 0,5 Tage)

Füge die Springdoc-Dependency zur `pom.xml` hinzu:

```xml
<dependency>
    <groupId>org.springdoc</groupId>
    <artifactId>springdoc-openapi-starter-webmvc-ui</artifactId>
    <version>2.3.0</version>
</dependency>
```

Starte die Anwendung und öffne `http://localhost:8080/swagger-ui.html`. Alle Endpoints sind sofort dokumentiert. Ergänze Beschreibungen mit Annotationen:

```java
@Operation(summary = "Buch per ISBN abrufen",
           description = "Gibt ein einzelnes Buch anhand der ISBN zurück.")
@ApiResponse(responseCode = "200", description = "Buch gefunden")
@ApiResponse(responseCode = "404", description = "Kein Buch mit dieser ISBN")
@GetMapping("/{isbn}")
public ResponseEntity<BuchAntwortDto> buchPerIsbn(@PathVariable String isbn) { ... }
```

### Aufgabe 9: Integrationstests mit MockMvc (ca. 3 Tage)

Integrationstests starten den gesamten Spring-Kontext und testen die HTTP-Schicht:

```java
@SpringBootTest
@AutoConfigureMockMvc
@Transactional
class BuchControllerIntegrationTest {

    @Autowired
    private MockMvc mockMvc;

    @Autowired
    private ObjectMapper objectMapper;

    @Autowired
    private AutorRepository autorRepository;

    private Autor testAutor;

    @BeforeEach
    void setUp() {
        testAutor = autorRepository.save(new Autor("Franz", "Kafka"));
    }

    @Test
    @DisplayName("POST /api/buecher legt neues Buch an und gibt 201 zurück")
    void buchAnlegen_gueltigeDaten_gibt201Zurueck() throws Exception {
        BuchAnfrageDto dto = new BuchAnfrageDto(
            "978-3-16-148410-0", "Der Prozess", 1925, testAutor.getId());

        mockMvc.perform(post("/api/buecher")
                .contentType(MediaType.APPLICATION_JSON)
                .content(objectMapper.writeValueAsString(dto)))
            .andExpect(status().isCreated())
            .andExpect(jsonPath("$.isbn").value("978-3-16-148410-0"))
            .andExpect(jsonPath("$.titel").value("Der Prozess"))
            .andExpect(jsonPath("$.ausgeliehen").value(false))
            .andExpect(header().string("Location",
                containsString("/api/buecher/978-3-16-148410-0")));
    }

    @Test
    @DisplayName("GET /api/buecher/{isbn} gibt 404 zurück wenn Buch nicht existiert")
    void buchPerIsbn_nichtVorhanden_gibt404Zurueck() throws Exception {
        mockMvc.perform(get("/api/buecher/000-0-00-000000-0"))
            .andExpect(status().isNotFound())
            .andExpect(jsonPath("$.status").value(404))
            .andExpect(jsonPath("$.nachricht").exists());
    }

    @Test
    @DisplayName("POST /api/buecher gibt 409 zurück bei doppelter ISBN")
    void buchAnlegen_doppelteIsbn_gibt409Zurueck() throws Exception {
        BuchAnfrageDto dto = new BuchAnfrageDto(
            "978-3-16-148410-0", "Der Prozess", 1925, testAutor.getId());

        // Erst anlegen
        mockMvc.perform(post("/api/buecher")
                .contentType(MediaType.APPLICATION_JSON)
                .content(objectMapper.writeValueAsString(dto)))
            .andExpect(status().isCreated());

        // Nochmals anlegen → Konflikt
        mockMvc.perform(post("/api/buecher")
                .contentType(MediaType.APPLICATION_JSON)
                .content(objectMapper.writeValueAsString(dto)))
            .andExpect(status().isConflict());
    }
}
```

### Aufgabe 10: Migration zu PostgreSQL (optional, ca. 1 Tag)

Wenn Grundfunktionalität steht, ersetze H2 durch PostgreSQL. Starte PostgreSQL lokal via Docker:

```bash
docker run --name bibliothek-db \
  -e POSTGRES_DB=bibliothek \
  -e POSTGRES_USER=bibliothek \
  -e POSTGRES_PASSWORD=geheim \
  -p 5432:5432 \
  -d postgres:16
```

Ändere `application.properties`:

```properties
spring.datasource.url=jdbc:postgresql://localhost:5432/bibliothek
spring.datasource.driver-class-name=org.postgresql.Driver
spring.datasource.username=bibliothek
spring.datasource.password=geheim
spring.jpa.database-platform=org.hibernate.dialect.PostgreSQLDialect
spring.jpa.hibernate.ddl-auto=update
```

Füge den PostgreSQL-Treiber zur `pom.xml` hinzu:

```xml
<dependency>
    <groupId>org.postgresql</groupId>
    <artifactId>postgresql</artifactId>
    <scope>runtime</scope>
</dependency>
```

---

## Projektstruktur

```
bibliothek-api/
├── src/
│   ├── main/
│   │   ├── java/ch/allianz/youngoitv/bibliothek/
│   │   │   ├── BibliothekApiApplication.java
│   │   │   ├── controller/
│   │   │   │   ├── BuchController.java
│   │   │   │   ├── AutorController.java
│   │   │   │   └── AusleiheController.java
│   │   │   ├── service/
│   │   │   │   ├── BuchService.java
│   │   │   │   ├── AutorService.java
│   │   │   │   └── AusleiheService.java
│   │   │   ├── repository/
│   │   │   │   ├── BuchRepository.java
│   │   │   │   ├── AutorRepository.java
│   │   │   │   └── AusleiheRepository.java
│   │   │   ├── model/
│   │   │   │   ├── Buch.java
│   │   │   │   ├── Autor.java
│   │   │   │   ├── Ausleihe.java
│   │   │   │   └── AusleiheStatus.java
│   │   │   ├── dto/
│   │   │   │   ├── BuchAnfrageDto.java
│   │   │   │   ├── BuchAntwortDto.java
│   │   │   │   ├── AutorAnfrageDto.java
│   │   │   │   ├── AutorAntwortDto.java
│   │   │   │   ├── AusleiheAnfrageDto.java
│   │   │   │   ├── AusleiheAntwortDto.java
│   │   │   │   └── FehlerAntwortDto.java
│   │   │   ├── mapper/
│   │   │   │   ├── BuchMapper.java
│   │   │   │   └── AusleiheMapper.java
│   │   │   └── exception/
│   │   │       ├── BuchNichtGefundenException.java
│   │   │       ├── BuchBereitsVorhandenException.java
│   │   │       ├── BuchIstAusgiehenException.java
│   │   │       ├── AutorNichtGefundenException.java
│   │   │       └── GlobalExceptionHandler.java
│   │   └── resources/
│   │       ├── application.properties
│   │       └── application-postgres.properties
│   └── test/
│       └── java/ch/allianz/youngoitv/bibliothek/
│           ├── controller/
│           │   └── BuchControllerIntegrationTest.java
│           └── service/
│               ├── BuchServiceTest.java
│               └── AusleiheServiceTest.java
└── pom.xml
```

---

## Bewertungskriterien

| Kriterium                          | Gewichtung | Beschreibung                                                              |
|------------------------------------|------------|---------------------------------------------------------------------------|
| API-Design                         | 20 %       | Korrekte HTTP-Methoden, Statuscodes, RESTful URIs                         |
| Schichtenarchitektur               | 20 %       | Saubere Trennung Controller / Service / Repository, keine Logik im Controller |
| DTO-Einsatz                        | 10 %       | Keine Entitäten in der API-Schnittstelle                                  |
| Fehlerbehandlung                   | 15 %       | `@ControllerAdvice`, einheitliches Fehlerformat, alle Fehlerfälle abgedeckt |
| Tests                              | 20 %       | Integrationstests mit MockMvc, Servicetests mit Mockito                   |
| API-Dokumentation                  | 10 %       | Swagger UI erreichbar, alle Endpoints mit Beschreibung                    |
| Code-Qualität & Git                | 5 %        | Conventional Commits, Feature-Branches, `mvn verify` grün                |

---

## Tipps und Hinweise

**Spring Boot konfiguriert vieles automatisch (Auto-Configuration).** Wenn du eine Dependency hinzufügst (z. B. H2), erkennt Spring Boot diese und konfiguriert die DataSource automatisch. Du musst nicht jede Bean manuell anlegen – aber du solltest verstehen, was im Hintergrund passiert.

**`@Transactional(readOnly = true)`** bei reinen Lesemethoden – das ist eine Performance-Optimierung und signalisiert ausserdem die Absicht im Code.

**Vermeide bidirektionale JPA-Beziehungen zunächst.** Sie führen leicht zu `StackOverflowError` durch zyklische `toString()`-Aufrufe. Nutze `@JsonIgnore` oder – besser – konvertiere sofort zu DTOs, bevor das Objekt die Service-Schicht verlässt.

**Teste APIs mit curl oder Postman.** Bevor du Tests schreibst, teste Endpoints manuell. Ein funktionierender manueller Test macht das Schreiben des automatisierten Tests einfacher.

**`@SpringBootTest` ist langsam.** Für reine Service-Logik schreibe plain JUnit/Mockito-Tests ohne Spring-Kontext (`@ExtendWith(MockitoExtension.class)`). Integrationstests mit `@SpringBootTest` nur für die Controller-Schicht.

---

## Nächster Schritt

Wenn dieses Projekt abgenommen wurde, geht es weiter mit **[P04 – CI/CD Pipeline](../P04_cicd-integration/README.md)**: Die Spring-Boot-Anwendung bekommt eine vollautomatische Build- und Deployment-Pipeline mit Jenkins und JFrog Artifactory.
