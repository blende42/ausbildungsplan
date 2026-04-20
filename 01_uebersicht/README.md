# Ausbildungsplan Softwareentwicklung – Allianz Tech
## Applikationsentwickler (EFZ) – Softwareentwicklungsphase (2,5 Jahre)

> Dieser Plan deckt die Softwareentwicklungsphase der Ausbildung ab. Das erste Lehrjahr (BBC-Grundlagen) sowie die ersten 6 Monate des zweiten Lehrjahres (DBA/Batch und Datawarehouse) sind nicht Bestandteil dieses Dokuments.

---

## Ziele der Softwareentwicklungsphase

Die Softwareentwicklungsphase bei Allianz Tech hat das Ziel, Lernende von Grund auf zu handlungsfähigen Softwareentwicklern auszubilden, die eigenständig in einem professionellen Entwicklungsumfeld arbeiten können. Am Ende der Ausbildung soll der Lernende:

1. **Technische Grundkompetenz** besitzen: Vollständiges Verständnis von Java-Entwicklung mit modernen Frameworks (Spring Boot), Buildmanagement (Maven), Versionskontrolle (Git/GitHub Enterprise) und automatisierten Tests (JUnit 5, Mockito).

2. **CI/CD und DevOps verstehen**: Eigenständig Jenkins-Pipelines konfigurieren, Artefakte über JFrog Artifactory verwalten und containerisierte Anwendungen in Kubernetes auf Azure deployen können.

3. **Frontend-Kenntnisse aufbauen**: Angular-Applikationen mit TypeScript entwickeln und REST-APIs aus dem Frontend konsumieren können.

4. **Professionelle Arbeitsweise** praktizieren: Code Reviews durchführen, Pull Requests schreiben, agile Methoden (Scrum/Kanban) anwenden und im Team kollaborieren.

5. **Eigenverantwortung übernehmen**: Gegen Ende der Ausbildung kleinere Features selbstständig analysieren, implementieren, testen und in Produktion bringen.

6. **Nachwuchsförderung**: Im letzten Lehrjahr jüngere Lernende begleiten und Wissen weitergeben.

---

## Phasenübersicht – 8 Quartale (Q1–Q8)

Die Softwareentwicklungsphase beginnt in der zweiten Hälfte des 2. Lehrjahres (Q1) und endet mit dem Abschlussprojekt am Ende des 4. Lehrjahres (Q8). Die Quartalsbezeichnungen Q1–Q8 beziehen sich ausschliesslich auf diese Phase.

| Quartal | Lehrjahr | Zeitraum (ca.) | Schwerpunkt | Stufe |
|---------|----------|----------------|-------------|-------|
| Q1 | LJ2 | Monat 7–9 | Java-Grundlagen, Entwicklungsumgebung, Git-Workflow | Einsteiger |
| Q2 | LJ2 | Monat 10–12 | OOP, Maven, erstes Mini-Projekt, Unit Tests | Einsteiger |
| Q3 | LJ3 | Monat 13–15 | Spring Boot, REST APIs, Datenbankanbindung | Grundkenntnisse |
| Q4 | LJ3 | Monat 16–18 | CI/CD mit Jenkins, JFrog Artifactory, Code Quality | Grundkenntnisse |
| Q5 | LJ3 | Monat 19–21 | Spring Boot vertieft, Microservices-Konzepte, Testing-Strategien | Fortgeschritten |
| Q6 | LJ4 | Monat 22–24 | Docker, Kubernetes Grundlagen, Azure-Deployment | Fortgeschritten |
| Q7 | LJ4 | Monat 25–27 | Angular/TypeScript, Full-Stack-Entwicklung, Architekturentscheidungen | Fortgeschritten |
| Q8 | LJ4 | Monat 28–30 | Abschlussprojekt, Mentoring, Präsentation, Abschlussprüfung | Expert |

> **Hinweis zu Quartalen:** Ein "Quartal" entspricht hier ca. 3 Monaten Arbeitszeit im Betrieb. BBC-Blockkurse, Ferien und Prüfungszeiten reduzieren die verfügbare Arbeitszeit.

---

## Technologie-Roadmap

Die folgende Tabelle zeigt, wann welche Technologie eingeführt und auf welches Niveau vertieft wird.

| Technologie | Einführung | Grundkenntnisse | Praktisch anwenden | Vertieft / Expert |
|------------|------------|-----------------|-------------------|-------------------|
| **Java 21 Core** | Q1 | Q1–Q2 | Q2–Q3 | Q4–Q8 |
| **Eclipse IDE** | Q1 | Q1 | Q1–Q2 | – |
| **IntelliJ IDEA** | Q2 | Q2 | Q2–Q8 | Q5 |
| **Maven** | Q1 | Q1–Q2 | Q3 | Q4 |
| **Git / GitHub Enterprise** | Q1 | Q1–Q2 | Q2–Q4 | Q5–Q8 |
| **JUnit 5 / Mockito** | Q2 | Q2–Q3 | Q3–Q4 | Q5–Q8 |
| **Spring Boot** | Q3 | Q3 | Q4–Q5 | Q6–Q8 |
| **REST APIs** | Q3 | Q3–Q4 | Q4–Q5 | Q6–Q8 |
| **SQL / Datenbanken** | Q3 | Q3–Q4 | Q4–Q5 | Q6–Q8 |
| **Jenkins CI/CD** | Q4 | Q4 | Q4–Q5 | Q6–Q8 |
| **JFrog Artifactory** | Q4 | Q4 | Q5 | Q6–Q8 |
| **SonarQube / Code Quality** | Q4 | Q4–Q5 | Q5–Q6 | Q7–Q8 |
| **Docker** | Q5 | Q5–Q6 | Q6 | Q7–Q8 |
| **Kubernetes auf Azure** | Q6 | Q6 | Q6–Q7 | Q8 |
| **Angular / TypeScript** | Q7 | Q7 | Q7–Q8 | Q8 |
| **Agile / Scrum** | Q1 | Q1–Q2 | Q3–Q4 | Q5–Q8 |

---

## Lernprinzipien

### 1. Learning by Doing
Der grösste Lerneffekt entsteht durch das eigenständige Lösen echter Probleme. Jedes Quartal enthält mindestens ein konkretes Übungsprojekt oder eine reale Aufgabe aus dem Tagesgeschäft. Theorie wird immer mit direkter praktischer Anwendung verbunden.

### 2. Scaffolded Independence (begleitete Selbstständigkeit)
In frühen Quartalen (Q1–Q3) arbeitet der Lernende eng mit dem Mentor zusammen, erhält klare Aufgabenstellungen und regelmässiges Feedback. Mit jedem Quartal wird die Selbstständigkeit schrittweise erhöht – weniger Vorgaben, mehr eigene Entscheidungen.

### 3. Mentoring und Pair Programming
Ein erfahrener Entwickler aus dem Team begleitet den Lernenden als primärer Mentor. Wöchentliche 1:1-Gespräche (ca. 30 Minuten) dienen der Reflexion und Zielklärung. Pair Programming wird aktiv eingesetzt, um Techniken direkt zu vermitteln.

### 4. Code Reviews als Lerninstrument
Alle Arbeiten des Lernenden werden über Pull Requests eingereicht und durch den Mentor oder Teamkollegen reviewed. Ab Q4 gibt der Lernende selbst regelmässig Code Reviews ab, zunächst mit Unterstützung, später eigenständig.

### 5. Fehlerkultur und Reflexion
Fehler sind explizit erlaubt und erwünscht, solange sie reflektiert werden. Nach jedem abgeschlossenen Projekt oder grösseren Aufgabe findet eine kurze Retrospektive statt: Was lief gut? Was würde ich anders machen?

### 6. Vernetzung mit dem Schulstoff
Der Lernplan ist bewusst auf die BBC-Schulblöcke abgestimmt. Themen, die in der Schule theoretisch behandelt werden, werden im Betrieb zeitnah praktisch vertieft. Der Lernende führt ein Lerntagebuch (Markdown in GitHub), in dem er Querverbindungen dokumentiert.

### 7. Realitätsnähe
Sobald der Lernende ausreichend Grundkenntnisse hat (ab Q3), arbeitet er soweit wie möglich an echten Tickets aus dem Team-Backlog mit – unter Begleitung. Dadurch lernt er den vollständigen professionellen Entwicklungszyklus kennen: Anforderungsanalyse, Umsetzung, Testing, Code Review, Deployment.

---

## Übungsprojekte – Übersicht

| Projekt | Quartal | Beschreibung |
|---------|---------|--------------|
| **P01** | Q1–Q2 | Konsolenprogramm in Java: einfache Datenverwaltung (z.B. Kontaktliste), OOP-Grundlagen, Maven-Build |
| **P02** | Q2–Q3 | Erweiterung von P01: Unit Tests mit JUnit/Mockito, GitHub-Workflow mit Branches und PRs |
| **P03** | Q3–Q4 | Spring Boot REST API: einfache CRUD-Applikation mit H2-Datenbank, Swagger-Dokumentation |
| **P04** | Q4–Q5 | CI/CD-Pipeline für P03: Jenkins-Pipeline, JFrog-Integration, SonarQube-Analyse |
| **P05** | Q5–Q6 | Microservice mit Docker-Containerisierung und Deployment auf Kubernetes (Azure AKS) |
| **P06** | Q6–Q7 | Full-Stack-Applikation: Angular-Frontend konsumiert P05-REST-API |
| **P07** | Q7–Q8 | Abschlussprojekt: eigenständig gewählte oder vorgegebene Applikation, vollständiger Stack, Präsentation |

---

## Rollen und Verantwortlichkeiten

| Rolle | Person | Aufgabe |
|-------|--------|---------|
| **Berufsbildner** | tbd | Gesamtverantwortung Ausbildung, Beurteilung, BBC-Koordination |
| **Fachmentor** | tbd | Wöchentliche technische Begleitung, Code Reviews, Aufgabenstellung |
| **Team** | Entwicklungsteam | Integration des Lernenden in Daily Standups, Sprint Planning, Review |
| **Lernender** | Auszubildende/r | Eigenverantwortliches Lernen, Lerntagebuch führen, Fragen stellen |

---

## Bewertung und Fortschrittskontrolle

- **Quartalsreflexion**: Am Ende jedes Quartals füllt der Lernende eine Selbstbeurteilung aus (Skills-Matrix). Der Mentor gibt ein Feedback dazu.
- **Halbjahrsgespräch**: Alle 6 Monate findet ein formelles Gespräch mit Berufsbildner und Mentor statt, inkl. Zielvereinbarung für das nächste Halbjahr.
- **Projektnachweise**: Jedes Übungsprojekt wird mit einem kurzen technischen Write-up dokumentiert (README + Architekturnotizen).
- **IPA-Vorbereitung**: Ab Q6 werden gezielt Themen vertieft, die für die betriebliche Abschlussprüfung (IPA) relevant sind.

---

## Verlinkung zu Quartalsplänen

- [Q1–Q2: Lernziele LJ2](../02_lehrjahre/lj2/Q1-Q2_lernziele.md)
- [Q3–Q4: Lernziele LJ2/LJ3](../02_lehrjahre/lj2/Q3-Q4_lernziele.md)
- [Q5–Q6: Lernziele LJ3](../02_lehrjahre/lj3/Q5-Q6_lernziele.md)
- [Q7–Q8: Lernziele LJ4](../02_lehrjahre/lj4/Q7-Q8_lernziele.md)
- [Skills-Matrix](./skills-matrix.md)
- [Soft Skills](./soft-skills.md)
