# Coding Standards & Conventions

**Zielgruppe:** Alle Entwickler im Team, insbesondere neue Auszubildende
**Letzte Aktualisierung:** April 2026
**Basis:** Google Java Style Guide, angepasst für Allianz Tech

---

## Inhaltsverzeichnis

1. [Java Code Style](#1-java-code-style)
2. [Javadoc](#2-javadoc)
3. [Exception Handling](#3-exception-handling)
4. [Logging](#4-logging)
5. [Git Conventions](#5-git-conventions)
6. [Maven & Dependency Management](#6-maven--dependency-management)
7. [Code-Review-Etikette](#7-code-review-etikette)

---

## 1. Java Code Style

### 1.1 Namenskonventionen

Konsistente Benennung macht Code lesbar, ohne Kommentare zu benötigen. Halte dich strikt an folgende Regeln:

#### Klassen und Interfaces

- **Stil:** PascalCase (UpperCamelCase)
- **Regel:** Substantive oder Substantivphrasen verwenden
- **Interfaces:** Dürfen auch Adjektive sein

```java
// Gut
public class CustomerOrderService { }
public class PaymentProcessor { }
public interface Serializable { }
public interface OrderRepository { }

// Schlecht
public class customerOrderService { }  // kein PascalCase
public class Proc { }                  // zu kurz, kein aussagekräftiger Name
public class DoTheThing { }           // Verb statt Substantiv
```

#### Methoden

- **Stil:** camelCase (lowerCamelCase)
- **Regel:** Verben oder Verbphrasen verwenden

```java
// Gut
public void processPayment(Payment payment) { }
public List<Order> findOrdersByCustomerId(Long customerId) { }
public boolean isOrderValid(Order order) { }
public String formatCurrency(BigDecimal amount) { }

// Schlecht
public void PaymentProcess() { }         // PascalCase für Methoden
public List<Order> orders() { }          // kein Verb
public boolean valid(Order order) { }    // unklar, was geprüft wird
```

#### Variablen und Parameter

- **Stil:** camelCase (lowerCamelCase)
- **Regel:** Kurz, aber aussagekräftig. Keine einzelnen Buchstaben ausser in kurzen Schleifen.

```java
// Gut
int orderCount = 0;
String customerName = "Max Mustermann";
List<Payment> pendingPayments = new ArrayList<>();

// Schlecht
int oc = 0;           // kryptische Abkürzung
String s = "";        // bedeutungslos
int data = 0;         // zu unspezifisch

// Schleifenvariablen: i, j, k sind akzeptiert
for (int i = 0; i < orders.size(); i++) { }
// Besser: for-each verwenden
for (Order order : orders) { }
```

#### Konstanten

- **Stil:** UPPER_SNAKE_CASE
- **Regel:** `static final` Felder, die wirklich konstant sind

```java
// Gut
public static final int MAX_RETRY_COUNT = 3;
public static final String DEFAULT_CURRENCY = "EUR";
public static final Duration CONNECTION_TIMEOUT = Duration.ofSeconds(30);

// Schlecht
public static final int maxRetryCount = 3;    // kein UPPER_SNAKE_CASE
public static final int MAX = 3;              // kein aussagekräftiger Name
```

#### Packages

- **Stil:** Vollständig Kleinbuchstaben, keine Unterstriche
- **Struktur:** `ch.allianz.youngoitv.<team>.<modul>.<schicht>`

```java
// Gut
package ch.allianz.youngoitv.payments.order.service;
package ch.allianz.youngoitv.payments.order.repository;
package ch.allianz.youngoitv.payments.order.controller;
package ch.allianz.youngoitv.payments.order.model;

// Schlecht
package ch.allianz.youngoitv.Payments.Order.Service;   // Grossbuchstaben
package ch.allianz.youngoitv.payments.order_service;   // Unterstriche
```

### 1.2 Einrückung und Formatierung

**Grundregeln:**
- **4 Spaces** für Einrückung – niemals Tabs
- Maximale Zeilenlänge: **120 Zeichen**
- Jede Klasse in einer eigenen Datei
- Keine trailing Whitespaces am Zeilenende
- Genau eine Leerzeile am Dateiende

**Geschweifte Klammern:**

Öffnende Klammer auf der gleichen Zeile wie die Anweisung (Egyptian style):

```java
// Gut – öffnende Klammer auf gleicher Zeile
public class OrderService {

    public Order createOrder(Customer customer, List<Item> items) {
        if (customer == null) {
            throw new IllegalArgumentException("Customer must not be null");
        }
        // ...
    }
}

// Schlecht – Klammer in eigener Zeile
public class OrderService
{
    public Order createOrder(Customer customer, List<Item> items)
    {
        // ...
    }
}
```

**Leerzeilen:** Trenne logische Abschnitte mit einer Leerzeile:

```java
public class OrderService {

    private final OrderRepository orderRepository;
    private final PaymentService paymentService;
    private static final Logger log = LoggerFactory.getLogger(OrderService.class);

    // Konstruktor durch Leerzeile von Feldern getrennt
    public OrderService(OrderRepository orderRepository, PaymentService paymentService) {
        this.orderRepository = orderRepository;
        this.paymentService = paymentService;
    }

    // Methoden durch Leerzeilen voneinander getrennt
    public Order createOrder(Customer customer) {
        validateCustomer(customer);
        Order order = new Order(customer);
        return orderRepository.save(order);
    }

    public void cancelOrder(Long orderId) {
        Order order = findOrderOrThrow(orderId);
        order.cancel();
        orderRepository.save(order);
    }

    // Private Methoden am Ende der Klasse
    private void validateCustomer(Customer customer) {
        if (customer == null) {
            throw new IllegalArgumentException("Customer must not be null");
        }
    }
}
```

**Zeilenumbrüche bei langen Methoden-Signaturen:**

```java
// Gut – Parameter eingerückt auf nächste Ebene
public ResponseEntity<OrderResponse> createOrder(
        @Valid @RequestBody CreateOrderRequest request,
        @PathVariable Long customerId,
        @RequestHeader("X-Correlation-Id") String correlationId) {
    // ...
}

// Gut – Methodenkette umbrechen
String result = someObject
        .doFirstThing()
        .doSecondThing()
        .doThirdThing();
```

**Import-Organisation:**

```java
// Reihenfolge der Imports (automatisch von IntelliJ sortiert):
// 1. java.*
// 2. javax.*
// 3. org.*
// 4. com.*
// 5. ch.allianz.youngoitv.*
// Keine Wildcard-Imports: import java.util.*; ist verboten
import java.util.List;
import java.util.Optional;

import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

import ch.allianz.youngoitv.payments.order.model.Order;
import ch.allianz.youngoitv.payments.order.repository.OrderRepository;
```

### 1.3 Weitere Stilregeln

**Keine magischen Zahlen:**
```java
// Schlecht
if (order.getItems().size() > 99) {
    throw new OrderSizeExceededException();
}

// Gut
private static final int MAX_ITEMS_PER_ORDER = 99;

if (order.getItems().size() > MAX_ITEMS_PER_ORDER) {
    throw new OrderSizeExceededException();
}
```

**Optional richtig verwenden:**
```java
// Gut
Optional<Customer> customer = customerRepository.findById(id);
customer.ifPresentOrElse(
    c -> log.info("Customer found: {}", c.getName()),
    () -> log.warn("Customer not found for id: {}", id)
);

// Schlecht – Optional.get() ohne Prüfung
Customer customer = customerRepository.findById(id).get(); // NullPointerException möglich!
```

**Streams statt imperativem Code (wenn lesbar):**
```java
// Gut
List<String> activeCustomerNames = customers.stream()
        .filter(Customer::isActive)
        .map(Customer::getFullName)
        .sorted()
        .collect(Collectors.toList());

// Besser (Java 16+): toList()
List<String> activeCustomerNames = customers.stream()
        .filter(Customer::isActive)
        .map(Customer::getFullName)
        .sorted()
        .toList();
```

---

## 2. Javadoc

### 2.1 Wann Javadoc schreiben?

| Situation | Javadoc erforderlich? |
|---|---|
| Public API-Klasse | Ja, immer |
| Public Methode in Service/Controller | Ja, immer |
| Public Methode mit nicht-offensichtlichem Verhalten | Ja |
| Private Methode mit komplexer Logik | Inline-Kommentar reicht |
| Getter/Setter ohne besondere Logik | Nein |
| Überschriebene Methode mit `@Override` | Nein (erbt Javadoc) |
| Test-Methoden | Nein |

### 2.2 Javadoc-Format

```java
/**
 * Verarbeitet eine Bestellung und gibt die Bestätigungsnummer zurück.
 *
 * <p>Diese Methode validiert die Bestellung, zieht den Betrag vom Kundenkonto ab
 * und sendet eine Bestätigungs-E-Mail. Der Prozess ist transaktional – schlägt
 * einer der Schritte fehl, wird die gesamte Operation zurückgerollt.
 *
 * @param order  die zu verarbeitende Bestellung; darf nicht {@code null} sein
 * @param customer der Kunde, dem die Bestellung zugeordnet ist; darf nicht {@code null} sein
 * @return die generierte Bestätigungsnummer, niemals {@code null}
 * @throws OrderValidationException wenn die Bestellung ungültige Artikel enthält
 * @throws InsufficientFundsException wenn das Kundenkonto nicht ausreichend gedeckt ist
 * @throws IllegalArgumentException wenn {@code order} oder {@code customer} {@code null} sind
 * @see PaymentService#chargeCustomer(Customer, BigDecimal)
 * @since 2.1.0
 */
public String processOrder(Order order, Customer customer) {
    // ...
}
```

**Klassen-Javadoc:**
```java
/**
 * Service für die Verwaltung von Kundenbestellungen.
 *
 * <p>Dieser Service ist der zentrale Einstiegspunkt für alle Operationen rund um
 * Bestellungen. Er kapselt die Geschäftslogik und delegiert Persistenz an den
 * {@link OrderRepository}.
 *
 * @author Vorname Nachname
 * @since 1.0.0
 */
@Service
@Transactional
public class OrderService {
    // ...
}
```

### 2.3 Häufige Fehler bei Javadoc vermeiden

```java
// Schlecht – Javadoc wiederholt nur den Methodennamen
/**
 * Gets the customer name.
 */
public String getCustomerName() { ... }

// Schlecht – Javadoc auf Englisch während Code auf Deutsch kommentiert
// Wähle EINE Sprache für Kommentare und bleibe konsequent dabei

// Schlecht – veralteter Javadoc (Code wurde geändert, Javadoc nicht)
/**
 * @param orderId die Bestell-ID (nie null)  ← aber Code akzeptiert null
 */
public Order findOrder(Long orderId) {
    return orderRepository.findById(orderId).orElse(null); // widerspricht Javadoc
}
```

---

## 3. Exception Handling

### 3.1 Grundprinzipien

**Niemals eine Exception „schlucken" (swallowing):**

```java
// ABSOLUT VERBOTEN – Exception wird ignoriert
try {
    processPayment(order);
} catch (Exception e) {
    // nichts tun
}

// VERBOTEN – Exception wird nur geloggt, aber Fehler wird ignoriert
try {
    processPayment(order);
} catch (Exception e) {
    log.error("Error", e); // Aufrufer weiss nichts von dem Fehler!
}

// Gut – Exception behandeln oder weiterwerfen
try {
    processPayment(order);
} catch (PaymentException e) {
    log.error("Zahlung fehlgeschlagen für Bestellung {}: {}", order.getId(), e.getMessage(), e);
    throw new OrderProcessingException("Zahlung konnte nicht verarbeitet werden", e);
}
```

**Spezifische statt generische Exceptions fangen:**

```java
// Schlecht – zu breit
try {
    order = orderRepository.findById(id).orElseThrow();
    paymentService.charge(order);
} catch (Exception e) {
    // Was ist hier schiefgelaufen? Persistenzfehler? Zahlungsfehler?
    log.error("Error", e);
}

// Gut – spezifisch
try {
    order = orderRepository.findById(id)
            .orElseThrow(() -> new OrderNotFoundException("Bestellung nicht gefunden: " + id));
} catch (OrderNotFoundException e) {
    log.warn("Bestellung {} nicht gefunden", id);
    throw e; // oder ResponseEntity mit 404 zurückgeben
}

try {
    paymentService.charge(order);
} catch (InsufficientFundsException e) {
    log.info("Unzureichende Deckung für Bestellung {}", order.getId());
    throw new OrderProcessingException("Zahlung abgelehnt: Unzureichende Deckung", e);
} catch (PaymentServiceUnavailableException e) {
    log.error("Zahlungsservice nicht verfügbar", e);
    throw new ServiceUnavailableException("Zahlungsservice vorübergehend nicht verfügbar", e);
}
```

### 3.2 Custom Exceptions

```java
// Unchecked Exception für Business-Fehler (empfohlen in Spring)
public class OrderNotFoundException extends RuntimeException {

    private final Long orderId;

    public OrderNotFoundException(Long orderId) {
        super("Bestellung mit ID " + orderId + " nicht gefunden");
        this.orderId = orderId;
    }

    public OrderNotFoundException(Long orderId, Throwable cause) {
        super("Bestellung mit ID " + orderId + " nicht gefunden", cause);
        this.orderId = orderId;
    }

    public Long getOrderId() {
        return orderId;
    }
}
```

### 3.3 Exception-Hierarchie im Projekt

Strukturiere Exceptions in einer klaren Hierarchie:

```
AllianzTechException (Basis)
├── BusinessException (fachliche Fehler)
│   ├── OrderNotFoundException
│   ├── CustomerNotFoundException
│   └── InsufficientFundsException
├── ValidationException (Validierungsfehler)
│   ├── InvalidOrderException
│   └── InvalidCustomerDataException
└── TechnicalException (technische Fehler)
    ├── ServiceUnavailableException
    └── DataAccessException
```

### 3.4 try-with-resources verwenden

```java
// Gut – Ressourcen werden automatisch geschlossen
try (InputStream inputStream = new FileInputStream(file);
     BufferedReader reader = new BufferedReader(new InputStreamReader(inputStream))) {
    String line;
    while ((line = reader.readLine()) != null) {
        processLine(line);
    }
} catch (IOException e) {
    log.error("Fehler beim Lesen der Datei {}: {}", file.getName(), e.getMessage(), e);
    throw new FileProcessingException("Datei konnte nicht gelesen werden: " + file.getName(), e);
}
```

---

## 4. Logging

### 4.1 SLF4J mit Logback

Wir verwenden ausschliesslich **SLF4J** als Logging-Abstraktionsschicht mit **Logback** als Implementierung (kommt automatisch mit Spring Boot).

**Logger deklarieren:**

```java
// Mit Lombok (@Slf4j Annotation) – bevorzugte Methode
@Slf4j
@Service
public class OrderService {
    // log.info() kann direkt verwendet werden
}

// Ohne Lombok
public class OrderService {
    private static final Logger log = LoggerFactory.getLogger(OrderService.class);
}
```

### 4.2 Log-Levels korrekt einsetzen

| Level | Verwendung | Beispiel |
|---|---|---|
| `ERROR` | Kritische Fehler, die sofortige Aufmerksamkeit erfordern. Immer mit Exception. | Datenbankverbindung unterbrochen, externer Service ausgefallen |
| `WARN` | Unerwartetes Verhalten, das noch kein Fehler ist, aber Aufmerksamkeit verdient | Konfigurationswert fehlt, Fallback wird verwendet |
| `INFO` | Wichtige Geschäftsereignisse, Anwendungsstart/-stop | Bestellung erstellt, Zahlung verarbeitet |
| `DEBUG` | Detaillierte Informationen für Entwickler (in Produktion deaktiviert) | HTTP-Request-Details, interne Zustandsänderungen |
| `TRACE` | Sehr detailliert, nur lokal zum Debuggen (niemals in Produktion) | Jeden einzelnen Schritt eines Algorithmus verfolgen |

```java
// ERROR – immer mit Exception-Objekt
try {
    paymentService.charge(customer, amount);
} catch (PaymentServiceException e) {
    log.error("Zahlungsverarbeitung fehlgeschlagen für Kunde {} mit Betrag {}",
              customer.getId(), amount, e);
    // Exception auch weiterwerfen!
    throw new OrderProcessingException("Zahlung fehlgeschlagen", e);
}

// WARN – Fallback-Situation
if (config.getTimeout() == null) {
    log.warn("Kein Timeout konfiguriert für Service {}, verwende Standard: {}s",
             serviceName, DEFAULT_TIMEOUT_SECONDS);
    timeout = DEFAULT_TIMEOUT_SECONDS;
}

// INFO – Geschäftsereignis
log.info("Bestellung {} erfolgreich erstellt für Kunde {}", order.getId(), customer.getId());
log.info("Anwendung gestartet – Port: {}, Umgebung: {}", serverPort, activeProfile);

// DEBUG – technische Details
log.debug("Verarbeite {} Artikel in Bestellung {}", order.getItems().size(), order.getId());
log.debug("HTTP-Request an {}: Status {}", requestUrl, responseStatus);
```

### 4.3 Parametrisiertes Logging (IMMER verwenden)

```java
// FALSCH – String-Konkatenation (erzeugt immer den String, auch wenn Level deaktiviert)
log.debug("Verarbeite Bestellung " + order.getId() + " für Kunde " + customer.getName());

// RICHTIG – parametrisiert (String wird nur gebaut, wenn Level aktiv ist)
log.debug("Verarbeite Bestellung {} für Kunde {}", order.getId(), customer.getName());
```

### 4.4 KEINE sensitiven Daten loggen

Das Loggen von persönlichen oder vertraulichen Daten ist **strikt verboten** und kann regulatorische Folgen haben (DSGVO).

```java
// VERBOTEN – Passwörter, Tokens, PINs loggen
log.info("Login-Versuch für User {} mit Passwort {}", username, password); // NIEMALS!
log.debug("API-Token: {}", apiToken);   // NIEMALS!
log.debug("Kreditkarte: {}", cardNumber); // NIEMALS!

// VERBOTEN – Vollständige persönliche Daten
log.info("IBAN: {}, Name: {}, Adresse: {}", iban, name, address); // NIEMALS!

// Richtig – nur IDs und technische Informationen
log.info("Login-Versuch für User-ID: {}", userId);
log.info("Zahlung mit Karte **** {} verarbeitet", cardNumber.substring(cardNumber.length() - 4));

// Sensitive Objekte explizit maskieren
public String toString() {
    return "Customer{id=" + id + ", name=" + name + ", iban='***REDACTED***'}";
}
```

### 4.5 Correlation IDs für Tracing

In verteilten Systemen (Microservices) ist es wichtig, Anfragen über Service-Grenzen hinweg zu verfolgen:

```java
// Correlation ID aus dem Request-Header lesen und im MDC speichern
@Component
public class CorrelationIdFilter implements Filter {

    private static final String CORRELATION_ID_HEADER = "X-Correlation-Id";

    @Override
    public void doFilter(ServletRequest request, ServletResponse response, FilterChain chain)
            throws IOException, ServletException {
        HttpServletRequest httpRequest = (HttpServletRequest) request;
        String correlationId = httpRequest.getHeader(CORRELATION_ID_HEADER);

        if (correlationId == null) {
            correlationId = UUID.randomUUID().toString();
        }

        // MDC: Mapped Diagnostic Context – wird automatisch in alle Log-Ausgaben eingebunden
        MDC.put("correlationId", correlationId);
        try {
            chain.doFilter(request, response);
        } finally {
            MDC.clear();
        }
    }
}
```

---

## 5. Git Conventions

### 5.1 Branch-Naming

Branches müssen einem einheitlichen Namensschema folgen, damit sie eindeutig einem Ticket zugeordnet werden können.

**Format:** `<typ>/<TICKET-NR>-<kurze-beschreibung>`

| Typ | Verwendung | Beispiel |
|---|---|---|
| `feature/` | Neue Funktionalität | `feature/PAY-123-payment-retry-logic` |
| `bugfix/` | Fehlerbehebung (normal) | `bugfix/PAY-456-fix-null-pointer-checkout` |
| `hotfix/` | Kritische Fehlerbehebung in Produktion | `hotfix/PAY-789-critical-payment-timeout` |
| `refactor/` | Code-Umstrukturierung ohne Funktionsänderung | `refactor/PAY-321-extract-payment-service` |
| `docs/` | Dokumentationsänderungen | `docs/PAY-654-update-api-docs` |
| `test/` | Test-Ergänzungen | `test/PAY-987-add-integration-tests` |
| `chore/` | Build, Abhängigkeiten, CI/CD | `chore/PAY-111-upgrade-spring-boot-3` |

**Regeln:**
- Nur Kleinbuchstaben und Bindestriche (keine Unterstriche, keine Leerzeichen)
- Ticketnummer immer angeben
- Beschreibung kurz und aussagekräftig (max. 50 Zeichen)
- Nie direkt auf `main` oder `develop` entwickeln

### 5.2 Commit Messages: Conventional Commits

Wir folgen dem [Conventional Commits](https://www.conventionalcommits.org/de/) Standard. Das ermöglicht automatisches Changelog-Generieren und bessere Nachvollziehbarkeit.

**Format:**
```
<typ>(<scope>): <kurze Beschreibung im Imperativ>

[optionaler Fliesstext]

[optionale Footer]
```

**Typen:**

| Typ | Wann | Beispiel |
|---|---|---|
| `feat` | Neue Funktion (löst Minor-Release aus) | `feat(payment): add retry logic for failed transactions` |
| `fix` | Fehlerbehebung (löst Patch-Release aus) | `fix(checkout): resolve null pointer when cart is empty` |
| `test` | Tests hinzufügen oder anpassen | `test(payment): add unit tests for retry service` |
| `refactor` | Code-Umstrukturierung (kein neues Feature, kein Bug) | `refactor(order): extract validation into separate service` |
| `docs` | Dokumentation | `docs(api): update swagger description for POST /orders` |
| `chore` | Build, Abhängigkeiten, Konfiguration | `chore: upgrade spring-boot to 3.4.0` |
| `style` | Formatierung, kein Funktionsunterschied | `style: reformat OrderService according to code style` |
| `perf` | Performance-Verbesserung | `perf(query): add index for order status lookup` |
| `ci` | CI/CD-Konfiguration | `ci: add SonarQube step to Jenkins pipeline` |

**Beispiele für gute Commit Messages:**

```
feat(payment): add automatic retry for network timeouts

Retries failed payment requests up to 3 times with exponential backoff
(1s, 2s, 4s delays). Only retries on network errors, not on business
errors like insufficient funds.

Closes: PAY-123
```

```
fix(order): prevent duplicate order creation on double-click

Added idempotency key to order creation endpoint. The key is derived
from customerId + timestamp (truncated to second). Duplicate requests
within 5 seconds return the already-created order.

Closes: PAY-456
```

```
chore: upgrade Spring Boot from 3.3.0 to 3.4.0

Release notes: https://spring.io/blog/2024/11/21/spring-boot-3-4-0

Breaking change: application.properties key
'spring.mvc.pathmatch.use-suffix-pattern' removed.
Migration: keine Änderung notwendig, Wert war bereits auf false.
```

**Regeln für Commit Messages:**
- Erste Zeile: max. 72 Zeichen
- Erste Zeile: Imperativ verwenden ("add", nicht "added" oder "adds")
- Kein Punkt am Ende der ersten Zeile
- Englisch für Commit Messages (Branchen-Standard)
- Bei Breaking Changes: `BREAKING CHANGE:` im Footer oder `!` nach dem Typ: `feat!:`

### 5.3 Pull Request Beschreibungen

Jeder PR braucht eine aussagekräftige Beschreibung. Nutze dieses Template:

```markdown
## Was wurde geändert?
- Retry-Logik für fehlgeschlagene Zahlungen hinzugefügt
- Maximale Anzahl Versuche: 3 (konfigurierbar via `payment.retry.max-attempts`)
- Exponentieller Backoff: 1s, 2s, 4s

## Warum wurde diese Änderung gemacht?
Netzwerkfehler beim Zahlungsanbieter führten bisher zu sofortigem Fehler,
obwohl ein erneuter Versuch oft erfolgreich wäre. Dies verbessert die
Erfolgsrate um ca. 15% basierend auf Produktionsdaten.

## Wie testen?
1. `mvn test` – alle Unit Tests grün
2. `PaymentRetryServiceIntegrationTest` ausführen
3. Manuell: Zahlungsservice via `application-local.yml` auf simulierten Fehler setzen
   und Bestellung aufgeben → Retry-Verhalten in Logs beobachten

## Checkliste
- [x] Unit Tests hinzugefügt
- [x] Integration Tests aktualisiert
- [x] Javadoc aktualisiert
- [x] Konfigurationsdokumentation aktualisiert
- [x] Keine sensitiven Daten geloggt
- [x] SonarQube-Analyse ohne neue Issues

Closes #123
```

---

## 6. Maven & Dependency Management

### 6.1 Versionierung von Abhängigkeiten

**Grundregeln:**
- Keine Version-Ranges (z.B. `[1.0,2.0)`) – nicht deterministisch
- Keine SNAPSHOT-Abhängigkeiten in Release-Branches
- Versionen immer in einem BOM (Bill of Materials) oder dem Parent-POM zentralisieren
- Nie mehrere Versionen derselben Bibliothek im Dependency Tree

```xml
<!-- FALSCH: Version-Range -->
<dependency>
    <groupId>org.apache.commons</groupId>
    <artifactId>commons-lang3</artifactId>
    <version>[3.0,4.0)</version>  <!-- Nicht deterministisch! -->
</dependency>

<!-- FALSCH: Version direkt im Modul -->
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-web</artifactId>
    <version>3.4.0</version>  <!-- Version sollte im Parent/BOM stehen -->
</dependency>

<!-- RICHTIG: Version im Parent POM oder importiertem BOM definiert -->
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-web</artifactId>
    <!-- keine Version nötig, kommt vom Parent -->
</dependency>
```

### 6.2 BOM (Bill of Materials) verwenden

```xml
<!-- Im Root-POM: Spring Boot BOM importieren -->
<dependencyManagement>
    <dependencies>
        <!-- Spring Boot BOM – definiert alle Spring-Versionen -->
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-dependencies</artifactId>
            <version>${spring-boot.version}</version>
            <type>pom</type>
            <scope>import</scope>
        </dependency>
        <!-- Allianz Tech interne BOM -->
        <dependency>
            <groupId>ch.allianz.youngoitv</groupId>
            <artifactId>allianz-tech-bom</artifactId>
            <version>${allianz-tech-bom.version}</version>
            <type>pom</type>
            <scope>import</scope>
        </dependency>
    </dependencies>
</dependencyManagement>
```

### 6.3 Scopes korrekt einsetzen

```xml
<!-- compile (Standard): in allen Phasen verfügbar -->
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-web</artifactId>
</dependency>

<!-- provided: vom Container bereitgestellt, nicht in JAR einpacken -->
<dependency>
    <groupId>jakarta.servlet</groupId>
    <artifactId>jakarta.servlet-api</artifactId>
    <scope>provided</scope>
</dependency>

<!-- test: nur für Tests, nicht im Produktions-Artefakt -->
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-test</artifactId>
    <scope>test</scope>
</dependency>

<!-- runtime: nur zur Laufzeit, nicht beim Kompilieren -->
<dependency>
    <groupId>com.h2database</groupId>
    <artifactId>h2</artifactId>
    <scope>runtime</scope>
</dependency>
```

### 6.4 Dependency-Konflikte analysieren

```bash
# Vollständiger Dependency-Tree anzeigen
mvn dependency:tree

# Nur Konflikte anzeigen
mvn dependency:tree -Dverbose | grep "omitted"

# Dependency auf bestimmte Gruppe analysieren
mvn dependency:tree -Dincludes=com.fasterxml.jackson.core

# Mit dem Maven Helper Plugin in IntelliJ: Rechtsklick auf pom.xml → Analyze Dependencies
```

---

## 7. Code-Review-Etikette

Code Reviews sind kein Angriff auf die Person, sondern eine Möglichkeit, gemeinsam besseren Code zu schreiben. Folgende Regeln gelten für alle.

### 7.1 Als Reviewer

**Konstruktiv kommentieren:**
```
# Schlecht – persönlicher Angriff
"Das ist falsch. Hast du nie clean code gelesen?"

# Gut – konstruktiv und lehrreich
"Hier könnte eine `Optional<>` den Code robuster machen und den `null`-Check 
entfernen. Beispiel: `Optional.ofNullable(customer).map(Customer::getName).orElse('Unbekannt')`
Was denkst du?"
```

**Richtlinien für Reviewer:**
- Kommentare innerhalb von **1 Werktag** (spätestens 2)
- Zwischen **muss** (Blocker) und **kann** (Suggestion) unterscheiden
- Begründungen liefern, nicht nur Befehle geben
- Guten Code explizit loben – Bestätigung ist wertvoll
- Fragen stellen statt Vorwürfe machen: "Warum hast du X gewählt?" statt "X ist falsch."
- Maximal 20-25 Kommentare pro Review – sonst in Paaren reviewen

**Kommentar-Präfixe verwenden:**
```
[Blocker] Hier fehlt eine Null-Prüfung. Dies kann eine NullPointerException verursachen.
[Suggestion] Du könntest hier einen Stream verwenden, aber die aktuelle Lösung ist auch ok.
[Question] Warum wird hier eine synchronisierte Methode verwendet? Gibt es Thread-Safety-Anforderungen?
[Nit] Kleiner Stilfehler: Leerzeile vor return fehlt.
[Praise] Schöne Lösung mit dem Builder-Pattern! Macht den Code sehr lesbar.
```

### 7.2 Als Autor

- PR-Beschreibung vollständig ausfüllen (siehe Template oben)
- Keine PR mit mehr als **400 geänderten Zeilen** ohne vorherige Abstimmung
- Selbst-Review durchführen, bevor andere angefragt werden
- Feedback-Kommentare mit "Done" oder kurzer Erklärung auflösen
- Auf Kommentare antworten, auch wenn man anderer Meinung ist – Diskussion ist erwünscht
- Nie persönlich nehmen, immer sachlich bleiben

### 7.3 Definition of Done für PRs

Ein PR gilt als merge-bereit wenn:
- [ ] Alle Tests grün (Unit und Integration)
- [ ] SonarQube-Analyse ohne neue Blocker oder Critical Issues
- [ ] Mindestens 1 Approval (bei kritischen Änderungen: 2)
- [ ] Alle Reviewer-Kommentare aufgelöst
- [ ] Kein Merge-Konflikt
- [ ] Pipeline in Jenkins grün
- [ ] Dokumentation aktualisiert (falls API oder Konfiguration geändert)
