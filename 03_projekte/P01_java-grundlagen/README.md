# P01 – Java Grundlagen: Bibliotheksverwaltung

| Attribut         | Wert                              |
|------------------|-----------------------------------|
| Projekt-ID       | P01                               |
| Lehrjahr         | 1. Lehrjahr                       |
| Schwierigkeitsgrad | Einsteiger                      |
| Geschätzter Aufwand | 3–4 Wochen                    |
| Voraussetzungen  | Java-Installation, IDE (IntelliJ) |
| Folge-Projekt    | P02 – Maven & Testing             |

---

## Lernziele

Nach Abschluss dieses Projekts kannst du:

- Ein Java-Programm von Grund auf strukturieren und in einer IDE (IntelliJ IDEA) anlegen
- Objektorientierte Konzepte anwenden: Klassen, Objekte, Vererbung, Interfaces, Kapselung
- Mit den wichtigsten Java-Collections umgehen (`List`, `Map`, `Set`) und die richtige Datenstruktur für einen Anwendungsfall auswählen
- Benutzereingaben über die Konsole entgegennehmen und verarbeiten (`Scanner`)
- Daten persistent speichern und laden – wahlweise als CSV oder JSON-Datei
- Fehler mit Exceptions sinnvoll behandeln und eigene Exception-Klassen schreiben
- Code leserlich strukturieren: sinnvolle Paketnamen, Methodenlängen, Kommentare
- Ein einfaches Domänenmodell aus einer Anforderungsbeschreibung ableiten

---

## Projektbeschreibung

Du entwickelst eine **Bibliotheksverwaltung als Konsolenanwendung** in Java 21. Die Anwendung erlaubt es, einen kleinen Buchbestand zu verwalten: Bücher können hinzugefügt, gesucht, ausgeliehen und zurückgegeben werden. Alle Daten werden in einer Datei gespeichert, damit sie auch nach einem Neustart erhalten bleiben.

Das Projekt ist bewusst ohne Frameworks und ohne Datenbank gehalten – der Fokus liegt auf den Grundlagen der Sprache Java und dem sauberen Einsatz von OOP.

### Fachlicher Kontext

Eine kleine Stadtbibliothek möchte ihren Buchbestand digital erfassen. Bisher werden alle Informationen auf Papier verwaltet. Die neue Software soll:

- Bücher mit Titel, Autor, ISBN und Erscheinungsjahr speichern
- Vermerken, ob ein Buch verfügbar oder ausgeliehen ist
- Ausleihen und Rückgaben mit Datum festhalten
- Einfach über die Konsole bedienbar sein

---

## Funktionale Anforderungen

1. **Buch hinzufügen**: Der Benutzer kann ein neues Buch mit Titel, Autor, ISBN (13-stellig) und Erscheinungsjahr anlegen. Doppelte ISBNs werden abgewiesen.

2. **Buch suchen**: Suche nach Titel (Teilstring, Gross-/Kleinschreibung egal) oder nach Autor. Alle Treffer werden aufgelistet.

3. **Alle Bücher anzeigen**: Eine formatierte Übersicht aller Bücher mit ihrem aktuellen Status (verfügbar / ausgeliehen).

4. **Buch ausleihen**: Ein verfügbares Buch wird einem Leser (Name) zugeordnet. Das aktuelle Datum wird als Ausleihdatum gespeichert. Bereits ausgeliehene Bücher können nicht nochmals ausgeliehen werden.

5. **Buch zurückgeben**: Ein ausgeliehenes Buch wird als zurückgegeben markiert. Das Rückgabedatum wird gespeichert.

6. **Ausleihliste anzeigen**: Alle aktuell ausgeliehenen Bücher werden mit Leser und Ausleihdatum angezeigt.

7. **Buch löschen**: Ein Buch kann aus dem Bestand entfernt werden – nur wenn es nicht aktuell ausgeliehen ist.

8. **Persistenz beim Start**: Beim Programmstart werden alle Daten automatisch aus der Datei geladen.

9. **Persistenz beim Beenden**: Beim ordnungsgemässen Beenden der Anwendung (Menüpunkt "Beenden") werden alle Daten gespeichert.

10. **Eingabevalidierung**: Ungültige Eingaben (leere Felder, falsches Datumsformat, nicht-numerische ISBN) führen zu einer verständlichen Fehlermeldung und einer erneuten Eingabeaufforderung – das Programm stürzt nicht ab.

---

## Technische Anforderungen

### Sprache & Umgebung
- Java 21 (ohne Preview-Features)
- Keine externen Bibliotheken (kein Maven, kein Spring, keine JSON-Bibliothek aus dem Internet)
- JSON-Parsing kann von Hand implementiert werden, oder es wird CSV als Dateiformat verwendet
- IDE: IntelliJ IDEA Community Edition

### Objektorientiertes Design

Das Projekt muss folgende OOP-Konzepte nachweisbar einsetzen:

| Konzept        | Umsetzung im Projekt                                                   |
|----------------|------------------------------------------------------------------------|
| Klassen        | `Buch`, `Ausleihe`, `Leser`, mind. eine Service-Klasse                |
| Interface      | z. B. `Persistierbar` mit Methoden `laden()` und `speichern()`        |
| Vererbung      | z. B. `EBook extends Buch` mit zusätzlichem Attribut `dateiformat`    |
| Kapselung      | Alle Felder `private`, Zugriff nur über Getter/Setter                 |
| Überschreiben  | `toString()` in Entitätsklassen überschreiben                         |

### Java Collections

- `ArrayList<Buch>` für den Buchbestand
- `HashMap<String, Ausleihe>` für aktive Ausleihen (Schlüssel: ISBN)
- Optional: `LinkedHashMap` für geordnete Ausgabe

### Datei-I/O

- Persistenz über `java.io.FileReader` / `FileWriter` oder `java.nio.file.Files`
- Format: CSV (einfacher) oder JSON (herausfordernder, ohne Bibliothek)
- CSV-Beispielzeile: `978-3-16-148410-0;Der Prozess;Franz Kafka;1925;verfügbar`

### Fehlerbehandlung

- Eigene Exception-Klassen: `BuchNichtGefundenException`, `BuchBereitsAusgiehenException`
- Try-catch-Blöcke an allen Ein-/Ausgabeoperationen
- Keine `printStackTrace()` im Produktivcode – Fehler werden als verständliche Meldung ausgegeben

### Paketstruktur (Empfehlung)

```
src/
└── ch/
    └── allianz/
        └── youngoitv/
            └── bibliothek/
                ├── Main.java
                ├── model/
                │   ├── Buch.java
                │   ├── EBook.java
                │   └── Ausleihe.java
                ├── service/
                │   ├── BibliothekService.java
                │   └── AusleiheService.java
                ├── persistence/
                │   ├── Persistierbar.java
                │   └── DateiPersistenz.java
                ├── ui/
                │   └── KonsolenMenue.java
                └── exception/
                    ├── BuchNichtGefundenException.java
                    └── BuchBereitsAusgiehenException.java
```

---

## Aufgabenschritte

### Schritt 1: Domänenmodell anlegen (ca. 3 Tage)

Lege die Entitätsklassen an. Starte mit `Buch`:

```java
package ch.allianz.youngoitv.bibliothek.model;

import java.time.LocalDate;
import java.util.Objects;

public class Buch {

    private String isbn;
    private String titel;
    private String autor;
    private int erscheinungsjahr;
    private boolean ausgeliehen;

    public Buch(String isbn, String titel, String autor, int erscheinungsjahr) {
        this.isbn = isbn;
        this.titel = titel;
        this.autor = autor;
        this.erscheinungsjahr = erscheinungsjahr;
        this.ausgeliehen = false;
    }

    // Getter und Setter ...

    @Override
    public String toString() {
        String status = ausgeliehen ? "[AUSGELIEHEN]" : "[VERFÜGBAR]  ";
        return String.format("%s | %-40s | %-25s | %d | ISBN: %s",
                status, titel, autor, erscheinungsjahr, isbn);
    }

    @Override
    public boolean equals(Object o) {
        if (this == o) return true;
        if (!(o instanceof Buch buch)) return false;
        return Objects.equals(isbn, buch.isbn);
    }

    @Override
    public int hashCode() {
        return Objects.hash(isbn);
    }
}
```

Erstelle danach `Ausleihe` (ISBN, Lesername, Ausleihdatum als `LocalDate`) und `EBook extends Buch` (zusätzliches Feld `dateiformat`, z. B. `"PDF"` oder `"EPUB"`).

### Schritt 2: Interface und Persistenz (ca. 2 Tage)

Definiere das Interface `Persistierbar`:

```java
package ch.allianz.youngoitv.bibliothek.persistence;

import ch.allianz.youngoitv.bibliothek.model.Buch;
import java.util.List;

public interface Persistierbar {
    List<Buch> laden(String dateipfad);
    void speichern(List<Buch> buecher, String dateipfad);
}
```

Implementiere `DateiPersistenz implements Persistierbar`. Schreibe zunächst die CSV-Variante. Jede Zeile entspricht einem Buch. Trenne Felder mit `;`. Beachte, dass Titel und Autornamen Sonderzeichen enthalten können.

### Schritt 3: Service-Schicht (ca. 3 Tage)

Implementiere `BibliothekService`. Diese Klasse hält den Buchbestand (`List<Buch>`) und kapselt die fachliche Logik:

```java
public class BibliothekService {

    private final List<Buch> buecher = new ArrayList<>();

    public void buchHinzufuegen(Buch buch) {
        boolean existiert = buecher.stream()
                .anyMatch(b -> b.getIsbn().equals(buch.getIsbn()));
        if (existiert) {
            throw new IllegalArgumentException(
                "Ein Buch mit ISBN " + buch.getIsbn() + " existiert bereits.");
        }
        buecher.add(buch);
    }

    public List<Buch> sucheNachTitel(String suchbegriff) {
        return buecher.stream()
                .filter(b -> b.getTitel().toLowerCase()
                        .contains(suchbegriff.toLowerCase()))
                .toList();
    }

    // weitere Methoden ...
}
```

Implementiere entsprechend `AusleiheService` mit einer `HashMap<String, Ausleihe>` für die aktiven Ausleihen.

### Schritt 4: Konsolenmenü (ca. 2 Tage)

Erstelle `KonsolenMenue`. Diese Klasse enthält eine Endlosschleife, die das Hauptmenü anzeigt und Benutzereingaben verarbeitet:

```
=== BIBLIOTHEKSVERWALTUNG ===
[1] Buch hinzufügen
[2] Alle Bücher anzeigen
[3] Buch suchen
[4] Buch ausleihen
[5] Buch zurückgeben
[6] Ausleihliste anzeigen
[7] Buch löschen
[0] Beenden
Ihre Auswahl: _
```

Verwende `Scanner` für die Eingabe. Schreibe eine Hilfsmethode `leseZeile(String prompt)`, die die Eingabeaufforderung ausgibt und eine nicht-leere Zeile zurückgibt.

### Schritt 5: Hauptklasse und Integration (ca. 1 Tag)

Schreibe `Main.java`. Hier werden alle Komponenten verdrahtet:

```java
public class Main {
    public static void main(String[] args) {
        String dateipfad = "bibliothek.csv";
        Persistierbar persistenz = new DateiPersistenz();
        BibliothekService bibliothekService = new BibliothekService();
        AusleiheService ausleiheService = new AusleiheService();

        // Daten laden
        List<Buch> geladeneBuecher = persistenz.laden(dateipfad);
        geladeneBuecher.forEach(bibliothekService::buchHinzufuegen);

        // Menü starten
        KonsolenMenue menue = new KonsolenMenue(bibliothekService, ausleiheService);
        menue.starten();

        // Daten beim Beenden speichern
        persistenz.speichern(bibliothekService.getAlleBuecher(), dateipfad);
        System.out.println("Daten gespeichert. Auf Wiedersehen!");
    }
}
```

### Schritt 6: Fehlerbehandlung und Feinschliff (ca. 2 Tage)

- Alle eigenen Exception-Klassen anlegen und einsetzen
- Alle `Scanner`-Eingaben auf Gültigkeit prüfen (ISBN-Länge, Jahreszahl im sinnvollen Bereich)
- Edge Cases testen: Was passiert, wenn die CSV-Datei noch nicht existiert? Was bei einer korrupten Zeile?
- Code-Review mit dem Ausbilder: Lesbarkeit, Benennung, Redundanzen beseitigen

---

## Bewertungskriterien

| Kriterium                          | Gewichtung | Beschreibung                                                       |
|------------------------------------|------------|--------------------------------------------------------------------|
| Funktionsumfang                    | 25 %       | Alle 10 Anforderungen sind vollständig implementiert               |
| OOP-Einsatz                        | 25 %       | Klassen, Interface, Vererbung, Kapselung korrekt und sinnvoll      |
| Code-Qualität                      | 20 %       | Lesbare Benennung, kurze Methoden, keine Codeduplizierung          |
| Fehlerbehandlung                   | 15 %       | Eigene Exceptions, robuste Eingabevalidierung, kein Absturz        |
| Persistenz                         | 10 %       | Daten überleben einen Neustart, korrupte Zeilen werden übersprungen|
| Git-Nutzung                        | 5 %        | Mindestens 10 sinnvolle Commits mit aussagekräftigen Nachrichten   |

---

## Tipps und Hinweise

**Starte klein.** Bringe zunächst eine einzige Funktion zum Laufen (z. B. „Buch hinzufügen und anzeigen"), bevor du die nächste implementierst. Ein lauffähiges Programm mit wenigen Features ist besser als ein halbfertiges Programm mit vielen.

**Git von Anfang an.** Lege direkt zu Beginn ein Git-Repository an (`git init`) und committe nach jedem abgeschlossenen Schritt. Commit-Nachrichten auf Englisch, im Imperativ: `Add Buch model class`, `Implement CSV persistence`, `Fix NPE on empty file`.

**`LocalDate` statt `String` für Datum.** Java 21 bietet `java.time.LocalDate`. Nutze `LocalDate.now()` für das aktuelle Datum und `DateTimeFormatter` für die Konvertierung zu/von Strings in der CSV.

**Stream API mit Bedacht.** Die Stream-Beispiele oben sind ein guter Einstieg. Wenn du eine Stream-Operation nicht verstehst, schreibe sie zunächst als klassische `for`-Schleife – beides ist korrekt.

**Wann verwende ich welche Collection?**
- `ArrayList`: geordnete Liste, häufiges Durchlaufen, Index-Zugriff
- `HashMap`: schneller Zugriff über einen Schlüssel (hier: ISBN)
- `HashSet`: wenn Duplikate ausgeschlossen werden sollen

**CSV-Sonderzeichen.** Wenn Titel oder Autornamen ein Semikolon enthalten, bricht das naive CSV-Parsing. Lösung: Felder in Anführungszeichen einschliessen oder ein anderes Trennzeichen wählen (z. B. `|`).

**Rückfragen stellen.** Wenn Anforderungen unklar sind, sprich deinen Ausbilder an – das ist kein Zeichen von Schwäche, sondern professionelles Vorgehen.

---

## Geschätzter Zeitaufwand

| Aufgabe                          | Aufwand  |
|----------------------------------|----------|
| Schritt 1: Domänenmodell         | 3 Tage   |
| Schritt 2: Persistenz            | 2 Tage   |
| Schritt 3: Service-Schicht       | 3 Tage   |
| Schritt 4: Konsolenmenü          | 2 Tage   |
| Schritt 5: Integration           | 1 Tag    |
| Schritt 6: Fehlerbehandlung      | 2 Tage   |
| Puffer / Review / Korrekturen    | 2–7 Tage |
| **Gesamt**                       | **3–4 Wochen** |

---

## Nächster Schritt

Wenn dieses Projekt abgenommen wurde, geht es weiter mit **[P02 – Maven & Testing](../P02_maven-testing/README.md)**: Die Bibliotheksverwaltung wird mit einem professionellen Build-System und automatisierten Tests ausgestattet.
