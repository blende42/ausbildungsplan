# Ausbildungsplan – Applikationsentwickler bei Allianz Tech

Dieses Repository enthält den strukturierten Ausbildungsplan für die 2,5-jährige Softwareentwicklungsphase der Lehrausbildung zum Applikationsentwickler bei Allianz Tech.

**Ausbilder:** Peter Meyer  
**Ausbildungsbeginn Softwareentwicklungsphase:** ab Lehrjahr 2, 2. Halbjahr (Q3)  
**Dauer:** 8 Quartale (Q3–Q8, ca. 2,5 Jahre)

---

## Technologie-Stack

| Bereich | Technologie |
|---|---|
| Programmiersprache | Java 21 |
| IDEs | IntelliJ IDEA, Eclipse |
| Build | Maven |
| Versionskontrolle | GitHub Enterprise |
| Artefakt-Repository | JFrog Artifactory |
| CI/CD | Jenkins |
| Frontend | Angular |
| Infrastructure | Kubernetes auf Azure (AKS) |

---

## Struktur

```
ausbildungsplan/
│
├── 01_uebersicht/               # Gesamtübersicht der Ausbildungsphase
│   ├── README.md                # Masterplan: Ziele, Phasen, Roadmap
│   ├── skills-matrix.md         # Technische Skills-Matrix (Stufe 0–4 je Quartal)
│   └── soft-skills.md           # Soft Skills & Teamwork-Kompetenzen
│
├── 02_lehrjahre/                # Quartalsweise Lernziele
│   ├── lj2/Q3-Q4_lernziele.md  # Einsteiger: Java, Maven, Git, Testing
│   ├── lj3/Q5-Q6_lernziele.md  # Fortgeschritten: Spring Boot, CI/CD, Docker
│   └── lj4/Q7-Q8_lernziele.md  # Profi: Kubernetes, Angular, Abschlussprojekt
│
├── 03_projekte/                 # Aufeinander aufbauende Übungsprojekte
│   ├── P01_java-grundlagen/     # Java Konsolenapp: Bibliotheksverwaltung
│   ├── P02_maven-testing/       # Maven + JUnit 5 + Mockito
│   ├── P03_spring-boot-api/     # REST API mit Spring Boot 3
│   ├── P04_cicd-integration/    # Jenkins Pipeline + JFrog Artifactory
│   ├── P05_kubernetes/          # Docker + Kubernetes Deployment
│   ├── P06_angular-fullstack/   # Angular Frontend (Full-Stack)
│   └── P07_abschlussprojekt/    # Eigenständiges Abschlussprojekt
│
├── 04_bewertung/templates/      # Bewertungs- und Assessment-Templates
│   ├── quartalsbericht.md       # Quartalsweise Fortschrittsberichte
│   ├── code-review-checkliste.md# Checkliste für Code Reviews
│   └── selbsteinschaetzung.md   # Selbsteinschätzungsbogen für Lehrlinge
│
├── 05_onboarding/               # Einführungsmaterialien
│   ├── setup/dev-environment.md # Setup-Anleitung für alle Tools
│   └── best-practices/
│       ├── coding-standards.md  # Code Style, Naming, Commits
│       ├── git-workflow.md      # Git/GitHub Workflow
│       └── troubleshooting.md   # Häufige Probleme und Lösungen
│
└── 06_tracking/                 # Fortschritts-Tracking
    ├── tracking-system.md       # Modulübersicht + Tracking-Tabellen
    └── lehrling-template.md     # Template für individuelle Lehrlings-Dateien
```

---

## Schnellstart für neue Lehrlinge

1. **Entwicklungsumgebung einrichten** → [`05_onboarding/setup/dev-environment.md`](05_onboarding/setup/dev-environment.md)
2. **Git-Workflow verstehen** → [`05_onboarding/best-practices/git-workflow.md`](05_onboarding/best-practices/git-workflow.md)
3. **Coding Standards lesen** → [`05_onboarding/best-practices/coding-standards.md`](05_onboarding/best-practices/coding-standards.md)
4. **Erstes Projekt starten** → [`03_projekte/P01_java-grundlagen/README.md`](03_projekte/P01_java-grundlagen/README.md)

## Schnellstart für Ausbildner

1. **Gesamtüberblick** → [`01_uebersicht/README.md`](01_uebersicht/README.md)
2. **Skills-Matrix** → [`01_uebersicht/skills-matrix.md`](01_uebersicht/skills-matrix.md)
3. **Neuen Lehrling anlegen** → [`06_tracking/lehrling-template.md`](06_tracking/lehrling-template.md) kopieren und ausfüllen
4. **Quartalsbericht erstellen** → [`04_bewertung/templates/quartalsbericht.md`](04_bewertung/templates/quartalsbericht.md)

---

## Projekt-Übersicht

| Projekt | Technologien | Quartal | Dauer |
|---|---|---|---|
| P01 Bibliotheksverwaltung (Konsole) | Java 21, OOP, Collections, File I/O | Q3 | 3–4 Wochen |
| P02 Maven & Testing | Maven, JUnit 5, Mockito, JaCoCo | Q4 | 2–3 Wochen |
| P03 Spring Boot REST API | Spring Boot 3, JPA, H2/PostgreSQL | Q5 | 4–5 Wochen |
| P04 CI/CD Pipeline | Jenkins, JFrog Artifactory, SonarQube | Q6 | 2–3 Wochen |
| P05 Kubernetes Deployment | Docker, Kubernetes, AKS, Helm | Q7 | 3–4 Wochen |
| P06 Angular Full-Stack | Angular, TypeScript, Angular Material | Q7–Q8 | 4–5 Wochen |
| P07 Abschlussprojekt | Alle Technologien | Q8 | 8–10 Wochen |
