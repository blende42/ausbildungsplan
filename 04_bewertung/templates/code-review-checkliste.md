# Code Review Checkliste

> Diese Checkliste wird bei jedem Code Review verwendet – egal ob du der Autor oder der Reviewer bist. Sie hilft dabei, systematisch vorzugehen und nichts zu vergessen.

---

## Bewertungsskala

| Symbol | Bedeutung | Aktion erforderlich? |
|:---:|---|---|
| ✅ | OK – kein Handlungsbedarf | Nein |
| ⚠️ | Kleinigkeit – kann verbessert werden, blockiert Merge nicht | Optional, aber empfohlen |
| ❌ | Muss behoben werden – Merge erst nach Korrektur | Ja, vor Merge |

---

## Anleitung für Autoren (bevor du den PR öffnest)

Gehe diese Checkliste selbst durch, bevor du einen Pull Request erstellst. Ein selbst-reviewter Code spart dem Reviewer Zeit und dir Feedback-Runden.

**Grundregel:** Öffne keinen PR, wenn du selbst weisst, dass etwas nicht stimmt.

---

## Anleitung für Reviewer

- Sei respektvoll und konstruktiv. Das Ziel ist besserer Code, keine Kritik an der Person.
- Erkläre *warum* etwas ein Problem ist, nicht nur *was* falsch ist.
- Unterscheide klar zwischen Muss-Änderungen (❌) und Vorschlägen (⚠️).
- Anerkenne guten Code! Positives Feedback ist genauso wichtig.
- Stell Fragen statt Befehle zu erteilen: "Hast du überlegt, ob...?" statt "Mach das so."

---

## 1. Allgemein

| # | Prüfpunkt | Status | Kommentar |
|---|---|:---:|---|
| A01 | Der Code kompiliert ohne Fehler | | |
| A02 | Alle Tests laufen durch (grüner Build) | | |
| A03 | Keine hart kodierten Passwörter, API-Keys oder Secrets im Code | | |
| A04 | Keine auskommentierter Code-Blöcke (toten Code löschen, nicht auskommentieren) | | |
| A05 | Keine `TODO`-Kommentare ohne zugehöriges Ticket/Issue | | |
| A06 | Die PR-Beschreibung erklärt, was geändert wurde und warum | | |
| A07 | Die Änderung ist so klein wie sinnvoll möglich (ein PR = ein Concern) | | |
| A08 | Keine generierten Dateien, Build-Artefakte oder IDE-Dateien in Git | | |

---

## 2. Code-Qualität

| # | Prüfpunkt | Status | Kommentar |
|---|---|:---:|---|
| Q01 | Variablen und Methoden haben aussagekräftige Namen (kein `x`, `temp`, `data`) | | |
| Q02 | Methoden machen genau eine Sache (Single Responsibility) | | |
| Q03 | Methoden sind nicht länger als ~30 Zeilen | | |
| Q04 | Kein Duplikat-Code – gleiche Logik ist in eine Methode/Klasse extrahiert (DRY) | | |
| Q05 | Magic Numbers und Strings sind als Konstanten ausgelagert | | |
| Q06 | Kommentare erklären das *Warum*, nicht das *Was* | | |
| Q07 | Komplexe Algorithmen oder Geschäftslogik sind kommentiert | | |
| Q08 | Kein übermässiger Kommentar-Overhead bei selbsterklärendem Code | | |
| Q09 | Verschachtelungstiefe ist moderat (nicht mehr als 3–4 Ebenen) | | |
| Q10 | Guard Clauses statt tief verschachtelter if/else-Blöcke verwendet | | |

---

## 3. Java-spezifisch

| # | Prüfpunkt | Status | Kommentar |
|---|---|:---:|---|
| J01 | Exceptions werden korrekt behandelt – kein leeres `catch`-Block | | |
| J02 | Exceptions werden auf dem richtigen Level abgefangen (nicht alles in main) | | |
| J03 | Keine checked Exceptions, wo unchecked sinnvoller wäre | | |
| J04 | `null`-Handling ist explizit (`Optional<>`, `@NonNull`, Guard-Clause) | | |
| J05 | Kein `NullPointerException`-Risiko durch unkontrollierten `null`-Zugriff | | |
| J06 | Ressourcen (Streams, Connections) werden mit `try-with-resources` geschlossen | | |
| J07 | Collections: richtige Wahl (`List` vs. `Set` vs. `Map`) je nach Anwendungsfall | | |
| J08 | Streams und Lambdas sinnvoll und lesbar eingesetzt (nicht overengineered) | | |
| J09 | Immutability bevorzugt (`final`, `record`, unveränderliche Collections) | | |
| J10 | Keine `String`-Konkatenation in Schleifen (StringBuilder oder Stream) | | |
| J11 | Enums statt String-Konstanten für endliche Wertesets | | |
| J12 | `equals()` und `hashCode()` sind konsistent implementiert, wenn nötig | | |

---

## 4. Tests

| # | Prüfpunkt | Status | Kommentar |
|---|---|:---:|---|
| T01 | Unit-Tests für alle Service-Methoden vorhanden | | |
| T02 | Testabdeckung für die geänderten Klassen ist ausreichend (>80%) | | |
| T03 | Happy-Path-Tests vorhanden | | |
| T04 | Edge Cases abgedeckt (leere Liste, null-Eingabe, Grenzwerte) | | |
| T05 | Fehlerfall-Tests vorhanden (was passiert bei ungültiger Eingabe?) | | |
| T06 | Mocks werden korrekt und sparsam verwendet (nicht alles mocken) | | |
| T07 | Testnamen beschreiben Scenario klar: `sollte_X_wenn_Y()` | | |
| T08 | Kein Produktionscode, der nur für Tests existiert | | |
| T09 | Tests sind unabhängig voneinander (Reihenfolge egal) | | |
| T10 | Integrationstests für alle REST-Endpunkte vorhanden | | |
| T11 | TestContainers für echte Datenbank in Integrationstests (kein H2-Only) | | |

---

## 5. Spring Boot

| # | Prüfpunkt | Status | Kommentar |
|---|---|:---:|---|
| S01 | REST-Konventionen eingehalten (GET=Lesen, POST=Erstellen, PUT=Ersetzen, PATCH=Teilupdate, DELETE=Löschen) | | |
| S02 | Korrekte HTTP-Status-Codes (200 OK, 201 Created, 204 No Content, 400 Bad Request, 404 Not Found, 409 Conflict) | | |
| S03 | DTOs werden verwendet – keine Entitäten direkt in der API-Response | | |
| S04 | Keine Business-Logik im Controller (nur Request/Response-Handling) | | |
| S05 | `@Transactional` wird korrekt und sparsam eingesetzt | | |
| S06 | Validierung mit `@Valid` und Bean Validation (`@NotNull`, `@Size` etc.) | | |
| S07 | Fehlerbehandlung über `@ControllerAdvice` / `@ExceptionHandler` zentralisiert | | |
| S08 | Konfigurationen in `application.properties`/`application.yml`, nicht im Code | | |
| S09 | Spring Profile korrekt eingesetzt (dev/test/prod) | | |
| S10 | Repository-Methoden-Namen folgen Spring Data Konventionen | | |

---

## 6. Security

| # | Prüfpunkt | Status | Kommentar |
|---|---|:---:|---|
| SE01 | Keine SQL-Injection möglich (Prepared Statements, JPA-Queries korrekt) | | |
| SE02 | Alle Eingaben werden validiert (nicht nur clientseitig, sondern auch serverseitig) | | |
| SE03 | Keine sensiblen Daten in Log-Ausgaben (Passwörter, Tokens, personenbezogene Daten) | | |
| SE04 | Keine sensiblen Daten in API-Responses, die nicht benötigt werden | | |
| SE05 | Passwörter werden niemals im Klartext gespeichert | | |
| SE06 | Keine `printStackTrace()` in Produktionscode (gibt Stack-Traces an Nutzer) | | |
| SE07 | Keine hardcodierten URLs oder Zugangsdaten | | |
| SE08 | CORS-Konfiguration ist restriktiv (kein `allowedOrigins("*")` in Prod) | | |

---

## Review-Protokoll

| | |
|---|---|
| **PR-Nummer / Branch** | |
| **Datum des Reviews** | |
| **Reviewer** | |
| **Autor** | |

### Zusammenfassung

**Anzahl ❌ Muss-Änderungen:** ___

**Anzahl ⚠️ Empfehlungen:** ___

**Freigabe:** ☐ Freigegeben | ☐ Freigegeben nach Änderungen | ☐ Abgelehnt

### Wichtigste Kommentare

> [Reviewer trägt hier die 3 wichtigsten Punkte ein, über die gesprochen wurde – für das Lernprotokoll des Lehrlings]

1. [Punkt 1]
2. [Punkt 2]
3. [Punkt 3]

### Lernpunkt für den Lehrling

> [Was ist der wichtigste Take-Away aus diesem Review? Was soll der Lehrling beim nächsten PR besser machen?]

---

## Häufige Fehler in Code Reviews (Lernreferenz)

Diese Punkte treten bei Auszubildenden besonders häufig auf. Prüfe sie zuerst:

### 1. Exception-Handling

```java
// Schlecht: Exception wird verschluckt
try {
    buchService.ausleihen(buchId);
} catch (Exception e) {
    // nichts
}

// Gut: Fehler behandeln oder weitergeben
try {
    buchService.ausleihen(buchId);
} catch (BuchNichtVerfuegbarException e) {
    log.warn("Buch {} nicht verfügbar: {}", buchId, e.getMessage());
    throw new ResponseStatusException(HttpStatus.CONFLICT, e.getMessage());
}
```

### 2. Null-Handling

```java
// Schlecht: NullPointerException möglich
String titel = buch.getTitel().toUpperCase();

// Gut: Optional oder Guard Clause
String titel = Optional.ofNullable(buch.getTitel())
    .map(String::toUpperCase)
    .orElse("Kein Titel");
```

### 3. Entitäten in der API

```java
// Schlecht: Direkt die JPA-Entität zurückgeben
@GetMapping("/{id}")
public Buch getBuch(@PathVariable Long id) {
    return buchRepository.findById(id).orElseThrow();
    // Problem: Lazy-Loading, Zirkuläre Referenzen, interne Felder exposed
}

// Gut: DTO zurückgeben
@GetMapping("/{id}")
public BuchDTO getBuch(@PathVariable Long id) {
    Buch buch = buchRepository.findById(id)
        .orElseThrow(() -> new ResponseStatusException(HttpStatus.NOT_FOUND));
    return buchMapper.toDTO(buch);
}
```

### 4. Testnamen

```java
// Schlecht: Kein Kontext
@Test
void test1() { ... }

// Gut: Beschreibt das Szenario
@Test
void sollteAusnahmeWerfen_wennBuchBereitsAusgeliehen() { ... }

// Alternativ (englisch, BDD-Stil):
@Test
void should_throwException_when_bookIsAlreadyBorrowed() { ... }
```

### 5. Magic Numbers

```java
// Schlecht
if (ausleihdauer > 28) { ... }

// Gut
private static final int MAX_AUSLEIHDAUER_TAGE = 28;

if (ausleihdauer > MAX_AUSLEIHDAUER_TAGE) { ... }
```

---

*Diese Checkliste wird quartalsweise überarbeitet. Feedback und Ergänzungen an Peter Meyer.*
