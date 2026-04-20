# P04 – CI/CD Pipeline: Automatisierung mit Jenkins & JFrog

| Attribut            | Wert                                                       |
|---------------------|------------------------------------------------------------|
| Projekt-ID          | P04                                                        |
| Lehrjahr            | 2. Lehrjahr                                                |
| Schwierigkeitsgrad  | Fortgeschrittener                                          |
| Geschätzter Aufwand | 2–3 Wochen                                                 |
| Voraussetzungen     | P03 abgeschlossen, Grundverständnis Linux/Shell            |
| Vorgänger-Projekt   | P03 – Spring Boot REST API                                 |
| Folge-Projekt       | P05 – Kubernetes auf Azure                                 |

---

## Lernziele

Nach Abschluss dieses Projekts kannst du:

- Das Konzept von CI (Continuous Integration) und CD (Continuous Delivery/Deployment) erklären und den Unterschied benennen
- Eine Jenkins-Pipeline als Code (`Jenkinsfile`) in der deklarativen Syntax schreiben
- Die Stages einer Pipeline (Checkout, Build, Test, Qualitätsanalyse, Artifact-Upload, Deploy) definieren und beschreiben
- GitHub Enterprise Webhooks konfigurieren, damit ein Push automatisch einen Jenkins-Build auslöst
- Artefakte (JAR-Dateien) mit Versionskonventionen in JFrog Artifactory ablegen
- Den Unterschied zwischen SNAPSHOT- und Release-Repositories erklären
- Jenkins-Credentials sicher verwalten (keine Passwörter im Code)
- Häufige Fehlerbilder in Pipelines diagnostizieren und beheben

---

## Konzepte: CI/CD erklärt

### Was ist Continuous Integration?

Jeder Entwickler integriert seinen Code mehrmals täglich in den gemeinsamen Hauptbranch. Ein automatisiertes System (Jenkins) baut den Code sofort und führt alle Tests aus. Das Ziel: Integrationsfehler werden innerhalb von Minuten erkannt, nicht erst nach Tagen.

### Was ist Continuous Delivery?

Der buildete und getestete Code wird automatisch in eine Testumgebung deployed. Jeder erfolgreiche Build könnte prinzipiell produktiv gehen – der Schritt in die Produktion ist aber noch manuell.

### Was ist Continuous Deployment?

Wie Continuous Delivery, aber der letzte Schritt in die Produktion ist ebenfalls automatisiert. Jeder erfolgreiche Build landet nach kurzer Zeit in der Produktivumgebung.

**Bei Allianz Tech**: Wir praktizieren Continuous Delivery. Der Deploy in die Produktivumgebung erfordert eine manuelle Freigabe.

### Warum JFrog Artifactory?

Ohne Artifactory würde jeder Entwickler Abhängigkeiten direkt aus dem Internet (Maven Central) ziehen. In einem Unternehmensumfeld ist das aus mehreren Gründen problematisch:

- Sicherheitsscans (Lizenzen, bekannte Schwachstellen) fehlen
- Build-Reproduzierbarkeit ist nicht garantiert
- Das Netzwerk des Unternehmens wäre direkt vom Internet abhängig

Artifactory ist ein interner Proxy, der externe Repositories spiegelt und eigene Artefakte speichert.

---

## Pipeline-Architektur

```
GitHub Enterprise         Jenkins                    JFrog Artifactory
      │                      │                              │
      │  Push / PR           │                              │
      │─────────────────────>│                              │
      │                      │  1. Checkout                 │
      │                      │──── git clone ──────────────>│
      │                      │                              │
      │                      │  2. Build                    │
      │                      │──── mvn package ─────────────│
      │                      │                              │
      │                      │  3. Test                     │
      │                      │──── mvn test ────────────────│
      │                      │                              │
      │                      │  4. Code Quality             │
      │                      │──── SonarQube ───────────────│
      │                      │                              │
      │                      │  5. Publish Artifact         │
      │                      │─────────────────────────────>│
      │                      │    libs-snapshot-local        │
      │                      │                              │
      │                      │  6. Deploy to Dev            │
      │                      │──── kubectl apply ───────────│
      │                      │                              │
      │  Build Status        │                              │
      │<─────────────────────│                              │
```

---

## Jenkinsfile – Vollständiges Beispiel

Lege das `Jenkinsfile` im Wurzelverzeichnis des P03-Repositories ab. Jenkins erkennt es automatisch.

```groovy
pipeline {
    agent any

    // Umgebungsvariablen, die in allen Stages verfügbar sind
    environment {
        MAVEN_OPTS       = '-Xmx512m -Xms256m'
        APP_NAME         = 'bibliothek-api'
        // Versionsnummer aus pom.xml auslesen
        APP_VERSION      = sh(
            script: "mvn help:evaluate -Dexpression=project.version -q -DforceStdout",
            returnStdout: true
        ).trim()
        // Artifactory-Konfiguration – Credentials kommen aus Jenkins Credential Store
        ARTIFACTORY_URL  = 'https://artifactory.azch.allianz/artifactory'
        ARTIFACTORY_REPO = APP_VERSION.endsWith('SNAPSHOT')
                           ? 'libs-snapshot-local'
                           : 'libs-release-local'
    }

    // Globale Optionen für die gesamte Pipeline
    options {
        timeout(time: 30, unit: 'MINUTES')       // Build-Timeout
        buildDiscarder(logRotator(numToKeepStr: '10'))  // Nur 10 Builds behalten
        disableConcurrentBuilds()                 // Keine parallelen Builds für denselben Branch
    }

    stages {

        // ─────────────────────────────────────────────────────────────
        // Stage 1: Checkout
        // ─────────────────────────────────────────────────────────────
        stage('Checkout') {
            steps {
                // Workspace bereinigen und Code auschecken
                cleanWs()
                checkout scm
                echo "Branch: ${env.BRANCH_NAME}"
                echo "Commit: ${env.GIT_COMMIT}"
                echo "Build-Version: ${APP_VERSION}"
            }
        }

        // ─────────────────────────────────────────────────────────────
        // Stage 2: Build
        // ─────────────────────────────────────────────────────────────
        stage('Build') {
            steps {
                sh '''
                    mvn clean package \
                        -DskipTests \
                        --batch-mode \
                        --no-transfer-progress
                '''
            }
            post {
                success {
                    // JAR-Datei als Jenkins-Artefakt archivieren (für manuelle Inspektion)
                    archiveArtifacts artifacts: 'target/*.jar', fingerprint: true
                }
            }
        }

        // ─────────────────────────────────────────────────────────────
        // Stage 3: Test
        // ─────────────────────────────────────────────────────────────
        stage('Test') {
            steps {
                sh '''
                    mvn test \
                        --batch-mode \
                        --no-transfer-progress
                '''
            }
            post {
                always {
                    // JUnit-Testberichte in Jenkins anzeigen
                    junit 'target/surefire-reports/*.xml'
                    // JaCoCo-Abdeckungsbericht veröffentlichen
                    jacoco(
                        execPattern: 'target/jacoco.exec',
                        classPattern: 'target/classes',
                        sourcePattern: 'src/main/java',
                        minimumLineCoverage: '80'
                    )
                }
            }
        }

        // ─────────────────────────────────────────────────────────────
        // Stage 4: Code-Qualität (SonarQube)
        // ─────────────────────────────────────────────────────────────
        stage('Code Quality') {
            // Nur auf main- und develop-Branches analysieren
            when {
                anyOf {
                    branch 'main'
                    branch 'develop'
                    branch pattern: 'release/*', comparator: 'GLOB'
                }
            }
            steps {
                // SonarQube-Credentials aus dem Jenkins Credential Store
                withSonarQubeEnv('SonarQube-Allianztech') {
                    sh '''
                        mvn sonar:sonar \
                            -Dsonar.projectKey=bibliothek-api \
                            -Dsonar.projectName="Bibliothek API" \
                            -Dsonar.java.coveragePlugin=jacoco \
                            --batch-mode \
                            --no-transfer-progress
                    '''
                }
                // Auf Quality Gate warten (max. 5 Minuten)
                timeout(time: 5, unit: 'MINUTES') {
                    waitForQualityGate abortPipeline: true
                }
            }
        }

        // ─────────────────────────────────────────────────────────────
        // Stage 5: Artefakt in Artifactory hochladen
        // ─────────────────────────────────────────────────────────────
        stage('Publish to Artifactory') {
            steps {
                // Artifactory-Plugin mit Credentials aus dem Jenkins Credential Store
                rtMavenDeployer(
                    id: 'bibliothek-deployer',
                    serverId: 'Artifactory-Allianztech',
                    releaseRepo: 'libs-release-local',
                    snapshotRepo: 'libs-snapshot-local'
                )
                rtMavenRun(
                    pom: 'pom.xml',
                    goals: 'deploy -DskipTests --batch-mode --no-transfer-progress',
                    deployerId: 'bibliothek-deployer'
                )
                rtPublishBuildInfo(
                    serverId: 'Artifactory-Allianztech'
                )
            }
        }

        // ─────────────────────────────────────────────────────────────
        // Stage 6: Deploy in Dev-Umgebung
        // ─────────────────────────────────────────────────────────────
        stage('Deploy to Dev') {
            // Nur deployen wenn der main-Branch gebaut wurde
            when {
                branch 'main'
            }
            steps {
                withCredentials([
                    string(credentialsId: 'k8s-dev-kubeconfig', variable: 'KUBECONFIG_CONTENT')
                ]) {
                    sh '''
                        # kubeconfig temporär ablegen
                        echo "$KUBECONFIG_CONTENT" > /tmp/kubeconfig
                        export KUBECONFIG=/tmp/kubeconfig

                        # Image-Tag in Deployment-Manifest aktualisieren
                        sed -i "s|IMAGE_TAG|${APP_VERSION}-${BUILD_NUMBER}|g" \
                            k8s/deployment.yaml

                        # Deployment anwenden
                        kubectl apply -f k8s/ --namespace=bibliothek-dev

                        # Warten bis Rollout abgeschlossen ist
                        kubectl rollout status deployment/bibliothek-api \
                            --namespace=bibliothek-dev \
                            --timeout=120s

                        # Aufräumen
                        rm /tmp/kubeconfig
                    '''
                }
            }
        }
    }

    // ─────────────────────────────────────────────────────────────────
    // Post-Aktionen: werden immer ausgeführt, unabhängig vom Ergebnis
    // ─────────────────────────────────────────────────────────────────
    post {
        always {
            echo "Pipeline abgeschlossen. Status: ${currentBuild.result}"
        }
        success {
            echo "Build erfolgreich: ${APP_NAME} v${APP_VERSION}"
            // Teams-Nachricht oder E-Mail bei Erfolg senden (optional)
        }
        failure {
            echo "Build fehlgeschlagen! Bitte Logs prüfen."
            // Bei Fehler: E-Mail an den Entwickler
            mail(
                to: "${env.CHANGE_AUTHOR_EMAIL}",
                subject: "BUILD FEHLGESCHLAGEN: ${APP_NAME} #${BUILD_NUMBER}",
                body: "Der Build ${BUILD_URL} ist fehlgeschlagen.\n\nBitte Logs prüfen."
            )
        }
        unstable {
            echo "Build instabil – Tests fehlgeschlagen oder Coverage zu niedrig."
        }
    }
}
```

---

## JFrog Artifactory: Artefakt-Konventionen

### Repository-Typen

| Repository-Typ     | Name (Beispiel)          | Verwendung                                              |
|--------------------|--------------------------|----------------------------------------------------------|
| Local – Snapshot   | `libs-snapshot-local`    | Entwicklungsversionen (`1.0-SNAPSHOT`), überschreibbar  |
| Local – Release    | `libs-release-local`     | Finale Releases (`1.0.0`), unveränderlich (immutable)   |
| Remote (Proxy)     | `maven-central-remote`   | Proxy für Maven Central                                 |
| Virtual            | `libs-virtual`           | Virtuelles Repo, das alle obigen zusammenfasst          |

**Wichtige Regel:** Eine Release-Version wird genau einmal deployed und dann nicht mehr überschrieben. SNAPSHOT-Versionen können beliebig oft ersetzt werden.

### Versions- und Namenskonventionen

```
ch/allianz/youngoitv/bibliothek-api/1.0-SNAPSHOT/bibliothek-api-1.0-20260416.142301-3.jar
                                            └──── Timestamp bei SNAPSHOTs

ch/allianz/youngoitv/bibliothek-api/1.0.0/bibliothek-api-1.0.0.jar
                                     └──── Release: keine Zeitstempel
```

**Maven-Versionsschema** (`MAJOR.MINOR.PATCH`):
- `1.0-SNAPSHOT` – aktive Entwicklung, nicht produktionsreif
- `1.0.0` – erster Release
- `1.0.1` – Bugfix-Release
- `1.1.0` – neues Feature, abwärtskompatibel
- `2.0.0` – Breaking Change

### Artefakt-Metadaten in Artifactory

Beim Build werden automatisch Metadaten hinterlegt:

| Property               | Wert                        |
|------------------------|-----------------------------|
| `build.name`           | `bibliothek-api`            |
| `build.number`         | Jenkins-Build-Nummer        |
| `build.timestamp`      | ISO-8601-Zeitstempel        |
| `vcs.revision`         | Git-Commit-Hash             |
| `vcs.branch`           | Branch-Name                 |

Diese Informationen ermöglichen es, zu jedem Artefakt den exakten Quellcode-Stand zu finden.

---

## Aufgaben: Schritt für Schritt

### Aufgabe 1: GitHub-Webhook konfigurieren (ca. 0,5 Tage)

**Ziel**: Jeder Push in das GitHub-Repository löst automatisch einen Jenkins-Build aus.

1. Gehe im GitHub-Enterprise-Repository zu **Settings → Webhooks → Add webhook**.
2. Payload URL: `https://jenkins.azch.allianz/github-webhook/`
3. Content type: `application/json`
4. Events: **Just the push event** und **Pull requests**
5. Speichern.

In Jenkins:
1. Öffne dein Pipeline-Job → **Configure**.
2. Aktiviere unter **Build Triggers**: `GitHub hook trigger for GITScm polling`.
3. Teste: Mache einen leeren Commit (`git commit --allow-empty -m "chore: trigger build"`) und pushe. Der Build sollte binnen Sekunden starten.

### Aufgabe 2: Jenkins-Pipeline anlegen (ca. 1 Tag)

**Ziel**: Ein Jenkins-Multibranch-Pipeline-Job verfolgt alle Branches des Repositories.

1. In Jenkins: **New Item → Multibranch Pipeline**.
2. Name: `bibliothek-api`
3. Branch Sources → GitHub Enterprise → Repository URL eintragen.
4. Credentials: Wähle den hinterlegten SSH-Key oder das Personal Access Token (PAT) aus dem Credential Store.
5. Scan Multibranch Pipeline Triggers: `Periodically if not otherwise run` – Interval: `1 minute`.
6. Speichern. Jenkins scannt das Repository und legt automatisch für jeden Branch mit `Jenkinsfile` einen Job an.

### Aufgabe 3: Credentials sicher hinterlegen (ca. 0,5 Tage)

**Ziel**: Kein Passwort oder Token steht im `Jenkinsfile` oder im Git-Repository.

In Jenkins: **Manage Jenkins → Credentials → System → Global credentials → Add Credentials**

| Credential-ID               | Typ                  | Inhalt                                            |
|-----------------------------|----------------------|---------------------------------------------------|
| `artifactory-deployer`      | Username + Password  | Technischer Artifactory-Nutzer                    |
| `sonarqube-token`           | Secret text          | SonarQube-API-Token                               |
| `k8s-dev-kubeconfig`        | Secret text          | Kubernetes-Kubeconfig als Base64 oder Plaintext   |
| `github-enterprise-webhook` | Secret text          | Webhook-Secret für Signaturvalidierung            |

Im `Jenkinsfile` werden Credentials so referenziert:

```groovy
withCredentials([usernamePassword(
    credentialsId: 'artifactory-deployer',
    usernameVariable: 'ARTIFACTORY_USER',
    passwordVariable: 'ARTIFACTORY_PASS'
)]) {
    sh 'curl -u $ARTIFACTORY_USER:$ARTIFACTORY_PASS ...'
}
```

### Aufgabe 4: `Jenkinsfile` in P03-Repository einpflegen (ca. 2 Tage)

1. Lege im Wurzelverzeichnis des `bibliothek-api`-Repositories eine Datei `Jenkinsfile` an (Inhalt: das vollständige Beispiel aus diesem Dokument, angepasst auf die realen Credential-IDs).
2. Lege einen Ordner `k8s/` an mit folgenden Dateien:
   - `deployment.yaml` – Kubernetes-Deployment für die Bibliotheks-API
   - `service.yaml` – Kubernetes-Service (ClusterIP)
3. Committe und pushe auf den `main`-Branch.
4. Beobachte in Jenkins, wie der Build automatisch startet und die Stages durchläuft.

### Aufgabe 5: Pipeline-Fehler intentional provozieren und beheben (ca. 1 Tag)

Lerne den Umgang mit fehlgeschlagenen Builds:

1. **Test-Fehler provozieren**: Ändere eine Assertion in einem Unittest absichtlich so, dass sie fehlschlägt. Push → der Build schlägt in der Test-Stage fehl. Korrigiere den Test.
2. **Coverage unterschreiten**: Kommentiere die Hälfte der Tests aus. Push → der Build schlägt wegen JaCoCo-Threshold fehl. Stelle Tests wieder her.
3. **Dependency-Problem simulieren**: Ändere die Version einer Dependency auf eine nicht existierende (`99.99.99`). Push → Build schlägt in der Build-Stage fehl.

---

## Kubernetes-Manifeste für Dev-Deployment

Lege folgende Dateien im `k8s/`-Ordner an:

**`k8s/deployment.yaml`**
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: bibliothek-api
  namespace: bibliothek-dev
  labels:
    app: bibliothek-api
spec:
  replicas: 1
  selector:
    matchLabels:
      app: bibliothek-api
  template:
    metadata:
      labels:
        app: bibliothek-api
    spec:
      containers:
        - name: bibliothek-api
          # IMAGE_TAG wird vom Jenkinsfile via sed ersetzt
          image: artifactory.azch.allianz/docker-local/bibliothek-api:IMAGE_TAG
          ports:
            - containerPort: 8080
          env:
            - name: SPRING_PROFILES_ACTIVE
              value: "dev"
            - name: SPRING_DATASOURCE_URL
              valueFrom:
                secretKeyRef:
                  name: bibliothek-db-secret
                  key: datasource-url
          resources:
            requests:
              memory: "256Mi"
              cpu: "100m"
            limits:
              memory: "512Mi"
              cpu: "500m"
          readinessProbe:
            httpGet:
              path: /actuator/health/readiness
              port: 8080
            initialDelaySeconds: 15
            periodSeconds: 10
          livenessProbe:
            httpGet:
              path: /actuator/health/liveness
              port: 8080
            initialDelaySeconds: 30
            periodSeconds: 30
```

**`k8s/service.yaml`**
```yaml
apiVersion: v1
kind: Service
metadata:
  name: bibliothek-api
  namespace: bibliothek-dev
spec:
  selector:
    app: bibliothek-api
  ports:
    - protocol: TCP
      port: 80
      targetPort: 8080
  type: ClusterIP
```

Damit die Readiness- und Liveness-Probes funktionieren, füge Spring Actuator zur `pom.xml` in P03 hinzu:

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-actuator</artifactId>
</dependency>
```

Und in `application.properties`:
```properties
management.endpoints.web.exposure.include=health,info
management.endpoint.health.probes.enabled=true
```

---

## Troubleshooting-Hinweise

### Problem: Maven-Build kann Abhängigkeiten nicht auflösen

**Symptom**: `Could not resolve dependencies for project ...` oder `Connection refused` beim Download.

**Ursachen und Lösungen**:

| Ursache                                       | Lösung                                                                 |
|-----------------------------------------------|------------------------------------------------------------------------|
| Jenkins-Agent hat keinen Internetzugang       | Prüfe, ob Artifactory als Mirror in `~/.m2/settings.xml` eingetragen ist |
| Artifactory-Proxy ist nicht erreichbar        | `curl https://artifactory.azch.allianz` vom Jenkins-Agent ausführen |
| Falsche Credentials für Artifactory           | Credential-ID im Jenkinsfile prüfen; Credentials in Jenkins neu anlegen |
| Dependency existiert nicht in Artifactory     | Repository-Admin kontaktieren, damit die Dependency importiert wird   |

**`settings.xml`-Vorlage für den Jenkins-Agent** (liegt unter `/var/jenkins_home/.m2/settings.xml`):

```xml
<settings>
  <mirrors>
    <mirror>
      <id>artifactory</id>
      <mirrorOf>*</mirrorOf>
      <url>https://artifactory.azch.allianz/artifactory/libs-virtual</url>
    </mirror>
  </mirrors>
  <servers>
    <server>
      <id>artifactory</id>
      <username>${env.ARTIFACTORY_USER}</username>
      <password>${env.ARTIFACTORY_PASS}</password>
    </server>
  </servers>
</settings>
```

### Problem: Credential-Konfigurationsfehler

**Symptom**: `CredentialsUnavailableException` oder `403 Forbidden` in einer Pipeline-Stage.

**Diagnose**:
1. In Jenkins: **Manage Jenkins → Credentials** – ist die Credential-ID korrekt geschrieben (case-sensitive)?
2. Stimmt der Scope? Credentials müssen im richtigen Scope (Global oder Folder) liegen.
3. Hat der Jenkins-Agent-Nutzer die nötige Berechtigung in Artifactory/SonarQube?

### Problem: SonarQube Quality Gate schlägt fehl

**Symptom**: Pipeline stoppt bei `waitForQualityGate` mit `FAILED`.

**Diagnose**:
1. Öffne die SonarQube-Oberfläche und schaue, welche Regel verletzt wurde.
2. Typische Ursachen: Coverage unter 80 %, neue Bugs/Code Smells über dem Threshold, Security Hotspots nicht bestätigt.
3. Behebe die Probleme im Code, committe und pushe erneut.

### Problem: Kubernetes-Rollout bleibt hängen

**Symptom**: `kubectl rollout status` läuft in Timeout.

**Diagnose**:
```bash
# Pod-Status prüfen
kubectl get pods -n bibliothek-dev

# Logs des fehlgeschlagenen Pods
kubectl logs <pod-name> -n bibliothek-dev --previous

# Events im Namespace
kubectl describe deployment bibliothek-api -n bibliothek-dev
```

**Häufige Ursachen**:
- Image-Tag existiert nicht in Artifactory (Tippfehler in `sed`-Befehl)
- Readiness Probe schlägt fehl (Anwendung startet nicht, Datenbankverbindung fehlt)
- Zu wenig Ressourcen im Cluster (OOMKilled)
- Secret für Datenbankverbindung fehlt im Namespace

### Problem: Webhook löst keinen Build aus

**Symptom**: Push in GitHub, aber Jenkins startet keinen Build.

**Diagnose**:
1. In GitHub: **Settings → Webhooks** – gibt es ein grünes Häkchen? Oder einen roten Fehler?
2. Ist die Jenkins-URL von GitHub erreichbar? (Firewall-Regel nötig?)
3. In Jenkins: **Manage Jenkins → System Log** – gibt es eine Fehlermeldung zur Webhook-Verarbeitung?
4. Alternativ: In Jenkins den Job manuell per **Scan Multibranch Pipeline Now** triggern.

---

## Bewertungskriterien

| Kriterium                          | Gewichtung | Beschreibung                                                               |
|------------------------------------|------------|----------------------------------------------------------------------------|
| Jenkinsfile Vollständigkeit        | 30 %       | Alle 6 Stages vorhanden, korrekte Syntax, Pipeline läuft durch            |
| Credentials-Sicherheit             | 15 %       | Kein einziges Passwort oder Token im Code; alles über Credential Store    |
| Webhook-Integration                | 10 %       | Push löst automatisch Build aus, kein manueller Trigger nötig             |
| Artefakt in Artifactory            | 20 %       | JAR landet im richtigen Repo, korrekte Versionierung, Build-Metadaten     |
| Deployment-Manifeste               | 15 %       | K8s-Manifeste vorhanden, Rollout funktioniert in Dev-Umgebung             |
| Troubleshooting                    | 10 %       | Mindestens ein Fehler wurde intentional provoziert und dokumentiert behoben|

---

## Tipps und Hinweise

**Das `Jenkinsfile` ist Code.** Es gehört ins Git-Repository, wird reviewed und unterliegt denselben Qualitätsanforderungen wie der Anwendungscode. Keine hartkodierten Werte.

**Fail Fast.** Platziere die schnellsten und wichtigsten Stages zuerst (Compile, Test). Teure Schritte (SonarQube, Deploy) kommen später. So bekommt der Entwickler schnell Feedback, ohne auf lange Stages warten zu müssen.

**`--no-transfer-progress`** bei Maven-Befehlen unterdrückt die Fortschrittsbalken, die in Jenkins-Logs zu tausenden unleserlichen Zeilen führen.

**Immutable Artifacts.** Ein Release-Artefakt (z. B. `1.0.0`) wird einmal erstellt und nie wieder überschrieben. Wenn ein Fehler gefunden wird, kommt ein neues Release (`1.0.1`). Das ist fundamental für Nachvollziehbarkeit.

**Build-Logs aufheben.** Jenkins löscht standardmässig ältere Builds. Die Einstellung `logRotator(numToKeepStr: '10')` im `Jenkinsfile` bewahrt die letzten 10 Builds. Passe diesen Wert an die Speicherkapazität des Jenkins-Servers an.

**Kein Deploy auf `main` bei fehlgeschlagenen Tests.** Die `when`-Bedingung in der Deploy-Stage stellt sicher, dass nur Builds, die alle vorherigen Stages bestanden haben, deployed werden. Das ist das Herzstück von CI/CD.

---

## Nächster Schritt

Wenn dieses Projekt abgenommen wurde, geht es weiter mit **[P05 – Kubernetes auf Azure](../P05_kubernetes/README.md)**: Die Anwendung wird in einem produktionsnahen Kubernetes-Cluster auf Azure betrieben, mit Helm-Charts, Ingress-Controller und Monitoring.
