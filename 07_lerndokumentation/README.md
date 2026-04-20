# Lerndokumentation – Leitfaden

> Dieser Leitfaden erklärt, wie du deine persönliche Lerndokumentation führst.
> Er liegt im zentralen Ausbildungsplan-Repository. Deine eigene Dokumentation
> führst du in deinem persönlichen Repository `vorname-nachname-lerndoku`.

---

## Warum eine Lerndokumentation?

Viele Auszubildende fragen sich am Anfang: „Muss ich das wirklich schreiben?
Kann ich diese Zeit nicht lieber mit Programmieren verbringen?" Die Antwort ist:
Ja, du musst – und du wirst froh sein, dass du es getan hast.

**Reflexion fördert echtes Lernen.**
Es reicht nicht, ein Tutorial durchzuklicken und zu denken, man hat es verstanden.
Erst wenn du in eigenen Worten erklären kannst, was du gelernt hast, wo du
gestolpert bist und wie du das Problem gelöst hast, hast du es wirklich
verstanden. Schreiben zwingt dich, dein Wissen zu sortieren. Das ist kein
Overhead – das ist ein Teil des Lernens selbst.

**Dein persönliches Portfolio für die Zukunft.**
In zwei Jahren sitzt du im Vorstellungsgespräch und jemand fragt: „Zeig mir,
was du in deiner Ausbildung gemacht hast." Dann zeigst du kein leeres GitHub-
Profil, sondern ein gepflegtes Repository mit Wochenberichten, Projektreflexionen
und konkreten Code-Beispielen. Das ist ein handfester Beweis deiner Entwicklung –
besser als jedes Zeugnis.

**Grundlage für Quartalsgespräche.**
Alle drei Monate triffst du dich mit deinem Ausbildner zu einem strukturierten
Gespräch über deinen Fortschritt. Ohne Dokumentation ist das ein vages
„Wie läuft's so?" Mit deiner Lerndoku habt ihr eine gemeinsame Basis: konkrete
Ziele, messbare Fortschritte, ehrliche Einschätzungen. Das macht das Gespräch
besser für euch beide.

---

## Deine zwei GitHub-Repositories

Du arbeitest während der Ausbildung mit **zwei separaten Repositories**:

### 1. `vorname-nachname-lerndoku` (dieses Repository)

Das ist dein **Lerntagebuch**. Hier landet:

- Wöchentliche Lernberichte (Was habe ich gelernt? Was war schwierig?)
- Quartalsziele (Was will ich in den nächsten drei Monaten erreichen?)
- Quartalreflexionen (Was habe ich wirklich erreicht? Was nicht?)
- Selbsteinschätzungen (Wo stehe ich gerade wirklich?)
- Projektreflexionen (Rückblick auf jedes abgeschlossene Übungsprojekt)
- Nützliche Ressourcen und Lesezeichen

Dieser Repo ist **dein persönlicher Lernraum**. Schreib ehrlich, auch wenn
etwas nicht gut gelaufen ist. Dein Ausbildner liest mit – aber der Zweck ist
nicht Kontrolle, sondern gemeinsames Wachstum.

### 2. `vorname-nachname-projekte`

Das ist dein **Code-Repository**. Hier liegen alle Übungsprojekte:

- `P01-hello-ci` — Erstes Projekt, CI/CD Grundlagen
- `P02-library-api` — REST API mit Spring Boot
- `P03-library-frontend` — Angular Frontend
- `P04-library-fullstack` — Full-Stack Integration
- `P05-library-secured` — Security und Authentifizierung
- `P06-library-tested` — Testing und Qualitätssicherung
- `P07-library-deployed` — Deployment auf Kubernetes

Die Projektreflexionen schreibst du **nicht** in `vorname-nachname-projekte`,
sondern hier in `vorname-nachname-lerndoku` unter `projekte/`.

---

## Struktur dieses Repositories

```
lerndoku/
├── README.md                        ← Dieser Leitfaden
│
├── quartal/
│   ├── Q3/                          ← 3. Quartal (z.B. Juli–September Lehrjahr 1)
│   │   ├── ziele.md                 ← Quartalsziele (Anfang des Quartals ausfüllen)
│   │   ├── woche-01.md              ← Wochenbericht Woche 1
│   │   ├── woche-02.md
│   │   ├── ...
│   │   ├── woche-12.md              ← Wochenbericht Woche 12
│   │   ├── reflexion.md             ← Quartalreflexion (Ende des Quartals)
│   │   └── selbsteinschaetzung.md   ← Selbsteinschätzung (Ende des Quartals)
│   │
│   ├── Q4/                          ← 4. Quartal (Oktober–Dezember Lehrjahr 1)
│   │   ├── ziele.md
│   │   ├── woche-01.md ... woche-13.md
│   │   ├── reflexion.md
│   │   └── selbsteinschaetzung.md
│   │
│   ├── Q5/ ...                      ← Lehrjahr 2 beginnt
│   └── Q6/ ...
│
├── projekte/
│   ├── P01-reflexion.md             ← Reflexion nach Abschluss von Projekt P01
│   ├── P02-reflexion.md
│   ├── P03-reflexion.md
│   ├── P04-reflexion.md
│   ├── P05-reflexion.md
│   ├── P06-reflexion.md
│   └── P07-reflexion.md
│
└── ressourcen/
    └── lesezeichen.md               ← Nützliche Links, Bücher, Tools
```

---

## Wie oft pflegen?

| Dokument | Zeitpunkt | Zeitaufwand |
|---|---|---|
| Wochenbericht | Jeden Freitagnachmittag (oder Montagmorgen) | 15–20 Minuten |
| Quartalsziele | Erste Woche eines neuen Quartals | 30–45 Minuten |
| Quartalreflexion | Letzte Woche eines Quartals | 45–60 Minuten |
| Selbsteinschätzung | Letzte Woche eines Quartals (zusammen mit Reflexion) | 20–30 Minuten |
| Projektreflexion | Direkt nach Abschluss eines Projekts | 30–45 Minuten |
| Lesezeichen | Laufend, wenn du etwas Nützliches findest | 2–5 Minuten |

**Wochenbericht:** Schreib ihn am Ende jeder Woche, solange die Eindrücke noch
frisch sind. Montag-morgen ist oft zu spät – bis dahin hat man vieles vergessen.
Freitagmittag, direkt nach der Arbeit, ist ideal.

**Quartalsdokumente:** Lass dir Zeit für die Quartalreflexion und
Selbsteinschätzung – das sind die wichtigsten Dokumente. Plane dafür einen
ruhigen Vormittag ein, nicht schnell zwischen zwei Meetings.

---

## Tipps zum Schreiben

**Kurz und ehrlich schlägt lang und aufgebauscht.**
Niemand erwartet Roman-Länge. Drei ehrliche Sätze darüber, warum du mit
Dependency Injection gekämpft hast, sind wertvoller als ein ausschweifender
Bericht, der beschönigt. Qualität vor Quantität.

**Schreib für dein zukünftiges Ich.**
In einem Jahr wirst du diesen Bericht lesen und froh sein, dass du notiert hast,
warum du damals Hibernate-Sessions so verwirrend fandst – und wie du es
schliesslich verstanden hast. Das ist wertvoller als jedes Tutorial.

**Dokumentiere auch Misserfolge.**
Ein Wochenbericht, in dem alles super war, ist meistens nicht glaubwürdig.
Echtes Lernen geht durch Fehler. „Diese Woche habe ich drei Stunden damit
verbracht, einen Fehler zu finden, der eine einzige falsche Annotation war" –
das ist wertvoll. Das ist Ausbildung. Schreib es auf.

**Nutze Commit-Messages als Struktur.**
Nach jedem Wochenbericht machst du einen Commit mit einer aussagekräftigen
Message, z.B. `docs: Wochenbericht Q3-W04`. So siehst du in der Git-History
sofort, wann was dokumentiert wurde.

**Keine Angst vor der Templates.**
Die Templates in `templates/` sind Vorschläge, keine Zwangsjacken. Wenn du
eine Woche hattest, in der du nichts Nennenswertes gelernt hast – schreib das.
„Ich war diese Woche krank und konnte nicht viel machen" ist ein gültiger
Wochenbericht. Hauptsache, du schreibst etwas.

---

## Templates

Alle Templates liegen im Verzeichnis `templates/`:

| Template | Verwendung |
|---|---|
| `templates/wochenbericht.md` | Kopieren nach `quartal/Q?/woche-??.md` |
| `templates/quartalsziele.md` | Kopieren nach `quartal/Q?/ziele.md` |
| `templates/quartalreflexion.md` | Kopieren nach `quartal/Q?/reflexion.md` |
| `templates/selbsteinschaetzung-lehrling.md` | Kopieren nach `quartal/Q?/selbsteinschaetzung.md` |
| `templates/projektreflexion.md` | Kopieren nach `projekte/P0?-reflexion.md` |
| `templates/lesezeichen.md` | Einmalig nach `ressourcen/lesezeichen.md` kopieren |

---

## Workflow: So fängst du jede Woche an

```bash
# 1. Repository klonen (einmalig)
git clone https://github.com/allianz-tech/vorname-nachname-lerndoku.git
cd vorname-nachname-lerndoku

# 2. Neuen Wochenbericht erstellen
cp templates/wochenbericht.md quartal/Q3/woche-04.md

# 3. Bericht ausfüllen (in VS Code oder deinem Editor)
code quartal/Q3/woche-04.md

# 4. Commit und Push
git add quartal/Q3/woche-04.md
git commit -m "docs: Wochenbericht Q3-W04"
git push
```

---

*Letzte Aktualisierung: April 2026 | Allianz Technology SE – Ausbildung Software Engineering*
