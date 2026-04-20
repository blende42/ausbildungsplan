# Tracking-System für Lehrlings-Fortschritt

**Abteilung:** Softwareentwicklung – Allianz Tech
**Letzte Aktualisierung:** April 2026
**Verantwortlich:** Ausbilder / Teamleitung

---

## Beschreibung des Systems

Dieses Dokument beschreibt das Tracking-System für den Ausbildungsfortschritt und enthält die übergreifenden Tracking-Tabellen für alle Auszubildenden.

### Wie funktioniert das System?

Das Tracking basiert auf einfachen Markdown-Tabellen, die manuell gepflegt werden. Kein kompliziertes Tool, keine Automatisierung – Übersichtlichkeit hat Vorrang.

**Pflegefrequenz:**
- **Monatlich:** Modul-Status aktualisieren
- **Quartalsende:** Quartalsbewertung eintragen, Skills-Matrix aktualisieren
- **Bei Projektabschluss:** Projektbewertung sofort eintragen
- **Jährlich:** Gesamtreview, Jahresziele prüfen

**Wo liegt was?**
```
06_tracking/
├── tracking-system.md        ← Übergreifende Tabellen (diese Datei)
├── lehrling-template.md      ← Template für individuelle Lehrlings-Dateien
├── lehrling-max-mustermann.md   ← Individuelle Datei (aus Template kopiert)
└── lehrling-erika-muster.md     ← Individuelle Datei (aus Template kopiert)
```

---

## Legende: Status-Symbole

| Symbol | Bedeutung | Beschreibung |
|:---:|---|---|
| ⬜ | Noch nicht begonnen | Das Thema wurde noch nicht angegangen |
| 🟡 | In Bearbeitung | Aktiv in diesem Quartal in Arbeit |
| ✅ | Abgeschlossen | Ziele vollständig erreicht, Grundkompetenz vorhanden |
| ⭐ | Übertroffen | Erwartungen deutlich übertroffen, kann andere unterstützen |

---

## Modul-Tracking Tabelle

Alle Ausbildungsmodule von Q3 bis Q8. Status wird monatlich aktualisiert.

> **Hinweis:** Q1 und Q2 sind die BBC-Grundausbildung (externe Schule), hier beginnt die fachliche Vertiefung ab Q3.

### Ausbildungsjahr 1 – Grundlagen (Q3–Q4)

| # | Modul | Q-Ziel | Status | Abgeschlossen am | Notizen |
|---|---|---|:---:|---|---|
| M01 | Java Grundlagen (Syntax, Typen, Operatoren) | Q3 | ⬜ | — | |
| M02 | Java OOP Grundlagen (Klassen, Objekte, Vererbung) | Q3 | ⬜ | — | |
| M03 | Java OOP Vertiefung (Interfaces, abstrakte Klassen, Polymorphismus) | Q3 | ⬜ | — | |
| M04 | Java Collections Framework (List, Map, Set) | Q3 | ⬜ | — | |
| M05 | Java Ausnahmebehandlung (Exceptions, try-catch-finally) | Q3 | ⬜ | — | |
| M06 | Java I/O und Streams | Q3 | ⬜ | — | |
| M07 | Maven Build-System (Grundlagen, pom.xml, Lifecycle) | Q3 | ⬜ | — | |
| M08 | Maven Dependency Management (Scopes, BOM, Konflikte) | Q4 | ⬜ | — | |
| M09 | JUnit 5 Testing (Unit Tests, Assertions, Lifecycle) | Q4 | ⬜ | — | |
| M10 | Mockito (Mocks, Stubs, Spies) | Q4 | ⬜ | — | |
| M11 | Git Grundlagen (clone, add, commit, push, pull) | Q3 | ⬜ | — | |
| M12 | Git Workflow (Branching, PRs, Code Reviews) | Q4 | ⬜ | — | |
| M13 | Entwicklungsumgebung (IntelliJ, Maven, JDK einrichten) | Q3 | ⬜ | — | Priorität 1 am ersten Tag |
| M14 | Coding Standards & Conventions | Q3 | ⬜ | — | |
| M15 | Agile Grundlagen (Scrum, Sprint, Backlog, Daily) | Q4 | ⬜ | — | |

### Ausbildungsjahr 2 – Backend-Entwicklung (Q5–Q6)

| # | Modul | Q-Ziel | Status | Abgeschlossen am | Notizen |
|---|---|---|:---:|---|---|
| M16 | Spring Framework Grundlagen (IoC, DI, Beans, Kontext) | Q5 | ⬜ | — | |
| M17 | Spring Boot Basics (Auto-Configuration, Starter, Properties) | Q5 | ⬜ | — | |
| M18 | Spring Boot Web (REST API, Controller, RequestMapping) | Q5 | ⬜ | — | |
| M19 | REST API Design (HTTP-Methoden, Status Codes, URI-Design) | Q5 | ⬜ | — | |
| M20 | Spring Data JPA Grundlagen (Entities, Repositories) | Q5 | ⬜ | — | |
| M21 | JPA/Hibernate Vertiefung (Relationships, JPQL, N+1 Problem) | Q6 | ⬜ | — | |
| M22 | Datenbankgrundlagen (SQL, Joins, Transaktionen) | Q5 | ⬜ | — | |
| M23 | Spring Boot Testing (MockMvc, @SpringBootTest, Testcontainers) | Q6 | ⬜ | — | |
| M24 | Spring Security Grundlagen (Authentication, Authorization) | Q6 | ⬜ | — | |
| M25 | Logging und Monitoring (SLF4J, Logback, Actuator, Metriken) | Q6 | ⬜ | — | |
| M26 | API Dokumentation mit Swagger/OpenAPI | Q6 | ⬜ | — | |
| M27 | JFrog Artifactory (Repository Manager, Deploy, Pull) | Q5 | ⬜ | — | |
| M28 | Jenkins CI/CD Grundlagen (Pipeline, Stages, Agents) | Q5 | ⬜ | — | |
| M29 | Jenkins Fortgeschritten (Shared Libraries, Blue Ocean, Credentials) | Q6 | ⬜ | — | |
| M30 | Code-Qualität (SonarQube, Coverage, Code Smells, Refactoring) | Q6 | ⬜ | — | |

### Ausbildungsjahr 3 – Cloud & Frontend (Q7–Q8)

| # | Modul | Q-Ziel | Status | Abgeschlossen am | Notizen |
|---|---|---|:---:|---|---|
| M31 | Docker Grundlagen (Images, Container, Dockerfile) | Q7 | ⬜ | — | |
| M32 | Docker Compose (Multi-Container Anwendungen lokal) | Q7 | ⬜ | — | |
| M33 | Kubernetes Grundlagen (Pods, Deployments, Services) | Q7 | ⬜ | — | |
| M34 | Kubernetes Konfiguration (ConfigMaps, Secrets, RBAC) | Q7 | ⬜ | — | |
| M35 | kubectl Werkzeuge und Debugging | Q7 | ⬜ | — | |
| M36 | Azure Grundlagen (Ressourcen, AKS, Azure AD) | Q7 | ⬜ | — | |
| M37 | Azure AKS (Cluster verwalten, Deployments, Monitoring) | Q8 | ⬜ | — | |
| M38 | Microservices-Architektur (Patterns, Service Discovery, API Gateway) | Q7 | ⬜ | — | |
| M39 | TypeScript Grundlagen (Typen, Interfaces, Klassen) | Q7 | ⬜ | — | |
| M40 | Angular Grundlagen (Komponenten, Module, Data Binding) | Q7 | ⬜ | — | |
| M41 | Angular Services, HTTP und Routing | Q8 | ⬜ | — | |
| M42 | Angular Testing (Karma, Jasmine, TestBed) | Q8 | ⬜ | — | |
| M43 | Sicherheitsgrundlagen (OWASP Top 10, Input-Validierung, HTTPS) | Q8 | ⬜ | — | |
| M44 | Performance-Analyse und Optimierung | Q8 | ⬜ | — | |
| M45 | Abschlussprojekt: Konzeption | Q7 | ⬜ | — | Start: Beginn Q7 |
| M46 | Abschlussprojekt: Implementierung | Q7–Q8 | ⬜ | — | |
| M47 | Abschlussprojekt: Präsentation & Dokumentation | Q8 | ⬜ | — | Abgabe: Ende Q8 |

---

## Projekt-Tracking Tabelle

Abgeschlossene Projekte aller Auszubildenden auf einen Blick. Jedes Projekt hat eine eindeutige ID.

### Projektliste

| Projekt-ID | Projekttitel | Beschreibung | Q-Ziel |
|---|---|---|---|
| P01 | Java Basics – Taschenrechner | Einfacher CLI-Taschenrechner mit OOP-Konzepten | Q3 |
| P02 | Maven & Unit Tests – Library Manager | Bibliotheksverwaltung mit vollständiger Test-Suite | Q4 |
| P03 | Spring Boot REST API – Produkt-Service | CRUD-REST-API für Produktverwaltung mit Datenbank | Q5 |
| P04 | CI/CD-Pipeline – Automatisierter Build | Jenkins-Pipeline für P03 mit Artifactory-Integration | Q5 |
| P05 | Full-Stack – Aufgabenverwaltung | Spring Boot Backend + Angular Frontend, komplett integriert | Q6 |
| P06 | Container & Cloud – Microservice Deploy | P05 dockerisiert und auf AKS deployed, mit Monitoring | Q7 |
| P07 | Abschlussprojekt – Eigenständige Anwendung | Eigenständig konzipiertes und umgesetztes Projekt | Q8 |

### Bewertungs-Tracking

| Projekt-ID | Auszubildende/r | Start | Abgeschlossen | Bewertung (1–10) | Notizen |
|---|---|---|---|:---:|---|
| P01 | — | — | — | — | |
| P02 | — | — | — | — | |
| P03 | — | — | — | — | |
| P04 | — | — | — | — | |
| P05 | — | — | — | — | |
| P06 | — | — | — | — | |
| P07 | — | — | — | — | |

**Bewertungsskala:**

| Punkte | Bedeutung |
|:---:|---|
| 9–10 | Hervorragend – Weit über den Erwartungen, vorbildliche Qualität |
| 7–8 | Gut – Erwartungen erfüllt und teilweise übertroffen |
| 5–6 | Befriedigend – Grundlegende Anforderungen erfüllt |
| 3–4 | Ausreichend – Verbesserungsbedarf vorhanden, Ziel knapp nicht erreicht |
| 1–2 | Nicht bestanden – Wesentliche Anforderungen nicht erfüllt, Nachbearbeitung erforderlich |

---

## Skills-Matrix Tracking

Aktueller Stand aller technischen und fachlichen Kompetenzen. Für individuelle Details: `lehrling-[name].md`.

### Bewertungssystem Skills

| Level | Symbol | Bedeutung |
|:---:|:---:|---|
| 0 | ⬜ | Kein Vorwissen |
| 1 | 🟦 | Grundkenntnisse (einfache Aufgaben mit Anleitung) |
| 2 | 🟩 | Praktische Kenntnisse (selbständig bei bekannten Problemen) |
| 3 | 🟨 | Fortgeschritten (löst neue Probleme, erklärt anderen) |
| 4 | 🟧 | Experte (Architekturentscheidungen, Mentoring) |

### Übergreifende Skills-Matrix

| Skill-Bereich | Skill | Ziel (Ausbildungsende) |
|---|---|:---:|
| **Programmierung** | Java 21 – Kernsprache | 🟨 |
| | Java – OOP & Design Patterns | 🟨 |
| | Java – Streams & Functional | 🟩 |
| | Java – Concurrency Basics | 🟩 |
| | TypeScript / JavaScript | 🟩 |
| **Frameworks** | Spring Boot | 🟨 |
| | Spring Data JPA | 🟩 |
| | Spring Security Grundlagen | 🟩 |
| | Angular | 🟩 |
| **Datenbanken** | SQL Grundlagen | 🟩 |
| | JPA/Hibernate | 🟩 |
| | Datenbankmodellierung | 🟦 |
| **Build & CI/CD** | Maven | 🟨 |
| | Jenkins CI/CD | 🟩 |
| | JFrog Artifactory | 🟩 |
| **Container & Cloud** | Docker | 🟩 |
| | Kubernetes / kubectl | 🟩 |
| | Azure AKS | 🟦 |
| | Azure CLI | 🟦 |
| **Testing** | JUnit 5 | 🟨 |
| | Mockito | 🟩 |
| | Integration Tests | 🟩 |
| **Code-Qualität** | Clean Code | 🟩 |
| | SonarQube | 🟩 |
| | Code Reviews | 🟩 |
| **Versionsverwaltung** | Git | 🟨 |
| | GitHub Enterprise | 🟩 |
| | Branching-Strategien | 🟩 |
| **Soft Skills** | Problemlösung & Debugging | 🟨 |
| | Dokumentation | 🟩 |
| | Teamarbeit & Kommunikation | 🟨 |
| | Präsentation technischer Themen | 🟩 |

---

## Quartals-Überblick (alle Auszubildenden)

| Quartal | Zeitraum | Fokus | Kernprojekte |
|---|---|---|---|
| Q3 | Monat 7–9 | Java Grundlagen, IDE, Git | P01 – Taschenrechner |
| Q4 | Monat 10–12 | OOP, Testing, Maven | P02 – Library Manager |
| Q5 | Monat 13–15 | Spring Boot, REST, JPA | P03 – Produkt-Service, P04 – Pipeline |
| Q6 | Monat 16–18 | Testing, Security, Code-Qualität | P05 – Full-Stack App |
| Q7 | Monat 19–21 | Docker, Kubernetes, Azure, Angular | P06 – Container Deploy |
| Q8 | Monat 22–24 | Abschlussprojekt, Präsentation | P07 – Abschlussprojekt |

---

## Hinweise zur Pflege

### Wer pflegt was?

| Aufgabe | Verantwortlich | Frequenz |
|---|---|---|
| Modul-Status aktualisieren | Ausbilder gemeinsam mit Auszubildendem | Monatlich, letzter Freitag |
| Projektbewertung eintragen | Ausbilder | Unmittelbar nach Projektabgabe |
| Skills-Matrix aktualisieren | Ausbilder nach Gespräch mit Auszubildendem | Quartalsende |
| Individuelle Lehrlings-Datei | Ausbilder + Auszubildende/r gemeinsam | Monatlich |
| Jahresziele prüfen | Ausbilder + Abteilungsleitung | Halbjährlich |

### Qualitätssicherung

1. **Kein Eintrag ohne Beleg** – Modul-Status wird nur auf ✅ gesetzt, wenn der Auszubildende das Thema demonstrieren kann (z.B. durch Projekt-Code, mündliche Frage oder Code-Review)
2. **Ehrlichkeit vor Schönfärberei** – ein 🟡 "In Bearbeitung" ist besser als ein falsches ✅
3. **Notizen nutzen** – kurze Stichpunkte helfen beim nächsten Review (z.B. "OOP gut verstanden, Interfaces noch üben")
4. **Git-Versionierung** – Diese Datei liegt in Git, Änderungshistorie ist automatisch vorhanden

### Quartalsgespräch-Checkliste

Am Ende jeden Quartals (gemeinsames Gespräch Ausbilder + Auszubildende/r):

- [ ] Modul-Status für das vergangene Quartal final setzen
- [ ] Projekte bewerten und dokumentieren
- [ ] Skills-Matrix aktualisieren
- [ ] Ziele für das nächste Quartal besprechen und dokumentieren
- [ ] Stärken und Verbesserungspotenziale besprechen
- [ ] Individuelle Lehrlings-Datei aktualisieren
- [ ] Nächster Termin vereinbaren
