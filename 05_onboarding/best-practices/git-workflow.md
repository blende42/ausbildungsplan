# Git & GitHub Workflow

**Zielgruppe:** Neue Auszubildende, die den Team-Workflow verstehen und anwenden wollen
**Letzte Aktualisierung:** April 2026

---

## Inhaltsverzeichnis

1. [Branching-Strategie](#1-branching-strategie)
2. [Schritt-für-Schritt Workflow für eine Feature-Aufgabe](#2-schritt-für-schritt-workflow)
3. [Häufige Git-Befehle mit Erklärung](#3-häufige-git-befehle)
4. [Konflikte lösen](#4-konflikte-lösen)
5. [Was tun wenn du versehentlich auf main committet hast?](#5-notfall-commit-auf-main)
6. [.gitignore für Java/Maven Projekte](#6-gitignore-für-javamaven-projekte)

---

## 1. Branching-Strategie

Wir verwenden eine vereinfachte Version von **GitFlow** – "GitFlow Light". Das bedeutet: wenige, klar definierte Branches, keine übermässige Komplexität.

### Die drei permanenten Branch-Ebenen

```
main ──────────────────────────────────────────────────────── Produktion
  │                    ↑ merge nach Release
develop ────────────────────────────────────────────────────── Integration
  │  ↑                ↑ merge nach Abnahme
  │  └── feature/PAY-123-payment-retry
  │  └── bugfix/PAY-456-fix-null-checkout
  └────── hotfix/PAY-789-critical-timeout ─────────────────── direkt nach main
```

### Branch-Beschreibungen

| Branch | Beschreibung | Wer darf pushen? | Wann |
|---|---|---|---|
| `main` | Produktionscode. Was hier liegt, läuft in Produktion. | Nur via PR + 2 Approvals | Nach jedem Release |
| `develop` | Integrationsbranch. Fertige Features kommen hier zusammen. | Nur via PR + 1 Approval | Kontinuierlich |
| `feature/...` | Neue Funktionen. Brancht von `develop`, merged in `develop`. | Entwickler direkt | Während Entwicklung |
| `bugfix/...` | Fehlerbehebungen. Brancht von `develop`, merged in `develop`. | Entwickler direkt | Bei Bugs |
| `hotfix/...` | Kritische Bugs in Produktion. Brancht von `main`, merged in `main` UND `develop`. | Senior + Ausbilder | Nur für Produktionskrisen |

### Wichtige Regeln

1. **Niemals direkt auf `main` oder `develop` committen** – immer über einen Feature-Branch und PR
2. **Feature-Branches sind kurzlebig** – max. 1-2 Wochen, danach drohen Merge-Konflikte
3. **Regelmässig `develop` in den Feature-Branch mergen** – so bleiben Konflikte klein
4. **Ein Feature = ein Branch** – nicht mehrere Features in einem Branch mischen

---

## 2. Schritt-für-Schritt Workflow

Das ist der vollständige Ablauf einer typischen Feature-Entwicklung. Jeder Schritt ist genau erklärt.

### Schritt 1: Issue/Ticket lesen und verstehen

Bevor du Code schreibst, lies das Ticket vollständig durch:

- **Was soll gebaut werden?** (Acceptance Criteria)
- **Warum?** (Business Value)
- **Wie wird es getestet?** (Test Cases)
- **Gibt es Abhängigkeiten zu anderen Tickets?**

Wenn etwas unklar ist: **Frage bevor du anfängst**, nicht nachher. Eine Minute Klärung spart oft Stunden falsche Entwicklung.

In Jira: Ticket von "To Do" auf **"In Progress"** setzen und dich als Bearbeiter eintragen.

### Schritt 2: Neuen Feature-Branch erstellen

```bash
# 1. Sicherstellen, dass du auf develop bist
git checkout develop

# 2. Neuesten Stand von develop holen
git pull origin develop

# 3. Neuen Branch vom aktuellen develop erstellen
# Format: feature/<TICKET-NR>-<kurze-beschreibung>
git checkout -b feature/PAY-123-payment-retry-logic

# Alternativ in einem Befehl:
git checkout -b feature/PAY-123-payment-retry-logic origin/develop

# Prüfen, dass du auf dem richtigen Branch bist
git status
# Ausgabe: On branch feature/PAY-123-payment-retry-logic

# Branch auf GitHub Enterprise pushen (damit andere ihn sehen)
git push -u origin feature/PAY-123-payment-retry-logic
# -u setzt das Remote-Tracking, danach reicht "git push"
```

### Schritt 3: Entwickeln und regelmässig committen

Entwickle das Feature in kleinen, logischen Schritten. Committe **oft und früh** – lieber zu viele kleine Commits als einen grossen am Ende.

**Faustregel:** Committe immer dann, wenn du einen in sich abgeschlossenen Schritt fertig hast und die Tests grün sind.

```bash
# Aktuellen Status anschauen
git status

# Geänderte Dateien anzeigen (was genau wurde geändert?)
git diff

# Bestimmte Dateien stagen
git add src/main/java/ch/allianz/youngoitv/payment/service/PaymentRetryService.java
git add src/test/java/ch/allianz/youngoitv/payment/service/PaymentRetryServiceTest.java

# ODER: Alle Änderungen stagen (mit Bedacht verwenden!)
git add .

# Commit erstellen (Conventional Commits Format)
git commit -m "feat(payment): add PaymentRetryService with exponential backoff"

# Zwischenstand auf Remote pushen (sichert deine Arbeit)
git push
```

**Typischer Entwicklungszyklus:**

```bash
# Iteration 1: Service-Klasse erstellen
git add src/main/java/.../PaymentRetryService.java
git commit -m "feat(payment): add PaymentRetryService skeleton"

# Iteration 2: Logik implementieren
git add src/main/java/.../PaymentRetryService.java
git commit -m "feat(payment): implement retry logic with exponential backoff"

# Iteration 3: Tests schreiben
git add src/test/java/.../PaymentRetryServiceTest.java
git commit -m "test(payment): add unit tests for PaymentRetryService"

# Iteration 4: Konfiguration hinzufügen
git add src/main/resources/application.yml
git commit -m "feat(payment): add configurable retry settings to application.yml"

# Sicherheits-Push am Feierabend
git push
```

**Entwicklung aktuell halten (täglich empfohlen):**

```bash
# Lokalen develop aktualisieren
git fetch origin develop

# develop in den Feature-Branch mergen (Konflikte früh erkennen!)
git merge origin/develop

# Falls Konflikte auftreten: siehe Abschnitt 4
```

### Schritt 4: Pull Request öffnen

Wenn die Entwicklung fertig ist (alle Tests grün, Code gecleant):

```bash
# Finaler Push
git push

# Sicherstellen, dass develop aktuell eingemergt ist
git fetch origin develop
git merge origin/develop

# Falls Konflikte: auflösen, dann:
git add .
git commit -m "chore: merge develop into feature branch"
git push
```

**PR in GitHub Enterprise erstellen:**

1. Öffne `https://github.allianz-tech.de` und navigiere zum Repository
2. Klicke auf **"Compare & pull request"** (erscheint automatisch nach Push) oder gehe zu **Pull Requests → New Pull Request**
3. Basis-Branch: `develop` | Vergleichs-Branch: `feature/PAY-123-payment-retry-logic`
4. Fülle die PR-Beschreibung aus (nutze das Template aus `coding-standards.md`)
5. Weise Reviewer zu (deinen Ausbilder und mindestens einen Kollegen)
6. Labels setzen: `feature`, `in-review`
7. Verknüpfe das Jira-Ticket: Schreibe `Closes PAY-123` in der Beschreibung

**Selbst-Review vor dem PR:**

```bash
# Alle eigenen Änderungen nochmals durchgehen
git diff develop...HEAD

# Commit-History anschauen
git log --oneline develop..HEAD
```

### Schritt 5: Code Review Feedback einarbeiten

Wenn Reviewer Kommentare hinterlassen:

1. **Lies alle Kommentare** vollständig, bevor du anfängst zu ändern
2. Bei Unklarheiten: **Frage nach**, nicht raten
3. Änderungen vornehmen und committen:

```bash
# Änderungen aus Feedback einarbeiten
# (keine separaten Commits für jede Kleinigkeit nötig – zusammenfassen ist ok)
git add src/main/java/.../PaymentRetryService.java
git commit -m "refactor(payment): address review feedback - improve error handling"

git push
```

4. Kommentare im PR als "Resolved" markieren oder kurz erklären, warum du es anders gelöst hast
5. Reviewer erneut um Review bitten (Re-Request Review in GitHub)

### Schritt 6: Merge nach Approval

Sobald alle Approvals da sind und die Pipeline grün ist:

1. **Wähle die richtige Merge-Methode:**
   - **"Squash and merge"** (empfohlen): Fasst alle Commits zu einem zusammen → saubere History in `develop`
   - **"Merge commit"**: Alle Commits bleiben erhalten → nur wenn die Commit-History wichtig ist
   - **"Rebase and merge"**: Lineare History ohne Merge-Commit → für kleine Features

2. Schreibe eine gute **Merge-Commit-Message** (bei Squash):
   ```
   feat(payment): add retry logic for failed transactions (#42)
   
   Adds automatic retry for network timeouts with exponential backoff.
   Max 3 retries, delays: 1s, 2s, 4s.
   
   Closes PAY-123
   ```

3. Klicke **"Confirm squash and merge"**

4. **Branch löschen** (GitHub schlägt es vor): `feature/PAY-123-payment-retry-logic` löschen

5. Lokal aufräumen:

```bash
# Zurück zu develop wechseln
git checkout develop

# Neuesten Stand holen
git pull origin develop

# Lokalen Feature-Branch löschen
git branch -d feature/PAY-123-payment-retry-logic

# Alte Remote-Tracking-Branches bereinigen
git remote prune origin
```

6. Ticket in Jira auf **"Done"** setzen.

---

## 3. Häufige Git-Befehle

### Repository-Operationen

```bash
# Repository klonen
git clone git@github.allianz-tech.de:team/repository.git

# Mit eigenem Zielordner
git clone git@github.allianz-tech.de:team/repository.git mein-projektname
```

### Status und Überblick

```bash
# Aktuellen Status anzeigen (welche Dateien sind geändert, gestaged, ungetrackt)
git status

# Kompakte Status-Anzeige
git status -s

# Was hat sich geändert? (unstaged changes)
git diff

# Was ist gestaged? (was kommt in den nächsten Commit)
git diff --staged

# Commit-History anzeigen
git log

# Kompakte, übersichtliche History
git log --oneline

# Mit Branch-Grafik (sehr nützlich!)
git log --oneline --graph --all

# Letzte 10 Commits
git log --oneline -10
```

### Änderungen stagen und committen

```bash
# Bestimmte Dateien stagen
git add src/main/java/ch/allianz/youngoitv/OrderService.java

# Alle Änderungen in einem Verzeichnis stagen
git add src/main/java/ch/allianz/youngoitv/payment/

# Alle Änderungen stagen (vorsichtig verwenden!)
git add .

# Interaktiv stagen (einzelne Teile einer Datei auswählen)
git add -p src/main/java/ch/allianz/youngoitv/OrderService.java

# Commit erstellen
git commit -m "feat(order): add order validation before checkout"

# Stage + Commit in einem (nur für bereits getrackte Dateien)
git commit -am "fix(order): fix null check in order validation"

# Commit-Message im Editor schreiben (für längere Messages)
git commit
```

### Push und Pull

```bash
# Änderungen auf Remote pushen
git push

# Beim ersten Push eines neuen Branches (setzt Tracking)
git push -u origin feature/PAY-123-mein-feature

# Aktuellen Branch von Remote holen und mergen
git pull

# Holen ohne Mergen (sicherer, um erst zu schauen was kommt)
git fetch

# Alle Branches vom Remote holen
git fetch --all

# Remote-Branch verfolgen ohne zu mergen
git fetch origin develop
git log origin/develop --oneline -5
```

### Branches verwalten

```bash
# Alle lokalen Branches anzeigen
git branch

# Alle Branches (lokal + remote) anzeigen
git branch -a

# Neuen Branch erstellen (aber noch nicht wechseln)
git branch feature/neue-funktion

# Zu einem Branch wechseln
git checkout develop
# oder moderner (Git 2.23+):
git switch develop

# Neuen Branch erstellen UND wechseln
git checkout -b feature/PAY-456-neues-feature
# oder:
git switch -c feature/PAY-456-neues-feature

# Branch von einem bestimmten Remote-Branch erstellen
git checkout -b feature/PAY-789 origin/develop

# Lokalen Branch löschen (nur wenn vollständig gemergt)
git branch -d feature/PAY-123-payment-retry

# Lokalen Branch mit Gewalt löschen (ungemergter Code geht verloren!)
git branch -D feature/alte-idee

# Remote-Branch löschen
git push origin --delete feature/PAY-123-payment-retry
```

### Merge und Rebase

```bash
# develop in den aktuellen Branch mergen
git merge develop

# Merge rückgängig machen (wenn noch kein Commit danach)
git merge --abort

# Rebase: Commits auf develop "aufsatteln" (sauberere History)
git rebase develop

# Interaktives Rebase: Commits umformulieren, zusammenfassen, löschen
git rebase -i HEAD~3   # die letzten 3 Commits bearbeiten

# Rebase abbrechen
git rebase --abort
```

### Stash: Änderungen zwischenlagern

Stash ist praktisch, wenn du schnell den Branch wechseln musst, aber deine Änderungen noch nicht commit-ready sind:

```bash
# Aktuelle Änderungen zwischenlagern (ohne Commit)
git stash

# Mit beschreibendem Namen
git stash save "WIP: Payment retry Logik halbfertig"

# Alle Stashes anzeigen
git stash list
# stash@{0}: On feature/PAY-123: WIP: Payment retry Logik halbfertig
# stash@{1}: WIP on develop: Fix null pointer

# Neuesten Stash anwenden (und aus Liste entfernen)
git stash pop

# Bestimmten Stash anwenden
git stash pop stash@{1}

# Stash anwenden ohne ihn zu entfernen
git stash apply stash@{0}

# Stash löschen
git stash drop stash@{0}

# Alle Stashes löschen
git stash clear
```

---

## 4. Konflikte lösen

Merge-Konflikte entstehen, wenn dieselbe Stelle im Code von zwei Branches unterschiedlich geändert wurde. Das ist normal und kein Fehler – es ist einfach eine Situation, bei der Git nicht entscheiden kann, welche Änderung "richtig" ist.

### Woran erkennst du einen Konflikt?

```bash
git merge develop
# Ausgabe:
# Auto-merging src/main/java/ch/allianz/youngoitv/payment/PaymentService.java
# CONFLICT (content): Merge conflict in src/main/java/ch/allianz/youngoitv/payment/PaymentService.java
# Automatic merge failed; fix conflicts and then commit the result.

git status
# Ausgabe:
# On branch feature/PAY-123-payment-retry
# You have unmerged paths.
#   (fix conflicts and run "git commit")
#
# Unmerged paths:
#   (use "git add <file>..." to mark resolution)
#	both modified:   src/main/java/ch/allianz/youngoitv/payment/PaymentService.java
```

### Wie sieht ein Konflikt im Code aus?

```java
<<<<<<< HEAD
// Das ist DEINE Version (aktueller Branch)
public void processPayment(Payment payment) {
    log.info("Processing payment: {}", payment.getId());
    paymentGateway.send(payment);
}
=======
// Das ist die ANDERE Version (z.B. aus develop)
public void processPayment(Payment payment) {
    validatePayment(payment);
    paymentGateway.send(payment);
}
>>>>>>> develop
```

### Schritt-für-Schritt Konflikt lösen

**Schritt 1: Alle Konflikt-Dateien identifizieren**
```bash
git status
# Alle "both modified" Dateien sind Konflikte
```

**Schritt 2: Konflikt in IntelliJ lösen (empfohlen)**

1. Rechtsklick auf die Konflikt-Datei in der IntelliJ-Projektstruktur
2. **Git → Resolve Conflicts**
3. Der 3-Wege-Merge-Dialog zeigt: Links (deine Version) | Mitte (Ergebnis) | Rechts (andere Version)
4. Entscheide für jeden Konflikt: Button "Accept Left" / "Accept Right" / manuell bearbeiten
5. Wenn alles gelöst: "Apply" klicken

**Schritt 3: Konflikt manuell lösen (wenn kein IntelliJ verfügbar)**

Öffne die Datei in einem Editor. Entferne die Konflikt-Marker und schreibe die korrekte Version:

```java
// Die RICHTIGE Lösung: beide Teile kombinieren
public void processPayment(Payment payment) {
    log.info("Processing payment: {}", payment.getId());  // aus unserem Branch
    validatePayment(payment);                               // aus develop
    paymentGateway.send(payment);                          // aus beiden Branches
}
```

**Schritt 4: Gelöste Dateien stagen**
```bash
git add src/main/java/ch/allianz/youngoitv/payment/PaymentService.java
```

**Schritt 5: Alle Konflikte überprüfen**
```bash
git status
# Sollte keine "both modified" Einträge mehr zeigen
```

**Schritt 6: Merge abschliessen**
```bash
git commit
# Git öffnet einen Editor mit einer vorbereiteten Merge-Commit-Message
# Einfach speichern und schliessen
```

**Schritt 7: Tests ausführen**
```bash
mvn test
# Unbedingt nach einem Merge testen! Konflikte können semantische Fehler hinterlassen.
```

### Tipps zur Konflikt-Prävention

- **Täglich `develop` in den Feature-Branch mergen** – kleine Konflikte sind leichter als grosse
- **Kurze Feature-Branches** – max. 1-2 Wochen Lebensdauer
- **Mit Kollegen absprechen**, wer welche Datei bearbeitet
- **Commits kleiner halten** – gibt Git mehr Kontext zum automatischen Lösen

---

## 5. Notfall: Commit auf main

Es kann passieren. Du hast vergessen, einen Branch zu erstellen, und hast direkt auf `main` committet. So löst du das:

> **Stopp!** Führe folgende Befehle aus, **bevor** du `git push` ausführst. Wenn der Commit bereits gepusht ist, informiere sofort deinen Ausbilder – dann braucht es eine koordinierte Lösung.

### Fall A: Commit wurde noch NICHT gepusht

```bash
# Prüfen: Bist du wirklich auf main?
git status
git log --oneline -5

# Option 1: Den Commit in einen neuen Branch verschieben (EMPFOHLEN)

# 1. Neuen Feature-Branch erstellen (zeigt auf aktuellen Commit)
git checkout -b feature/PAY-123-mein-feature

# 2. Zurück zu main
git checkout main

# 3. Den versehentlichen Commit von main entfernen
#    HEAD~1 bedeutet: "einen Commit zurück"
#    --soft bedeutet: Änderungen bleiben erhalten (nur der Commit wird entfernt)
git reset --soft HEAD~1

# 4. Prüfen: main sollte jetzt wieder sauber sein
git log --oneline -5
git status  # Änderungen sind jetzt unstaged

# 5. Zurück zum Feature-Branch
git checkout feature/PAY-123-mein-feature

# 6. Prüfen: Der Commit ist noch vorhanden
git log --oneline -5
```

**Nach Option 1 ist der Code auf dem Feature-Branch und main ist wieder sauber.**

```bash
# Option 2: Wenn du die Änderungen noch gar nicht committen wolltest

# Commit zurücknehmen, Änderungen im Working Directory behalten
git reset HEAD~1

# Jetzt bist du wieder im Zustand vor dem Commit
# Erstelle jetzt den richtigen Branch und committe dort
git checkout -b feature/PAY-123-mein-feature
git add .
git commit -m "feat(...): ..."
```

### Fall B: Commit wurde bereits gepusht (branch protection aktiv)

Wenn Branch Protection auf `main` aktiv ist (was sie sein sollte), wird GitHub Enterprise den Push ablehnen:

```bash
git push origin main
# error: GH006: Protected branch update failed for refs/heads/main.
# remote: - Required status check "continuous-integration/jenkins" is expected.
```

Das ist **gut** – das System hat dich geschützt. Gehe jetzt so vor:

```bash
# 1. Neuen Feature-Branch erstellen
git checkout -b feature/PAY-123-mein-feature

# 2. Zurück zu main und zurücksetzen
git checkout main
git reset --soft HEAD~1

# 3. Den neuen Feature-Branch pushen
git checkout feature/PAY-123-mein-feature
git push -u origin feature/PAY-123-mein-feature

# 4. Normalen PR-Prozess durchlaufen
```

### Fall C: Commit wurde gepusht und Branch Protection ist NICHT aktiv

Das ist ein ernstes Problem. **Informiere sofort deinen Ausbilder** und handele nicht alleine. Mit `git revert` kann der Commit rückgängig gemacht werden, ohne History zu löschen:

```bash
# ERST mit Ausbilder sprechen!
# Commit-Hash des versehentlichen Commits herausfinden
git log --oneline

# Revert-Commit erstellen (kehrt die Änderungen des Commits um)
git revert abc1234

# Revert auf Remote pushen
git push origin main
```

---

## 6. .gitignore für Java/Maven Projekte

Die `.gitignore` Datei sagt Git, welche Dateien und Ordner **nicht** versioniert werden sollen. Lege diese Datei im Wurzelverzeichnis deines Projekts an.

```gitignore
# =====================================================
# Java & JVM
# =====================================================

# Kompilierte Klassen-Dateien
*.class

# Log-Dateien
*.log
*.log.*

# BlueJ
*.ctxt

# Mobile Tools für Java
.mtj.tmp/

# Package Files
*.jar
*.war
*.nar
*.ear
*.zip
*.tar.gz
*.rar

# Crash-Protokolle der JVM
hs_err_pid*
replay_pid*

# =====================================================
# Maven
# =====================================================

# Build-Ausgabe (wird von Maven erzeugt)
target/

# Release-Scripting-Dateien
pom.xml.tag
pom.xml.releaseBackup
pom.xml.versionsBackup
pom.xml.next
release.properties
dependency-reduced-pom.xml
buildNumber.properties

# Maven Wrapper
.mvn/timing.properties
# NICHT ignorieren: .mvn/wrapper/maven-wrapper.properties (wird benötigt)
!.mvn/wrapper/maven-wrapper.properties

# =====================================================
# IntelliJ IDEA
# =====================================================

# IDE-Einstellungsordner (team-unspezifische Einstellungen)
.idea/

# Ausnahme: Code-Style und Run-Konfigurationen können geteilt werden
# Wenn das Team das möchte, folgende Zeilen entkommentieren:
# !.idea/codeStyles/
# !.idea/runConfigurations/

# IntelliJ-Projektdateien
*.iws
*.iml
*.ipr

# Editor-Based HTTP Client Dateien (können Zugangsdaten enthalten!)
.idea/httpRequests/

# Datenbankzugangs-Dateien
.idea/dataSources/
.idea/dataSources.local.xml
*.ds.xml

# =====================================================
# Eclipse
# =====================================================

.apt_generated
.classpath
.factorypath
.project
.settings
.springBeans
.sts4-cache

# Eclipse Launch Configuration (lokal, nicht teilen)
*.launch

# =====================================================
# Spring Boot
# =====================================================

# Lokale Konfigurationsdateien (können Passwörter, API-Keys enthalten!)
application-local.yml
application-local.yaml
application-local.properties

# Spring DevTools Restart-Datei
.reloadtrigger

# =====================================================
# Umgebungsvariablen und Secrets (NIEMALS committen!)
# =====================================================

.env
.env.local
.env.*.local
*.secret
*-credentials.yml
*-credentials.yaml
*-credentials.properties
secrets/

# =====================================================
# Betriebssystem
# =====================================================

# macOS
.DS_Store
.AppleDouble
.LSOverride
Icon
._*

# Windows
Thumbs.db
Thumbs.db:encryptable
ehthumbs.db
ehthumbs_vista.db
Desktop.ini
$RECYCLE.BIN/
*.cab
*.msi
*.msix
*.msm
*.msp
*.lnk

# Linux
*~

# =====================================================
# Docker
# =====================================================

# Lokale Docker-Compose-Overrides (können lokale Pfade/Passwörter enthalten)
docker-compose.override.yml

# =====================================================
# Node.js (falls Frontend im gleichen Repository)
# =====================================================

node_modules/
npm-debug.log*
yarn-debug.log*
yarn-error.log*
.pnpm-debug.log*

# Build-Ausgabe Angular
dist/
.angular/cache

# =====================================================
# Tests und Coverage
# =====================================================

# JaCoCo Coverage-Reports (werden aus dem Build generiert)
*.exec
jacoco.xml

# Surefire-Testreports (in target/, schon durch target/ abgedeckt)
# Explizit für Klarheit:
surefire-reports/

# =====================================================
# Logs und temporäre Dateien
# =====================================================

logs/
tmp/
temp/
*.tmp
*.temp
*.swp
*.swo
```

### Was NICHT ignorieren?

Folgende Dateien **müssen** in Git eingecheckt sein:

```gitignore
# Diese Dateien NICHT in .gitignore aufnehmen:
# - pom.xml
# - src/main/** (gesamter Quellcode)
# - src/test/** (gesamter Testcode)
# - src/main/resources/application.yml (ohne Secrets!)
# - .mvn/wrapper/maven-wrapper.properties
# - Jenkinsfile
# - Dockerfile
# - docker-compose.yml (ohne Passwörter!)
# - README.md
# - .gitignore selbst
```

### Secrets niemals committen

Wenn du versehentlich eine Datei mit Passwörtern oder API-Keys committed hast:

1. **Sofort deinen Ausbilder informieren** – der Schlüssel muss invalidiert werden
2. In Git wird nichts wirklich "gelöscht" – auch `git rm` löscht nicht aus der History
3. Secrets müssen **sofort rotiert** werden (neues Passwort/neuen API-Key generieren)
4. Für die History-Bereinigung gibt es Tools wie `git-filter-repo` – aber das ist Ausbilder-Aufgabe

> **Merke:** Es gibt keine sichere Möglichkeit, einen committed Secret nur durch Git-Operationen sicher zu entfernen. Rotation des Secrets ist immer der erste Schritt.
