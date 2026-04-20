# Entwicklungsumgebung einrichten

**Zielgruppe:** Neue Auszubildende im Bereich Softwareentwicklung bei Allianz Tech
**Letzte Aktualisierung:** April 2026

---

## Inhaltsverzeichnis

1. [Voraussetzungen – Was die IT bereitstellen muss](#1-voraussetzungen)
2. [Java 21 Installation](#2-java-21-installation)
3. [IntelliJ IDEA Setup](#3-intellij-idea-setup)
4. [Eclipse Setup (Alternative)](#4-eclipse-setup)
5. [Maven Installation & Konfiguration](#5-maven-installation--konfiguration)
6. [Git & GitHub Enterprise](#6-git--github-enterprise)
7. [kubectl & Azure CLI](#7-kubectl--azure-cli)
8. [Docker Desktop](#8-docker-desktop)
9. [Node.js & Angular CLI](#9-nodejs--angular-cli)
10. [Abschlusscheckliste](#10-abschlusscheckliste)

---

## 1. Voraussetzungen

Bevor du mit dem Setup beginnst, stelle sicher, dass folgende Punkte von der IT-Abteilung erledigt wurden. Diese Dinge kannst du **nicht selbst einrichten** – sie müssen vor deinem ersten Tag beantragt und bereitgestellt werden.

### Was die IT bereitstellen muss

| Element | Details | Ansprechpartner |
|---|---|---|
| Laptop / Workstation | Windows 11 Enterprise, min. 16 GB RAM, 512 GB SSD | IT Helpdesk |
| Active Directory Account | `vorname.nachname@allianz.com` | IT Helpdesk |
| VPN-Zugang | Cisco AnyConnect VPN Client, Zugangsdaten | IT Helpdesk |
| GitHub Enterprise Zugang | Account in der Allianz Tech GitHub Enterprise Organisation | Team Lead |
| JFrog Artifactory Zugang | Benutzername + API-Key für `artifactory.azch.allianz` | Team Lead |
| Jenkins Zugang | Zugang zum internen Jenkins-Server | Team Lead |
| Azure Active Directory | Azure AD Konto für Cloud-Ressourcen | Team Lead |
| Lizenzen | IntelliJ IDEA Ultimate, ggf. weitere Tools | IT Helpdesk |
| Admin-Rechte (lokal) | Notwendig für Software-Installation | IT Helpdesk |

### Wichtige interne URLs (im VPN erreichbar)

```
GitHub Enterprise:   https://github.developer.allianz.io
JFrog Artifactory:   https://artifactory.azch.allianz
Jenkins:             https://jenkins.azch.allianz
Azure Portal:        https://portal.azure.com
Confluence (Wiki):   https://cmp.allianz.net
Jira:                https://jira.allianz.com
```

> **Hinweis:** Alle internen Dienste sind nur über VPN erreichbar. Stelle sicher, dass der VPN-Client installiert und aktiv ist, bevor du mit dem Setup fortfährst.

---

## 2. Java 21 Installation

Allianz Tech setzt auf **Java 21 LTS** (Long-Term Support). Wir verwenden den **Eclipse Temurin JDK** (früher AdoptOpenJDK), da dieser vollständig Open Source und für den Unternehmenseinsatz geeignet ist.

### 2.1 Download und Installation

1. Öffne einen Browser und navigiere zu: [https://adoptium.net/de/temurin/releases/](https://adoptium.net/de/temurin/releases/)
2. Wähle folgende Einstellungen:
   - **Version:** 21 - LTS
   - **Betriebssystem:** Windows
   - **Architektur:** x64
   - **Package Type:** JDK
3. Lade das `.msi`-Installationspaket herunter.
4. Führe das Installationspaket aus und folge dem Installationsassistenten.
5. Wichtig: Aktiviere während der Installation die Option **"Set JAVA_HOME variable"** und **"Add to PATH"**.

### 2.2 JAVA_HOME manuell setzen (falls nötig)

Falls die Umgebungsvariablen nicht automatisch gesetzt wurden:

1. Öffne **Systemsteuerung → System → Erweiterte Systemeinstellungen → Umgebungsvariablen**
2. Klicke unter "Systemvariablen" auf **Neu**:
   - Variablenname: `JAVA_HOME`
   - Variablenwert: `C:\Program Files\Eclipse Adoptium\jdk-21.0.x.x-hotspot` (Pfad ggf. anpassen)
3. Bearbeite die Variable **Path** und füge hinzu: `%JAVA_HOME%\bin`
4. Bestätige alle Dialoge mit OK.

### 2.3 Installation prüfen

Öffne ein neues Terminal (PowerShell oder CMD) und führe folgende Befehle aus:

```bash
java -version
```

Erwartete Ausgabe:
```
openjdk version "21.0.x" 2024-xx-xx LTS
OpenJDK Runtime Environment Temurin-21.0.x+xx (build 21.0.x+xx-LTS)
OpenJDK 64-Bit Server VM Temurin-21.0.x+xx (build 21.0.x+xx-LTS, mixed mode, sharing)
```

```bash
javac -version
```

Erwartete Ausgabe:
```
javac 21.0.x
```

```bash
echo $JAVA_HOME        # in Git Bash
echo %JAVA_HOME%       # in CMD/PowerShell
```

> **Problem?** Wenn der Befehl nicht erkannt wird, wurde PATH nicht korrekt gesetzt. Öffne ein neues Terminal nach dem Ändern der Umgebungsvariablen – alte Terminals übernehmen Änderungen nicht automatisch.

---

## 3. IntelliJ IDEA Setup

IntelliJ IDEA Ultimate ist die primäre IDE bei Allianz Tech. Die Lizenz erhältst du vom IT Helpdesk oder über den JetBrains License Server.

### 3.1 Installation

1. Lade IntelliJ IDEA Ultimate von [https://www.jetbrains.com/idea/download/](https://www.jetbrains.com/idea/download/) herunter – oder hole dir den Download-Link intern von Confluence.
2. Führe das Installationsprogramm aus.
3. Empfohlene Optionen während der Installation:
   - "Add launchers dir to the PATH" aktivieren
   - "Add 'Open Folder as Project'" aktivieren
   - Dateizuordnungen nach Bedarf setzen (`.java`, `.kt`)

### 3.2 JDK in IntelliJ konfigurieren

1. Öffne IntelliJ IDEA.
2. Navigiere zu **File → Project Structure → Platform Settings → SDKs**.
3. Klicke auf **+** und wähle **Add JDK**.
4. Navigiere zum JDK-Installationsverzeichnis: `C:\Program Files\Eclipse Adoptium\jdk-21.0.x.x-hotspot`
5. Klicke auf OK. IntelliJ erkennt das JDK automatisch.
6. Setze dieses JDK als Standard unter **File → Project Structure → Project → SDK**.

### 3.3 Empfohlene Plugins

Navigiere zu **File → Settings → Plugins** und installiere folgende Plugins:

| Plugin | Zweck | Priorität |
|---|---|---|
| **SonarLint** | Statische Code-Analyse, findet Bugs und Code Smells in Echtzeit | Pflicht |
| **GitHub Copilot** | KI-gestützte Code-Vorschläge (Lizenz vom Team Lead anfragen) | Empfohlen |
| **Lombok** | Unterstützung für Lombok-Annotationen (`@Data`, `@Builder`, etc.) | Pflicht |
| **Maven Helper** | Dependency-Analyse, Konflikt-Erkennung in pom.xml | Pflicht |
| **Docker** | Docker-Integration, Container verwalten direkt in der IDE | Empfohlen |
| **Kubernetes** | kubectl-Befehle und YAML-Validierung in der IDE | Empfohlen |
| **.env files support** | Syntax-Highlighting für .env Dateien | Nützlich |
| **Rainbow Brackets** | Farbige Klammern für bessere Lesbarkeit | Nützlich |
| **String Manipulation** | Nützliche String-Operationen im Editor | Nützlich |

> **Hinweis zu SonarLint:** Verbinde SonarLint mit dem internen SonarQube-Server unter **Settings → Tools → SonarLint → Connected Mode**. Die URL und den Token erhältst du vom Team Lead.

### 3.4 Wichtige IntelliJ-Einstellungen

**Code Style (Java):**
1. **File → Settings → Editor → Code Style → Java**
2. Importiere das Team-Code-Style-Schema (liegt unter `/05_onboarding/config/allianz-tech-intellij-style.xml` im Onboarding-Repository).
3. Setze **Tab size** und **Indent** auf 4, deaktiviere "Use tab character".
4. Setze **Right margin (columns)** auf 120.

**Auto-Import:**
1. **File → Settings → Editor → General → Auto Import**
2. Aktiviere "Add unambiguous imports on the fly"
3. Aktiviere "Optimize imports on the fly"

**Encoding:**
1. **File → Settings → Editor → File Encodings**
2. Global Encoding und Project Encoding auf **UTF-8** setzen.
3. "BOM for new UTF-8 files" auf "with NO BOM" setzen.

**Maven Integration:**
1. **File → Settings → Build, Execution, Deployment → Build Tools → Maven**
2. "Maven home path": Pfad zur Maven-Installation (z.B. `C:\tools\apache-maven-3.9.x`)
3. "User settings file": Pfad zur `settings.xml` (z.B. `C:\Users\<Username>\.m2\settings.xml`)
4. "Local repository": Standard lassen oder anpassen.

---

## 4. Eclipse Setup

Eclipse wird in manchen Teams und für bestimmte Legacy-Projekte eingesetzt. Falls dein Team Eclipse nutzt, folge dieser Anleitung.

### 4.1 Installation

1. Lade **Eclipse IDE for Enterprise Java and Web Developers** von [https://www.eclipse.org/downloads/packages/](https://www.eclipse.org/downloads/packages/) herunter.
2. Entpacke das Archiv nach `C:\tools\eclipse` (keinen Pfad mit Leerzeichen verwenden).
3. Starte Eclipse und wähle einen Workspace-Ordner (z.B. `C:\workspace`).

### 4.2 JDK konfigurieren

1. **Window → Preferences → Java → Installed JREs**
2. Klicke auf **Add → Standard VM**
3. JRE home: `C:\Program Files\Eclipse Adoptium\jdk-21.0.x.x-hotspot`
4. Setze dieses JDK als Standard (Checkbox aktivieren).

### 4.3 Wichtige Eclipse Plugins (Eclipse Marketplace)

Navigiere zu **Help → Eclipse Marketplace** und installiere:

| Plugin | Zweck |
|---|---|
| **SonarLint** | Statische Code-Analyse (wie in IntelliJ) |
| **Lombok** | Lombok-Annotation-Support (`lombok.jar` als Java Agent eintragen in `eclipse.ini`) |
| **Spring Tools 4 (STS4)** | Spring Boot Support, Application Properties Autovervollständigung |
| **EGit** | Git-Integration (in neueren Eclipse-Versionen bereits enthalten) |
| **Eclipse Wild Web Developer** | HTML, CSS, TypeScript, Angular-Support |
| **Maven Integration (m2e)** | Maven-Support (meist bereits eingebaut) |

### 4.4 Lombok in Eclipse konfigurieren

Lombok benötigt in Eclipse einen zusätzlichen Schritt:

1. Lade `lombok.jar` von [https://projectlombok.org/download](https://projectlombok.org/download) herunter.
2. Führe aus: `java -jar lombok.jar`
3. Der Lombok-Installer öffnet sich – wähle die Eclipse-Installation aus und klicke "Install/Update".
4. Starte Eclipse neu.
5. Alternativ: Füge in `eclipse.ini` (im Eclipse-Installationsordner) folgende Zeile ein:
   ```
   -javaagent:C:/tools/lombok.jar
   ```

---

## 5. Maven Installation & Konfiguration

Maven ist das Build-Tool für alle Java-Projekte bei Allianz Tech. Pakete werden **nicht** von Maven Central bezogen, sondern ausschliesslich über den internen **JFrog Artifactory**-Mirror.

### 5.1 Maven installieren

1. Lade Apache Maven 3.9.x von [https://maven.apache.org/download.cgi](https://maven.apache.org/download.cgi) herunter (Binary zip archive).
2. Entpacke das Archiv nach `C:\tools\apache-maven-3.9.x`.
3. Setze Umgebungsvariablen:
   - Neue Variable: `MAVEN_HOME` = `C:\tools\apache-maven-3.9.x`
   - Variable `Path` erweitern um: `%MAVEN_HOME%\bin`

### 5.2 Installation prüfen

```bash
mvn -version
```

Erwartete Ausgabe:
```
Apache Maven 3.9.x (...)
Maven home: C:\tools\apache-maven-3.9.x
Java version: 21.0.x, vendor: Eclipse Adoptium, ...
```

### 5.3 settings.xml für JFrog Artifactory konfigurieren

Die `settings.xml` teilt Maven mit, wo es Abhängigkeiten herunterladen und wo es Artefakte hochladen soll. Diese Datei liegt unter `C:\Users\<Username>\.m2\settings.xml`.

Falls die Datei noch nicht existiert, erstelle sie. Das folgende Beispiel zeigt die vollständige Konfiguration für Allianz Tech:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<settings xmlns="http://maven.apache.org/SETTINGS/1.2.0"
          xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
          xsi:schemaLocation="http://maven.apache.org/SETTINGS/1.2.0
          https://maven.apache.org/xsd/settings-1.2.0.xsd">

  <!-- Lokales Repository: Wo Maven heruntergeladene JARs speichert -->
  <localRepository>C:/Users/${user.home}/.m2/repository</localRepository>

  <!-- Server-Zugangsdaten für Artifactory -->
  <!-- WICHTIG: Niemals Passwörter in Klartexte in Repositories commiten! -->
  <servers>
    <server>
      <id>youngoitv-releases</id>
      <username>dein.benutzername</username>
      <!-- API-Key aus Artifactory: User Profile → API Key -->
      <password>dein-artifactory-api-key</password>
    </server>
    <server>
      <id>youngoitv-snapshots</id>
      <username>dein.benutzername</username>
      <password>dein-artifactory-api-key</password>
    </server>
    <server>
      <id>youngoitv-mirror</id>
      <username>dein.benutzername</username>
      <password>dein-artifactory-api-key</password>
    </server>
  </servers>

  <!-- Mirror: Leitet ALLE Maven-Anfragen über Artifactory -->
  <!-- Dies verhindert direkten Internetzugang und erzwingt die Nutzung des internen Spiegels -->
  <mirrors>
    <mirror>
      <id>youngoitv-mirror</id>
      <name>Allianz Tech Artifactory Mirror</name>
      <!-- * bedeutet: alle Repositories werden über diesen Mirror geleitet -->
      <mirrorOf>*</mirrorOf>
      <url>https://artifactory.azch.allianz/artifactory/virtual-maven-repo</url>
    </mirror>
  </mirrors>

  <!-- Profile für unterschiedliche Build-Umgebungen -->
  <profiles>
    <profile>
      <id>youngoitv</id>
      <activation>
        <!-- Dieses Profil ist immer aktiv -->
        <activeByDefault>true</activeByDefault>
      </activation>
      <repositories>
        <repository>
          <id>youngoitv-releases</id>
          <name>Allianz Tech Releases</name>
          <url>https://artifactory.azch.allianz/artifactory/libs-release</url>
          <releases>
            <enabled>true</enabled>
          </releases>
          <snapshots>
            <enabled>false</enabled>
          </snapshots>
        </repository>
        <repository>
          <id>youngoitv-snapshots</id>
          <name>Allianz Tech Snapshots</name>
          <url>https://artifactory.azch.allianz/artifactory/libs-snapshot</url>
          <releases>
            <enabled>false</enabled>
          </releases>
          <snapshots>
            <enabled>true</enabled>
            <!-- Snapshots täglich auf Updates prüfen -->
            <updatePolicy>daily</updatePolicy>
          </snapshots>
        </repository>
      </repositories>
      <pluginRepositories>
        <pluginRepository>
          <id>youngoitv-plugins</id>
          <name>Allianz Tech Plugin Repository</name>
          <url>https://artifactory.azch.allianz/artifactory/plugins-release</url>
          <releases>
            <enabled>true</enabled>
          </releases>
          <snapshots>
            <enabled>false</enabled>
          </snapshots>
        </pluginRepository>
      </pluginRepositories>
      <!-- Globale Properties für alle Projekte -->
      <properties>
        <maven.compiler.source>21</maven.compiler.source>
        <maven.compiler.target>21</maven.compiler.target>
        <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
      </properties>
    </profile>
  </profiles>

  <!-- Aktive Profile -->
  <activeProfiles>
    <activeProfile>youngoitv</activeProfile>
  </activeProfiles>

</settings>
```

> **Wichtig:** Den API-Key findest du in Artifactory unter: Einloggen → Klick auf deinen Benutzernamen oben rechts → **Edit Profile** → **Authentication Settings** → **API Key generieren**. Teile diesen Key niemals mit anderen und committe ihn niemals in ein Git-Repository.

### 5.4 Artifactory-Verbindung testen

Navigiere in ein beliebiges Maven-Projekt und führe aus:

```bash
mvn dependency:resolve
```

Maven sollte Abhängigkeiten von `artifactory.azch.allianz` herunterladen. Wenn Verbindungsfehler auftreten, prüfe ob VPN aktiv ist.

---

## 6. Git & GitHub Enterprise

Allianz Tech betreibt eine eigene GitHub Enterprise Instanz. Alle Repositories liegen dort, nicht auf github.com.

### 6.1 Git installieren

1. Lade Git for Windows von [https://git-scm.com/download/win](https://git-scm.com/download/win) herunter.
2. Empfohlene Einstellungen während der Installation:
   - Default editor: Visual Studio Code (oder deine bevorzugte IDE)
   - "Git from the command line and also from 3rd-party software" auswählen
   - "Use bundled OpenSSH" auswählen
   - "Use the OpenSSL library" auswählen
   - Line endings: "Checkout Windows-style, commit Unix-style line endings" (CRLF → LF)
   - Terminal: "Use Windows' default console window" oder "Use MinTTY"

### 6.2 Globale Git-Konfiguration setzen

Öffne Git Bash und führe folgende Befehle aus:

```bash
# Dein Name (erscheint in allen Commits)
git config --global user.name "Vorname Nachname"

# Deine Allianz Tech E-Mail
git config --global user.email "vorname.nachname@allianz.com"

# Standard-Branch-Name auf 'main' setzen
git config --global init.defaultBranch main

# Editor für Commit-Messages (Beispiel: VS Code)
git config --global core.editor "code --wait"

# Line-Endings: unter Windows CRLF auf LF konvertieren
git config --global core.autocrlf true

# Farben in der Konsolenausgabe aktivieren
git config --global color.ui auto

# Merge-Strategie: Rebase bevorzugen beim Pull (sauberere History)
git config --global pull.rebase true

# Konfiguration prüfen
git config --global --list
```

### 6.3 SSH-Key erstellen und in GitHub Enterprise hinterlegen

SSH ermöglicht passwortloses Authentifizieren bei Git-Operationen.

**SSH-Key generieren:**

```bash
# Im Git Bash ausführen
# Ersetze die E-Mail-Adresse mit deiner Allianz Tech Adresse
ssh-keygen -t ed25519 -C "vorname.nachname@allianz.com"

# Speicherort: Standard übernehmen (Enter drücken)
# Passphrase: Eine sichere Passphrase setzen (wird bei erstem Zugriff einmalig abgefragt)
```

**SSH-Agent starten und Key hinzufügen:**

```bash
# SSH-Agent starten
eval "$(ssh-agent -s)"

# Key zum Agent hinzufügen
ssh-add ~/.ssh/id_ed25519
```

**Public Key kopieren:**

```bash
# Inhalt des Public Keys anzeigen
cat ~/.ssh/id_ed25519.pub
# Ausgabe: ssh-ed25519 AAAAC3... vorname.nachname@allianz.com
```

**Key in GitHub Enterprise hinterlegen:**

1. Logge dich in GitHub Enterprise ein: `https://github.developer.allianz.io`
2. Klicke auf dein Profilbild → **Settings**
3. Navigiere zu **SSH and GPG keys** → **New SSH key**
4. Titel: `Allianz Tech Laptop - [Datum]`
5. Füge den kopierten Public Key ein und klicke **Add SSH key**

**Verbindung testen:**

```bash
ssh -T git@github.developer.allianz.io
```

Erwartete Ausgabe:
```
Hi vorname.nachname! You've successfully authenticated, but GitHub Enterprise does not provide shell access.
```

### 6.4 Deine zwei persönlichen Repositories anlegen

Jeder Lehrling hat zwei eigene Repositories in GitHub Enterprise:

| Repository | Zweck |
|---|---|
| `vorname-nachname-lerndoku` | Lerntagebuch, Wochenberichte, Quartalsdokumente, Reflexionen |
| `vorname-nachname-projekte` | Code der Übungsprojekte P01–P07 |

**Vorgehen:**
1. Logge dich in GitHub Enterprise ein: `https://github.developer.allianz.io`
2. Klicke oben rechts auf dein Profilbild → **Your repositories** → **New**
3. Erstelle `vorname-nachname-lerndoku` (privat, mit README initialisieren)
4. Erstelle `vorname-nachname-projekte` (privat, mit README initialisieren)
5. Gib deinem Ausbildner Zugriff: **Settings → Collaborators → Add people**

Die Templates für die Lerndokumentation findest du im Ausbildungsplan-Repository unter `07_lerndokumentation/templates/`.

### 6.5 Test-Clone durchführen

```bash
# In dein Projekte-Verzeichnis wechseln
cd /c/workspace

# Ausbildungsplan klonen (Referenz-Repo mit allen Anleitungen)
git clone git@github.developer.allianz.io:peter-meyer/ausbildungsplan.git

# Dein Lerndoku-Repo klonen (ersetze vorname-nachname)
git clone git@github.developer.allianz.io:[github-username]/vorname-nachname-lerndoku.git

# Status prüfen
cd vorname-nachname-lerndoku
git status
git log --oneline -10
```

---

## 7. kubectl & Azure CLI

Für die Arbeit mit Kubernetes-Clustern auf Azure (AKS) benötigst du `kubectl` und die Azure CLI.

### 7.1 Azure CLI installieren

1. Lade den Azure CLI Installer herunter: [https://aka.ms/installazurecliwindows](https://aka.ms/installazurecliwindows)
2. Führe das MSI-Installationspaket aus.
3. Installation prüfen:

```bash
az --version
```

**In Azure einloggen:**

```bash
az login
# Ein Browser-Fenster öffnet sich zur Authentifizierung
# Logge dich mit deinem Allianz Tech Azure AD Konto ein
```

### 7.2 kubectl installieren

```bash
# Über Azure CLI installieren (empfohlen)
az aks install-cli

# Oder direkt herunterladen von:
# https://kubernetes.io/docs/tasks/tools/install-kubectl-windows/
```

Installation prüfen:

```bash
kubectl version --client
```

### 7.3 Mit dem AKS Cluster verbinden

```bash
# Zuerst mit Azure einloggen
az login

# Die richtige Subscription auswählen
az account set --subscription "Allianz-Tech-Dev-Subscription"

# Credentials für den AKS Cluster herunterladen
# ClusterName und Ressourcengruppe beim Team Lead erfragen
az aks get-credentials \
  --resource-group rg-youngoitv-dev \
  --name aks-youngoitv-dev \
  --overwrite-existing

# Verbindung testen
kubectl get nodes

# Alle Namespaces anzeigen
kubectl get namespaces

# In den eigenen Namespace wechseln
kubectl config set-context --current --namespace=dein-team-namespace
```

### 7.4 kubectl Autovervollständigung einrichten (Git Bash)

```bash
# Bash-Completion aktivieren (in ~/.bashrc einfügen)
echo 'source <(kubectl completion bash)' >> ~/.bashrc
echo 'alias k=kubectl' >> ~/.bashrc
source ~/.bashrc
```

---

## 8. Docker Desktop

Docker wird für lokale Entwicklung und zum Testen von Container-Images verwendet.

### 8.1 Installation

1. Lade Docker Desktop for Windows herunter: [https://www.docker.com/products/docker-desktop/](https://www.docker.com/products/docker-desktop/)
2. Installationsvoraussetzungen: WSL 2 muss aktiviert sein (Docker Desktop führt die Aktivierung automatisch durch, falls nötig).
3. Führe das Installationsprogramm aus und starte den Rechner neu.
4. Starte Docker Desktop aus dem Startmenü.

### 8.2 Konfiguration

1. Docker Desktop öffnen → **Settings → Resources**
2. Empfohlene Ressourcen:
   - CPUs: 4 (mindestens 2)
   - Memory: 8 GB (mindestens 4 GB)
   - Swap: 2 GB
3. **Settings → Docker Engine**: Füge den internen Artifactory-Mirror ein, damit Docker Images intern bezieht:

```json
{
  "registry-mirrors": [
    "https://artifactory.azch.allianz/artifactory/docker-virtual"
  ],
  "insecure-registries": [],
  "debug": false
}
```

### 8.3 Installation prüfen

```bash
docker --version
docker run hello-world
```

### 8.4 Mit Artifactory Docker Registry verbinden

```bash
# Login in die interne Docker Registry
docker login artifactory.azch.allianz \
  -u dein.benutzername \
  -p dein-artifactory-api-key
```

---

## 9. Node.js & Angular CLI

Für Frontend-Projekte mit Angular wird Node.js und die Angular CLI benötigt.

### 9.1 Node.js installieren (via nvm)

Wir empfehlen die Verwendung von **nvm-windows** (Node Version Manager), da Projekte unterschiedliche Node.js Versionen benötigen können.

1. Lade nvm-windows herunter: [https://github.com/coreybutler/nvm-windows/releases](https://github.com/coreybutler/nvm-windows/releases) → `nvm-setup.exe`
2. Installiere nvm-windows.
3. Installiere die aktuelle LTS-Version von Node.js:

```bash
# Verfügbare Versionen anzeigen
nvm list available

# LTS-Version installieren (aktuell: Node 22.x)
nvm install 22.14.0

# Version aktivieren
nvm use 22.14.0

# Prüfen
node --version   # v22.14.0
npm --version    # 10.x.x
```

### 9.2 npm für Artifactory konfigurieren

Wie bei Maven sollen npm-Pakete über Artifactory bezogen werden:

```bash
# npm Registry auf internen Artifactory-Mirror setzen
npm config set registry https://artifactory.azch.allianz/artifactory/api/npm/npm-virtual/

# Authentifizierung (Base64-kodiertes user:password)
npm config set //artifactory.azch.allianz/artifactory/api/npm/npm-virtual/:_auth $(echo -n "dein.benutzername:dein-api-key" | base64)

# E-Mail setzen
npm config set //artifactory.azch.allianz/artifactory/api/npm/npm-virtual/:email vorname.nachname@allianz.com

# Konfiguration prüfen
npm config list
```

### 9.3 Angular CLI installieren

```bash
# Angular CLI global installieren
npm install -g @angular/cli

# Prüfen
ng version
```

Erwartete Ausgabe (Versionen können abweichen):
```
Angular CLI: 19.x.x
Node: 22.x.x
Package Manager: npm 10.x.x
```

### 9.4 Erstes Angular-Projekt testen

```bash
# Neues Test-Projekt erstellen
ng new mein-test-projekt --routing=true --style=scss

cd mein-test-projekt

# Entwicklungsserver starten
ng serve

# Browser öffnen: http://localhost:4200
```

---

## 10. Abschlusscheckliste

Gehe diese Checkliste durch, bevor du mit deiner ersten Aufgabe beginnst. Hake jeden Punkt ab, sobald er erfolgreich abgeschlossen ist.

### Voraussetzungen
- [ ] Laptop von IT erhalten
- [ ] VPN-Zugang funktioniert (Cisco AnyConnect verbindet sich)
- [ ] AD-Account aktiv (`vorname.nachname@allianz.com`)
- [ ] GitHub Enterprise Zugang vorhanden (Login auf `https://github.developer.allianz.io` möglich)
- [ ] JFrog Artifactory Zugang vorhanden (API-Key generiert)
- [ ] IntelliJ IDEA Lizenz aktiviert

### Java & Build
- [ ] `java -version` zeigt Java 21
- [ ] `javac -version` zeigt javac 21
- [ ] `JAVA_HOME` Umgebungsvariable gesetzt
- [ ] `mvn -version` zeigt Maven 3.9.x mit Java 21
- [ ] `settings.xml` mit Artifactory-Konfiguration erstellt
- [ ] `mvn dependency:resolve` läuft ohne Fehler in einem Testprojekt

### IDE
- [ ] IntelliJ IDEA installiert und lizenziert
- [ ] JDK 21 in IntelliJ als Project SDK konfiguriert
- [ ] SonarLint Plugin installiert und mit SonarQube verbunden
- [ ] Lombok Plugin installiert
- [ ] Maven Helper Plugin installiert
- [ ] Code Style auf Allianz Tech Standard gesetzt (120 Zeichen, 4 Spaces)
- [ ] Datei-Encoding auf UTF-8 gesetzt

### Git & GitHub
- [ ] `git --version` zeigt eine aktuelle Version
- [ ] `git config user.name` zeigt deinen Namen
- [ ] `git config user.email` zeigt deine Allianz Tech E-Mail
- [ ] SSH-Key erstellt und in GitHub Enterprise hinterlegt
- [ ] `ssh -T git@github.developer.allianz.io` zeigt Erfolgsmeldung
- [ ] Testrepository erfolgreich geklont

### Cloud & Container
- [ ] Azure CLI installiert (`az --version`)
- [ ] `az login` mit Azure AD Konto durchgeführt
- [ ] `kubectl version --client` funktioniert
- [ ] AKS Cluster verbunden (`kubectl get nodes` zeigt Nodes)
- [ ] Docker Desktop installiert und gestartet
- [ ] `docker run hello-world` erfolgreich
- [ ] Artifactory Docker Login erfolgreich

### Frontend (falls relevant)
- [ ] `node --version` zeigt Node.js 22.x
- [ ] `npm --version` zeigt npm 10.x
- [ ] npm auf Artifactory-Mirror konfiguriert
- [ ] `ng version` zeigt Angular CLI
- [ ] Test-Angular-Projekt gestartet (`ng serve` läuft auf localhost:4200)

---

### Alle Punkte abgehakt? Du bist bereit! 🎉

Wende dich bei Problemen an:
- **Deinen Ausbilder / Mentor**: Erste Anlaufstelle bei technischen Fragen
- **Team-Slack-Channel**: `#auszubildende` und `#dev-support`
- **IT Helpdesk**: Bei Zugangsproblemen und Hardware
- **Confluence**: Weitere interne Dokumentation unter `https://cmp.allianz.net`

Viel Erfolg bei deiner Ausbildung bei Allianz Tech!
