# P07 – Abschlussprojekt: Eigenständige Applikation

## Projektübersicht

Das Abschlussprojekt ist der Höhepunkt deiner Ausbildung bei Allianz Tech. Du planst, entwirfst und baust eine vollständige Applikation – von der Idee bis zum laufenden Kubernetes-Deployment – eigenständig. Du triffst alle wesentlichen Architekturentscheidungen selbst, holst dir bei Bedarf gezielt Unterstützung und präsentierst deine Arbeit am Ende vor dem Team.

Dieses Projekt zeigt, was du in der Ausbildung gelernt hast. Es geht nicht darum, perfekten Code zu schreiben, sondern darum, dass du professionell arbeitest, Entscheidungen begründen kannst und zeigst, dass du das Handwerk verstehst.

**Voraussetzungen:** P01–P06 abgeschlossen (oder weitgehend abgeschlossen).

**Zeitaufwand:** 8–10 Wochen

---

## Lernziele

Nach Abschluss dieses Projekts kannst du:

- [ ] Eine Applikation von Grund auf selbst konzipieren und architekturell planen
- [ ] Technische Entscheidungen treffen und begründen (z. B. warum dieser Datenbanktyp, warum diese Schichtarchitektur)
- [ ] Den gesamten Entwicklungszyklus eigenständig durchlaufen: Idee → Design → Implementierung → Tests → Deployment
- [ ] Eine vollständige CI/CD-Pipeline für dein Projekt aufsetzen und betreiben
- [ ] Technische Dokumentation schreiben, die andere Entwickler einsetzen können
- [ ] Deine Arbeit überzeugend vor einem Fachpublikum präsentieren
- [ ] Feedback annehmen und konstruktiv umsetzen

---

## Pflichtanforderungen (Must-Haves)

Jedes Abschlussprojekt **muss** folgende technische Anforderungen erfüllen:

| # | Anforderung | Details |
|---|---|---|
| M01 | REST API | Spring Boot Backend mit mindestens 3 sinnvollen Entitäten und CRUD-Endpunkten |
| M02 | Datenbank | Persistente Datenspeicherung (H2 für Tests, PostgreSQL für Produktion) |
| M03 | Angular Frontend | UI für die wichtigsten Funktionen der Applikation |
| M04 | Testabdeckung | Mindestens 80% Zeilenabdeckung (Jacoco), Unit- und Integrationstests |
| M05 | CI/CD Pipeline | Jenkins-Pipeline: Build → Test → Docker Build → Push → Deploy |
| M06 | Kubernetes Deployment | Läuft auf dem Entwicklungs-Cluster, alle K8s-Ressourcen vorhanden |
| M07 | Dokumentation | `README.md` + API-Dokumentation (Swagger/OpenAPI) + Architektur-Übersicht |
| M08 | GitHub Repository | Saubere Git-History, sinnvolle Commit-Messages, kein Code ohne Tests |

### Optionale Erweiterungen (Nice-to-Have)

- Authentifizierung/Autorisierung (Spring Security, JWT)
- Caching (Spring Cache, Redis)
- Eventgetriebene Kommunikation (Kafka)
- Monitoring (Actuator, Prometheus, Grafana)
- Erweiterte Kubernetes-Features (HPA, PodDisruptionBudget)

---

## Prozess: Von der Idee bis zur Präsentation

### Phase 1: Ideenfindung (Woche 1)

Finde eine Idee für deine Applikation. Sie soll:

- **Einen echten Nutzen haben** – löse ein Problem, das dich interessiert
- **Technisch angemessen komplex sein** – weder zu einfach (CRUD-App mit 1 Entität) noch zu komplex (verteiltes System mit 10 Services)
- **Umsetzbar sein** – in 8–10 Wochen alleine realisierbar

**Ideenbeispiele (zur Inspiration):**

- Fitnesstracker: Workouts protokollieren, Fortschritt visualisieren
- Rezept-Manager: Rezepte verwalten, Einkaufslisten generieren
- Aufgabenverwaltung für Teams: Tasks, Sprints, Fortschritts-Dashboard
- Veranstaltungskalender: Events anlegen, Anmeldung verwalten
- Lernkarten-App: Karteikarten erstellen, Lernfortschritt tracken
- Inventar-System: Geräte/Materialien verwalten, Ausleihe tracken
- Film-/Serienempfehler: Gesehenes markieren, Bewertungen, Empfehlungen

**Tipp:** Wähle ein Thema, das dich wirklich interessiert. Du wirst 8–10 Wochen intensiv daran arbeiten.

### Phase 2: Proposal erstellen (Woche 2)

Erstelle ein schriftliches Proposal nach der Vorlage weiter unten in diesem Dokument. Das Proposal ist dein Vertrag mit dir selbst: Was baust du, und wie?

### Phase 3: Review mit Ausbildner (Ende Woche 2)

Präsentiere dein Proposal in einem 30-minütigen Review-Gespräch mit Peter Meyer. Ziel ist:
- Sicherstellen, dass der Umfang realistisch ist
- Technische Entscheidungen diskutieren
- Eventuelle Risiken frühzeitig identifizieren

Das Proposal muss **freigegeben** werden, bevor du mit der Implementierung beginnst.

### Phase 4: Implementierung (Woche 3–8)

Arbeite iterativ – nicht erst alles planen, dann alles bauen. Empfohlener Ansatz:

- **Woche 3–4:** Backend (Datenmodell, API-Endpunkte, Tests)
- **Woche 5–6:** Frontend (Komponenten, Services, Verbindung zum Backend)
- **Woche 7:** CI/CD Pipeline und Kubernetes-Deployment
- **Woche 8:** Feinschliff, Dokumentation, Testabdeckung prüfen

**Wöchentlicher Check-in** (15 Minuten) mit dem Ausbildner: Was habe ich gemacht? Was ist das nächste Ziel? Wo bin ich blockiert?

### Phase 5: Abschlusspräsentation (Woche 9–10)

Du präsentierst dein Projekt vor dem Team (ca. 20–30 Minuten + Fragen). Details dazu im Abschnitt "Präsentation" weiter unten.

---

## Proposal-Template

Fülle dieses Template aus und speichere es als `PROPOSAL.md` in deinem Projekt-Repository.

---

```markdown
# Abschlussprojekt-Proposal

**Lehrling:** [Dein Name]
**Datum:** [Datum]
**Ausbildner:** Peter Meyer
**Status:** Entwurf / Eingereicht / Freigegeben

---

## 1. Projektname und Beschreibung

**Name:** [Projektname]

**Kurzbeschreibung (2–3 Sätze):**
[Was macht die App? Welches Problem löst sie? Für wen ist sie gedacht?]

---

## 2. Fachliche Anforderungen

### Kernfunktionen (Muss)
1. [Funktion 1]
2. [Funktion 2]
3. [Funktion 3]
...

### Optionale Funktionen (Kann)
1. [Optionale Funktion 1]
2. [Optionale Funktion 2]

---

## 3. Datenmodell

Beschreibe die wichtigsten Entitäten und ihre Beziehungen.

**Entitäten:**
- `[Entity1]`: [Felder und Beschreibung]
- `[Entity2]`: [Felder und Beschreibung]
- `[Entity3]`: [Felder und Beschreibung]

**Beziehungen:**
- `[Entity1]` hat viele `[Entity2]` (One-to-Many)
- `[Entity2]` gehört zu genau einem `[Entity3]` (Many-to-One)

*(Optional: ER-Diagramm als Bild oder ASCII-Darstellung)*

---

## 4. API-Design (Grobplanung)

| Methode | Pfad | Beschreibung |
|---------|------|-------------|
| GET | /api/[resource] | Alle [Resource] abrufen |
| POST | /api/[resource] | Neue [Resource] anlegen |
| GET | /api/[resource]/{id} | Einzelne [Resource] abrufen |
| PUT | /api/[resource]/{id} | [Resource] aktualisieren |
| DELETE | /api/[resource]/{id} | [Resource] löschen |

---

## 5. Frontend-Komponenten (Grobplanung)

- `[Komponente1]`: [Was zeigt/macht diese Komponente?]
- `[Komponente2]`: [Was zeigt/macht diese Komponente?]
- `[Komponente3]`: [Was zeigt/macht diese Komponente?]

---

## 6. Tech-Stack und Begründung

| Technologie | Verwendung | Begründung |
|---|---|---|
| Java 21 / Spring Boot | Backend-API | [Warum?] |
| PostgreSQL | Datenbank | [Warum PostgreSQL und nicht H2 in Produktion?] |
| Angular | Frontend | [Warum?] |
| Kubernetes (AKS) | Deployment | [Warum?] |
| Jenkins | CI/CD | [Warum?] |

---

## 7. Zeitplan

| Woche | Ziel |
|---|---|
| Woche 1–2 | Proposal, Datenmodell, Projektsetup |
| Woche 3–4 | Backend: Entitäten, Repositories, Services, REST-API, Tests |
| Woche 5–6 | Frontend: Komponenten, Services, API-Integration |
| Woche 7 | CI/CD Pipeline und Kubernetes-Deployment |
| Woche 8 | Feinschliff, Dokumentation, Testabdeckung |
| Woche 9–10 | Präsentation vorbereiten und halten |

---

## 8. Risiken

| Risiko | Wahrscheinlichkeit | Auswirkung | Massnahme |
|---|---|---|---|
| [Risiko 1] | Hoch/Mittel/Niedrig | Hoch/Mittel/Niedrig | [Was tun?] |
| [Risiko 2] | ... | ... | ... |

---

## 9. Fragen und offene Punkte

- [Offene Frage 1]
- [Offene Frage 2]

---

*Freigabe durch Ausbildner:* _____________________ *Datum:* _____________
```

---

---

## Bewertungsrubrik

Das Abschlussprojekt wird nach folgenden Kriterien bewertet. Jedes Kriterium wird mit 0–10 Punkten bewertet.

### Kriterium 1: Architektur (0–10 Punkte)

| Punkte | Beschreibung |
|---|---|
| 9–10 | Klare, begründete Schichtarchitektur. Controller, Service, Repository sauber getrennt. Abhängigkeiten zeigen in die richtige Richtung. Entscheidungen können überzeugend erklärt werden. |
| 7–8 | Gute Struktur mit kleineren Unstimmigkeiten. Grundprinzipien sind eingehalten. |
| 5–6 | Grundstruktur vorhanden, aber Schichten sind nicht konsequent getrennt oder Entscheidungen wirken zufällig. |
| 3–4 | Deutliche Architekturmängel, z. B. Business-Logik im Controller, keine klare Trennung. |
| 0–2 | Keine erkennbare Architektur. Code ist schwer verständlich und kaum wartbar. |

### Kriterium 2: Code-Qualität (0–10 Punkte)

| Punkte | Beschreibung |
|---|---|
| 9–10 | Klare Benennung, kleine Methoden, kein Duplikat-Code (DRY), gute Exception-Behandlung, Checkstyle/SpotBugs ohne Warnungen. |
| 7–8 | Guter Code mit einzelnen kleinen Problemen (z. B. eine etwas lange Methode). |
| 5–6 | Code ist lesbar, aber Duplikate oder unklare Benennung an mehreren Stellen. |
| 3–4 | Grössere Qualitätsprobleme: viele Code-Duplizierungen, Magic Numbers, kaum Kommentare wo nötig. |
| 0–2 | Code ist schwer lesbar, nicht wartbar, viele Anti-Patterns. |

### Kriterium 3: Tests (0–10 Punkte)

| Punkte | Beschreibung |
|---|---|
| 9–10 | Mehr als 85% Testabdeckung. Unit-Tests für alle Services, Integrationstests für alle API-Endpunkte. Edge Cases abgedeckt. Testcode ist genauso sauber wie Produktionscode. |
| 7–8 | Mindestens 80% Abdeckung. Wesentliche Funktionen getestet, wenige Edge Cases fehlen. |
| 5–6 | 70–80% Abdeckung. Hauptpfade getestet, Fehler-/Randfälle fehlen. |
| 3–4 | Unter 70%. Nur Teilbereiche getestet. |
| 0–2 | Kaum oder keine Tests vorhanden. |

### Kriterium 4: CI/CD und Kubernetes (0–10 Punkte)

| Punkte | Beschreibung |
|---|---|
| 9–10 | Jenkins Pipeline vollständig (Build, Test, Coverage-Check, Docker Build, Push, Deploy). Kubernetes-Deployment mit ConfigMap, Secret, Readiness/Liveness-Probe, korrekten Resource Limits. Rolling Update funktioniert. |
| 7–8 | Pipeline läuft durch, kleine Lücken (z. B. kein Coverage-Gate oder Probe fehlt). |
| 5–6 | Pipeline vorhanden, aber unvollständig. Deployment funktioniert, aber ohne Best Practices. |
| 3–4 | Nur Teile funktionieren. Z. B. Pipeline baut, aber deployt nicht automatisch. |
| 0–2 | CI/CD oder Kubernetes nicht vorhanden oder nicht lauffähig. |

### Kriterium 5: Präsentation (0–10 Punkte)

| Punkte | Beschreibung |
|---|---|
| 9–10 | Strukturiert, klar, souverän. Demo funktioniert reibungslos. Technische Fragen werden präzise beantwortet. Architekturentscheidungen werden überzeugend begründet. |
| 7–8 | Gute Präsentation, kleine Unsicherheiten. Demo funktioniert. Die meisten Fragen werden gut beantwortet. |
| 5–6 | Verständlich, aber nicht sehr strukturiert. Demo mit kleineren Problemen. |
| 3–4 | Inhaltliche Lücken, Demo funktioniert nicht vollständig, Fragen können kaum beantwortet werden. |
| 0–2 | Präsentation nicht sinnvoll vorbereitet. |

### Gesamtbewertung

| Punkte | Bewertung |
|---|---|
| 45–50 | Hervorragend |
| 38–44 | Sehr gut |
| 30–37 | Gut |
| 22–29 | Ausreichend |
| unter 22 | Nicht bestanden – Nachbesserung erforderlich |

---

## Präsentation

### Format

- **Dauer:** 20–25 Minuten Präsentation + 10–15 Minuten Fragen
- **Publikum:** Ausbildner, Team-Mitglieder, ggf. weiteres Interesse
- **Ort:** Besprechungsraum oder Teams-Meeting

### Empfohlene Struktur

1. **Einleitung (3 Minuten):** Was ist deine App? Welches Problem löst sie? Für wen?
2. **Architektur (5 Minuten):** Technologie-Entscheidungen, Schichtarchitektur, Datenmodell, Diagramm zeigen
3. **Live-Demo (7 Minuten):** Die wichtigsten Funktionen live zeigen (kein Folienvortrag!)
4. **CI/CD und Kubernetes (5 Minuten):** Pipeline-Durchlauf zeigen, laufenden Pod zeigen
5. **Learnings und Rückblick (3 Minuten):** Was war schwierig? Was würdest du heute anders machen? Was hast du gelernt?
6. **Fragen** (offen)

### Tipps für die Präsentation

- Übe die Demo mehrfach – Live-Demos können schiefgehen
- Bereite eine Fallback-Option vor (Screenshots oder Video), falls die Demo nicht funktioniert
- Erkläre, warum du Entscheidungen getroffen hast – nicht nur was du gebaut hast
- Sei ehrlich über Probleme und Lösungsansätze – das zeigt Kompetenz
- Fragen sind keine Falle, sondern ein Gespräch

---

## Häufige Fehler und was du vermeiden solltest

**Im Proposal:**
- Zu vage ("Eine App, die alles kann") – sei konkret und realistisch
- Kein Zeitplan – ohne Plan wirst du dich verzetteln
- Zu grosser Umfang – lieber weniger Funktionen gut als viele schlecht

**Bei der Implementierung:**
- Alles auf einmal bauen wollen – arbeite iterativ
- Tests weglassen "um Zeit zu sparen" – Tests sparen Zeit
- Keine Commits über Tage – committe täglich, auch Zwischenstände
- Secrets in Git pushen – niemals Passwörter oder API-Keys committen
- Keine Fragen stellen – Blockaden sofort beim Ausbildner melden

**Bei der Präsentation:**
- Nur Code-Zeilen zeigen – zeige die laufende Applikation
- Keine Architektur erklären – das ist der wichtigste Teil
- Sich für Bugs entschuldigen statt die Lösung erklären

---

## Abgabe-Checkliste

Vor der Präsentation muss folgendes vollständig sein:

- [ ] GitHub-Repository angelegt und freigegeben
- [ ] `PROPOSAL.md` vorhanden und vom Ausbildner freigegeben
- [ ] Spring Boot Backend vollständig und lauffähig
- [ ] Angular Frontend vollständig und mit Backend verbunden
- [ ] Mindestens 80% Testabdeckung (Jacoco-Report in CI sichtbar)
- [ ] Jenkins-Pipeline läuft vollständig durch
- [ ] App läuft auf Kubernetes-Cluster
- [ ] Keine Passwörter oder Secrets im Repository
- [ ] `README.md` mit Anleitungen zum Starten und Entwickeln
- [ ] Swagger/OpenAPI-Dokumentation verfügbar
- [ ] Architekturdiagramm vorhanden (kann auch handgezeichnet sein)
- [ ] Präsentation vorbereitet (Folien oder ähnliches)

---

## Weiterführende Ressourcen

- Alle vorherigen Projekte (P01–P06) als Referenz
- [Spring Boot Dokumentation](https://docs.spring.io/spring-boot/docs/current/reference/htmlsingle/)
- [Angular Dokumentation](https://angular.io/docs)
- [Kubernetes Best Practices](https://kubernetes.io/docs/concepts/configuration/overview/)
- Internes Wiki: `cmp.allianz.net/ausbildung/abschlussprojekt`
- Ansprechpartner: Peter Meyer (Ausbildner) – bei Blockaden sofort melden, nicht warten
