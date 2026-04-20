# P05 – Kubernetes Deployment: Die Bibliotheks-API in der Cloud

## Projektübersicht

In diesem Projekt deployen wir die Spring Boot Bibliotheks-API (aus P03/P04) in einen Kubernetes-Cluster auf Azure. Du lernst, wie moderne Applikationen containerisiert, orchestriert und in der Cloud betrieben werden. Nach Abschluss dieses Projekts verstehst du den kompletten Weg von der Applikation bis zum laufenden Service in der Produktion.

**Voraussetzungen:** P03 (Spring Boot API) und P04 (CI/CD Pipeline) müssen abgeschlossen sein.

**Zeitaufwand:** 3–4 Wochen

---

## Lernziele

Nach Abschluss dieses Projekts kannst du:

### Docker & Containerisierung
- [ ] Erklären, was ein Container ist und wie er sich von einer VM unterscheidet
- [ ] Ein Dockerfile für eine Java/Spring Boot Applikation schreiben
- [ ] Docker Images bauen, taggen und lokal testen
- [ ] Den Unterschied zwischen Image und Container benennen
- [ ] Docker-spezifische Best Practices anwenden (Layer-Caching, Multi-Stage Builds, minimale Base Images)

### Kubernetes Grundkonzepte
- [ ] Die Kernressourcen erklären: Pod, Deployment, ReplicaSet, Service, Ingress
- [ ] ConfigMaps und Secrets für Konfiguration verwenden
- [ ] Namespaces zur Isolation von Umgebungen nutzen
- [ ] Liveness- und Readiness-Probes konfigurieren
- [ ] Resource Requests und Limits setzen
- [ ] Rolling Updates und Rollbacks durchführen

### kubectl – Die Kommandozeile
- [ ] Cluster-Status, Pods, Deployments abfragen
- [ ] Logs von Pods abrufen und auswerten
- [ ] In einen laufenden Pod einloggen (exec)
- [ ] Ressourcen anlegen, aktualisieren und löschen
- [ ] Deployment-History einsehen und Rollbacks ausführen

### Azure Kubernetes Service (AKS)
- [ ] Den Unterschied zwischen Self-Managed Kubernetes und einem Managed Service (AKS) beschreiben
- [ ] Die Kubeconfig für einen AKS-Cluster konfigurieren
- [ ] Das Azure Container Registry (ACR) als Image-Registry nutzen

### Helm
- [ ] Erklären, was Helm ist und warum es nützlich ist
- [ ] Ein einfaches Helm Chart für die Applikation erstellen
- [ ] Werte über `values.yaml` konfigurieren

---

## Hintergrundinformation: Warum Kubernetes?

Bevor du anfängst, lies diesen Abschnitt sorgfältig:

**Das Problem ohne Kubernetes:**
- Du hast eine Docker-App. Sie läuft auf einem Server.
- Der Server fällt aus → die App ist nicht mehr erreichbar.
- Hohe Last → ein einzelner Container kann nicht skalieren.
- Update einspielen → kurze Downtime, weil der Container neu gestartet wird.

**Was Kubernetes löst:**
- **Self-Healing:** Fällt ein Pod aus, startet Kubernetes automatisch einen neuen.
- **Skalierung:** Mit einem Befehl (`kubectl scale`) läuft die App auf 10 Instanzen.
- **Rolling Updates:** Neues Image wird schrittweise eingerollt, ohne Downtime.
- **Konfigurationsverwaltung:** Secrets und Config getrennt vom Code.
- **Service Discovery:** Pods finden einander automatisch über interne DNS-Namen.

---

## Aufgabe 1: Dockerfile für die Spring Boot App erstellen

### Hintergrund

Ein Dockerfile ist die Anleitung, wie dein Docker Image gebaut wird. Für Java-Applikationen gibt es einen bewährten Ansatz: den **Multi-Stage Build**. Dabei wird in einer ersten Stage gebaut (mit JDK) und das fertige Artefakt in einer zweiten, kleineren Stage (nur JRE) verpackt. Das Ergebnis ist ein deutlich kleineres Image.

### Aufgabe

Erstelle im Wurzelverzeichnis der Spring Boot App (aus P03) ein `Dockerfile`:

```dockerfile
# ============================================================
# Stage 1: Build
# Verwendet das vollständige JDK-Image zum Kompilieren
# ============================================================
FROM eclipse-temurin:21-jdk-alpine AS builder

WORKDIR /app

# Zuerst nur die pom.xml kopieren und Dependencies herunterladen.
# Docker cached diese Layer – wenn sich nur der Code ändert,
# müssen Dependencies nicht neu heruntergeladen werden.
COPY pom.xml .
RUN ./mvnw dependency:go-offline -B 2>/dev/null || true

COPY .mvn/ .mvn/
COPY mvnw .
RUN chmod +x mvnw

# Erst jetzt den Quellcode kopieren und bauen
COPY src ./src
RUN ./mvnw clean package -DskipTests -B

# ============================================================
# Stage 2: Runtime
# Nur das JRE – kein JDK, kein Maven, kein Quellcode
# Das Image ist dadurch ~200MB kleiner und sicherer
# ============================================================
FROM eclipse-temurin:21-jre-alpine

WORKDIR /app

# Sicherheit: Nicht als root ausführen
RUN addgroup -S appgroup && adduser -S appuser -G appgroup
USER appuser

# Nur das fertige JAR aus Stage 1 kopieren
COPY --from=builder /app/target/*.jar app.jar

# Port dokumentieren (nur Dokumentation – kein automatisches Publish)
EXPOSE 8080

# Startbefehl
ENTRYPOINT ["java", "-jar", "app.jar"]
```

### .dockerignore erstellen

Damit der Build-Kontext klein bleibt, erstelle auch eine `.dockerignore`-Datei:

```
target/
.git/
.gitignore
*.md
.idea/
*.iml
```

### Aufgaben

1. Erstelle das `Dockerfile` wie oben gezeigt im Projekt-Verzeichnis.
2. Erkläre in deinen eigenen Worten (als Kommentar im Dockerfile oder in einer kurzen `NOTES.md`), warum der Multi-Stage Build verwendet wird.
3. Baue das Image lokal: `docker build -t bibliothek-api:local .`
4. Starte einen Container: `docker run -p 8080:8080 bibliothek-api:local`
5. Teste mit curl oder Postman, dass die API antwortet.
6. Prüfe die Image-Grösse: `docker images bibliothek-api`. Was wäre die Grösse ohne Multi-Stage Build?

**Bonusaufgabe:** Füge einen Health-Check ins Dockerfile ein:

```dockerfile
HEALTHCHECK --interval=30s --timeout=5s --start-period=60s --retries=3 \
  CMD wget -qO- http://localhost:8080/actuator/health || exit 1
```

---

## Aufgabe 2: Docker Image bauen und in die Registry pushen

### Hintergrund

Das Image liegt jetzt lokal auf deinem Rechner. Damit Kubernetes es nutzen kann, muss es in einer **Container Registry** verfügbar sein. Bei Allianz Tech wird JFrog Artifactory (aus P04 bekannt) oder das Azure Container Registry (ACR) genutzt.

### Befehle (Azure Container Registry)

```bash
# Bei Azure einloggen (einmalig)
az login

# ACR-Login
az acr login --name <deine-registry-name>

# Image taggen – Format: <registry>/<repository>:<tag>
docker tag bibliothek-api:local <deine-registry>.azurecr.io/bibliothek-api:1.0.0
docker tag bibliothek-api:local <deine-registry>.azurecr.io/bibliothek-api:latest

# Image pushen
docker push <deine-registry>.azurecr.io/bibliothek-api:1.0.0
docker push <deine-registry>.azurecr.io/bibliothek-api:latest

# Prüfen ob das Image in der Registry angekommen ist
az acr repository list --name <deine-registry>
az acr repository show-tags --name <deine-registry> --repository bibliothek-api
```

### Aufgaben

1. Logge dich in die Azure Container Registry ein (Zugangsdaten beim Ausbildner erfragen).
2. Tagge dein Image korrekt.
3. Pushe das Image in die Registry.
4. Verifiziere im Azure Portal oder per CLI, dass das Image verfügbar ist.
5. **Diskussion mit Ausbildner:** Warum sollte man Images immer mit einem spezifischen Tag versehen und nicht nur `latest` verwenden?

---

## Aufgabe 3: Kubernetes Deployment YAML erstellen

### Hintergrund

In Kubernetes beschreibt man den gewünschten Zustand (Desired State) deklarativ in YAML-Dateien. Kubernetes sorgt kontinuierlich dafür, dass der tatsächliche Zustand dem gewünschten Zustand entspricht. Das ist das **Reconciliation Loop**-Prinzip.

Erstelle ein Verzeichnis `k8s/` im Projekt:

```
k8s/
├── namespace.yaml
├── deployment.yaml
├── service.yaml
├── ingress.yaml
├── configmap.yaml
└── secret.yaml
```

### namespace.yaml

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: bibliothek
  labels:
    app: bibliothek
    environment: dev
```

### deployment.yaml

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: bibliothek-api
  namespace: bibliothek
  labels:
    app: bibliothek-api
    version: "1.0.0"
spec:
  # Anzahl der gewünschten Pod-Instanzen
  replicas: 2

  # Wie wählt das Deployment seine Pods aus?
  selector:
    matchLabels:
      app: bibliothek-api

  # Strategie für Updates
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1        # Maximal 1 Pod mehr als gewünscht während Update
      maxUnavailable: 0  # Kein Pod darf während Update fehlen (Zero-Downtime)

  template:
    metadata:
      labels:
        app: bibliothek-api
        version: "1.0.0"
    spec:
      containers:
        - name: bibliothek-api
          image: <deine-registry>.azurecr.io/bibliothek-api:1.0.0
          imagePullPolicy: Always
          ports:
            - containerPort: 8080
              name: http

          # Umgebungsvariablen aus ConfigMap und Secret
          env:
            - name: SPRING_PROFILES_ACTIVE
              valueFrom:
                configMapKeyRef:
                  name: bibliothek-config
                  key: spring.profiles.active
            - name: DB_URL
              valueFrom:
                configMapKeyRef:
                  name: bibliothek-config
                  key: database.url
            - name: DB_PASSWORD
              valueFrom:
                secretKeyRef:
                  name: bibliothek-secret
                  key: database.password

          # Resource Requests (Mindestanforderung) und Limits (Maximum)
          resources:
            requests:
              memory: "256Mi"
              cpu: "250m"       # 250 Millicores = 0.25 CPU-Kerne
            limits:
              memory: "512Mi"
              cpu: "500m"

          # Readiness Probe: Ist der Pod bereit, Traffic zu empfangen?
          readinessProbe:
            httpGet:
              path: /actuator/health/readiness
              port: 8080
            initialDelaySeconds: 30
            periodSeconds: 10
            failureThreshold: 3

          # Liveness Probe: Lebt der Pod noch? (Neustart bei Fehler)
          livenessProbe:
            httpGet:
              path: /actuator/health/liveness
              port: 8080
            initialDelaySeconds: 60
            periodSeconds: 20
            failureThreshold: 3

      # Für ACR: Image Pull Secret konfigurieren
      imagePullSecrets:
        - name: acr-pull-secret
```

**Wichtige Lernfrage:** Warum gibt es zwei unterschiedliche Probes (Readiness vs. Liveness)? Diskutiere mit deinem Ausbildner.

### Aufgaben

1. Erstelle alle YAML-Dateien im `k8s/`-Verzeichnis.
2. Ersetze `<deine-registry>` durch den tatsächlichen ACR-Namen.
3. Erkläre schriftlich den Unterschied zwischen `requests` und `limits` bei Resources.
4. Erkläre den Unterschied zwischen `RollingUpdate` und `Recreate` als Update-Strategie.

---

## Aufgabe 4: Service und Ingress konfigurieren

### service.yaml

Ein Service ist der stabile Netzwerk-Endpunkt für deine Pods. Pods kommen und gehen (IP-Adressen ändern sich), aber der Service bleibt konstant.

```yaml
apiVersion: v1
kind: Service
metadata:
  name: bibliothek-api-service
  namespace: bibliothek
  labels:
    app: bibliothek-api
spec:
  # ClusterIP: Nur intern erreichbar (Standard)
  # NodePort: Auf jedem Node auf einem festen Port erreichbar
  # LoadBalancer: Erstellt Azure Load Balancer (teuer, für Produktion)
  type: ClusterIP

  selector:
    # Der Service leitet Traffic an alle Pods weiter, die dieses Label haben
    app: bibliothek-api

  ports:
    - name: http
      port: 80          # Port des Services (intern)
      targetPort: 8080  # Port des Containers
      protocol: TCP
```

### ingress.yaml

Der Ingress ist der "Türsteher" von aussen. Er nimmt HTTP/HTTPS-Anfragen von aussen entgegen und leitet sie an den richtigen Service weiter.

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: bibliothek-api-ingress
  namespace: bibliothek
  annotations:
    # Nginx Ingress Controller verwenden
    kubernetes.io/ingress.class: "nginx"
    # Automatisch SSL-Zertifikat via cert-manager beantragen
    cert-manager.io/cluster-issuer: "letsencrypt-prod"
    # Alle Requests mit /api/ Prefix an diesen Service weiterleiten
    nginx.ingress.kubernetes.io/rewrite-target: /$2
spec:
  tls:
    - hosts:
        - bibliothek.dev.azch.allianz
      secretName: bibliothek-tls-cert
  rules:
    - host: bibliothek.dev.azch.allianz
      http:
        paths:
          - path: /api(/|$)(.*)
            pathType: Prefix
            backend:
              service:
                name: bibliothek-api-service
                port:
                  number: 80
```

### Aufgaben

1. Erstelle `service.yaml` und `ingress.yaml`.
2. Wende alle Ressourcen an:
   ```bash
   kubectl apply -f k8s/namespace.yaml
   kubectl apply -f k8s/
   ```
3. Prüfe den Status:
   ```bash
   kubectl get all -n bibliothek
   kubectl get ingress -n bibliothek
   ```
4. **Reflexionsfrage:** Was ist der Unterschied zwischen einem Service vom Typ `ClusterIP`, `NodePort` und `LoadBalancer`? Wann würde man welchen verwenden?

---

## Aufgabe 5: ConfigMaps für Umgebungsvariablen

### configmap.yaml

ConfigMaps trennen die Konfiguration vom Code. Verschiedene Umgebungen (dev, test, prod) können dieselbe App mit unterschiedlicher Konfiguration betreiben.

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: bibliothek-config
  namespace: bibliothek
data:
  # Einfache Key-Value-Paare
  spring.profiles.active: "kubernetes"
  database.url: "jdbc:postgresql://bibliothek-postgres:5432/bibliothekdb"
  server.port: "8080"
  logging.level: "INFO"

  # Mehrzeilige Konfiguration als Properties-Datei
  application.properties: |
    spring.jpa.hibernate.ddl-auto=validate
    spring.jpa.show-sql=false
    management.endpoints.web.exposure.include=health,info,metrics
    management.endpoint.health.show-details=always
```

### ConfigMap als Volume einbinden (Alternative zu env vars)

```yaml
# Im Deployment unter spec.template.spec:
volumes:
  - name: config-volume
    configMap:
      name: bibliothek-config

# Im Container:
volumeMounts:
  - name: config-volume
    mountPath: /app/config
    readOnly: true
```

### Aufgaben

1. Erstelle die `configmap.yaml` und passe die Werte für deine Umgebung an.
2. Wende sie an: `kubectl apply -f k8s/configmap.yaml`
3. Prüfe den Inhalt: `kubectl describe configmap bibliothek-config -n bibliothek`
4. Erkläre den Unterschied zwischen Konfiguration als Umgebungsvariable vs. als eingemountete Datei. Wann ist welcher Ansatz besser?
5. **Bonusaufgabe:** Erstelle eine zweite ConfigMap für die `test`-Umgebung mit anderen Werten. Wie würdest du zwischen den Umgebungen wechseln?

---

## Aufgabe 6: Secrets für Datenbankpasswörter

### Hintergrund

Secrets sind wie ConfigMaps, aber für sensible Daten. **Wichtig:** Kubernetes-Secrets werden standardmässig nur Base64-kodiert gespeichert – das ist **keine Verschlüsselung**. In der Produktion verwendet man zusätzlich Azure Key Vault oder Sealed Secrets.

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: bibliothek-secret
  namespace: bibliothek
type: Opaque
data:
  # Werte müssen Base64-kodiert sein!
  # echo -n 'mein-geheimes-passwort' | base64
  database.password: bWVpbi1nZWhlaW1lcy1wYXNzd29ydA==
  database.username: YmlibGlvdGhlaw==
```

### Secret über kubectl erstellen (sicherer als YAML)

```bash
# Secret direkt erstellen – kein YAML mit Passwort in Git!
kubectl create secret generic bibliothek-secret \
  --from-literal=database.password='mein-sicheres-passwort' \
  --from-literal=database.username='bibliothekuser' \
  --namespace=bibliothek
```

### Aufgaben

1. Erstelle das Secret per `kubectl create secret` (nicht per YAML mit Klartext-Passwort).
2. Prüfe: `kubectl get secret bibliothek-secret -n bibliothek -o yaml`
3. Was siehst du? Dekodiere den Wert: `echo 'bWVpbi1nZWhlaW1lcy1wYXNzd29ydA==' | base64 --decode`
4. **Kritische Reflexion:** Warum sollten Secret-YAMLs mit echten Passwörtern **niemals** in Git eingecheckt werden? Was sind die Alternativen (Azure Key Vault, External Secrets Operator)?
5. Dokumentiere deine Erkenntnisse in einer kurzen `SECURITY_NOTES.md`.

---

## Aufgabe 7: Rolling Updates durchführen

### Einen Update auslösen

```bash
# Methode 1: Image-Tag im Deployment aktualisieren
kubectl set image deployment/bibliothek-api \
  bibliothek-api=<registry>.azurecr.io/bibliothek-api:1.1.0 \
  -n bibliothek

# Methode 2: Deployment-YAML editieren und apply
# Ändere den image-Tag in deployment.yaml, dann:
kubectl apply -f k8s/deployment.yaml

# Update-Fortschritt beobachten
kubectl rollout status deployment/bibliothek-api -n bibliothek

# Deployment-History anzeigen
kubectl rollout history deployment/bibliothek-api -n bibliothek
```

### Rollback durchführen

```bash
# Auf vorherige Version zurückrollen
kubectl rollout undo deployment/bibliothek-api -n bibliothek

# Auf eine bestimmte Version zurückrollen
kubectl rollout undo deployment/bibliothek-api --to-revision=2 -n bibliothek
```

### Nützliche Debugging-Befehle

```bash
# Alle Pods im Namespace anzeigen
kubectl get pods -n bibliothek

# Logs eines Pods anzeigen
kubectl logs -f <pod-name> -n bibliothek

# In einen laufenden Pod einloggen
kubectl exec -it <pod-name> -n bibliothek -- /bin/sh

# Details zu einem Pod anzeigen (Events sind wichtig bei Problemen!)
kubectl describe pod <pod-name> -n bibliothek

# Ressourcenverbrauch anzeigen
kubectl top pods -n bibliothek
```

### Aufgaben

1. Baue ein neues Image mit einem Code-Change (z. B. ändere die Version in `application.properties`).
2. Pushe das neue Image mit Tag `1.1.0` in die Registry.
3. Führe ein Rolling Update durch und beobachte den Prozess live.
4. Prüfe die Rollout-History.
5. Führe einen Rollback auf Version `1.0.0` durch.
6. Beobachte während des Updates: `kubectl get pods -n bibliothek -w` (watch-Modus). Was siehst du?

---

## Aufgabe 8: Jenkins Pipeline um Deploy-Stage erweitern

### Hintergrund

Die Jenkins Pipeline aus P04 endet bisher beim Push des Docker Images in die Registry. Jetzt erweitern wir sie um eine automatische Deployment-Stage.

### Jenkinsfile (Ergänzung)

Füge folgende Stage zur bestehenden Pipeline hinzu:

```groovy
// Am Anfang der Pipeline – Parameter für die Umgebung
parameters {
    choice(
        name: 'DEPLOY_ENV',
        choices: ['dev', 'test'],
        description: 'Ziel-Umgebung für das Deployment'
    )
    booleanParam(
        name: 'SKIP_DEPLOY',
        defaultValue: false,
        description: 'Deployment überspringen (nur Build & Test)'
    )
}

// Neue Stage nach dem Docker-Push
stage('Deploy to Kubernetes') {
    when {
        allOf {
            branch 'main'
            not { expression { params.SKIP_DEPLOY } }
        }
    }
    steps {
        script {
            def imageTag = "${BUILD_NUMBER}"
            def namespace = "bibliothek-${params.DEPLOY_ENV}"

            // Kubeconfig aus Jenkins Credentials laden
            withCredentials([file(credentialsId: 'kubeconfig-aks-dev', variable: 'KUBECONFIG')]) {
                sh """
                    # Image-Tag im Deployment aktualisieren
                    kubectl set image deployment/bibliothek-api \
                        bibliothek-api=${ACR_REGISTRY}/bibliothek-api:${imageTag} \
                        -n ${namespace} \
                        --kubeconfig=${KUBECONFIG}

                    # Warten bis Rollout abgeschlossen (Timeout: 5 Minuten)
                    kubectl rollout status deployment/bibliothek-api \
                        -n ${namespace} \
                        --timeout=300s \
                        --kubeconfig=${KUBECONFIG}
                """
            }
        }
    }
    post {
        success {
            echo "Deployment in ${params.DEPLOY_ENV} erfolgreich!"
        }
        failure {
            // Automatischer Rollback bei fehlgeschlagenem Deployment
            withCredentials([file(credentialsId: 'kubeconfig-aks-dev', variable: 'KUBECONFIG')]) {
                sh """
                    kubectl rollout undo deployment/bibliothek-api \
                        -n bibliothek-${params.DEPLOY_ENV} \
                        --kubeconfig=${KUBECONFIG}
                """
            }
            error "Deployment fehlgeschlagen – Rollback wurde durchgeführt!"
        }
    }
}

stage('Smoke Test') {
    when {
        branch 'main'
    }
    steps {
        script {
            // Kurz warten, bis der Service stabil ist
            sleep(time: 15, unit: 'SECONDS')
            // Einfacher Health-Check gegen den frisch deployen Service
            sh """
                curl -f http://bibliothek.dev.azch.allianz/api/actuator/health \
                    || exit 1
            """
        }
    }
}
```

### Aufgaben

1. Erweitere dein `Jenkinsfile` aus P04 um die Deploy-Stage.
2. Konfiguriere das Kubeconfig-Credential in Jenkins (Anleitung beim Ausbildner erfragen).
3. Führe einen vollständigen Pipeline-Run durch: Code-Change → Build → Test → Docker Push → Kubernetes Deploy.
4. Provoziere absichtlich einen Fehler (z. B. falscher Image-Tag) und prüfe, ob der automatische Rollback funktioniert.
5. **Dokumentation:** Beschreibe den gesamten CI/CD-Fluss von Git-Push bis zum laufenden Pod in einem Diagramm oder einer Liste.

---

## Helm Basics (Bonus)

### Was ist Helm?

Helm ist der Paketmanager für Kubernetes. Statt viele einzelne YAML-Dateien zu verwalten, bündelst du sie in einem **Chart** und kannst Werte wie Image-Tag oder Replica-Count über eine `values.yaml` steuern.

### Helm Chart erstellen

```bash
# Neues Chart erstellen
helm create bibliothek-api

# Struktur:
# bibliothek-api/
# ├── Chart.yaml          # Metadaten des Charts
# ├── values.yaml         # Standardwerte
# ├── templates/          # Kubernetes-YAML-Vorlagen mit Helm-Templating
# │   ├── deployment.yaml
# │   ├── service.yaml
# │   └── ingress.yaml
# └── charts/             # Abhängigkeiten (andere Charts)
```

### values.yaml (Beispiel)

```yaml
replicaCount: 2

image:
  repository: <registry>.azurecr.io/bibliothek-api
  tag: "1.0.0"
  pullPolicy: Always

service:
  type: ClusterIP
  port: 80

ingress:
  enabled: true
  host: bibliothek.dev.azch.allianz

resources:
  requests:
    memory: "256Mi"
    cpu: "250m"
  limits:
    memory: "512Mi"
    cpu: "500m"
```

### Helm Chart installieren und aktualisieren

```bash
# Chart installieren
helm install bibliothek-api ./bibliothek-api \
  --namespace bibliothek \
  --create-namespace

# Mit anderen Werten (z. B. für Produktion)
helm install bibliothek-api-prod ./bibliothek-api \
  --namespace bibliothek-prod \
  --set replicaCount=5 \
  --set image.tag=2.0.0

# Update einspielen
helm upgrade bibliothek-api ./bibliothek-api \
  --namespace bibliothek \
  --set image.tag=1.1.0

# Rollback
helm rollback bibliothek-api 1 --namespace bibliothek

# Installierte Releases anzeigen
helm list --all-namespaces
```

### Bonusaufgaben

1. Konvertiere deine `k8s/`-YAML-Dateien in ein Helm Chart.
2. Erstelle zwei `values`-Dateien: `values-dev.yaml` und `values-prod.yaml`.
3. Installiere das Chart für die dev-Umgebung und prüfe das Ergebnis.

---

## Häufige Fehler und Debugging

| Problem | Symptom | Lösung |
|---|---|---|
| ImagePullBackOff | Pod startet nicht | Falsche Registry-URL oder fehlende Pull-Credentials |
| CrashLoopBackOff | Pod startet und fällt immer wieder ab | `kubectl logs <pod>` prüfen – meist App-Fehler beim Start |
| Pending | Pod bleibt in "Pending" | Zu wenig Ressourcen im Cluster (`kubectl describe pod`) |
| Readiness Probe schlägt fehl | Pod bekommt keinen Traffic | App braucht länger zum Starten → `initialDelaySeconds` erhöhen |
| ConfigMap nicht gefunden | Pod startet nicht | ConfigMap muss vor dem Deployment angelegt werden |

---

## Abgabe und Bewertungskriterien

### Was muss abgegeben werden?

- [ ] `Dockerfile` (mit Multi-Stage Build) im Projekt-Repository
- [ ] `k8s/`-Verzeichnis mit allen YAML-Dateien (keine echten Passwörter!)
- [ ] Erweitertes `Jenkinsfile` mit Deploy-Stage
- [ ] Kurze Dokumentation (`DEPLOYMENT.md`):
  - Welche Ressourcen wurden angelegt?
  - Wie wird ein Update eingespielt?
  - Welche Probleme sind aufgetreten und wie wurden sie gelöst?
- [ ] Screenshot oder Log des erfolgreichen Deployments

### Bewertungskriterien

| Kriterium | Punkte |
|---|---|
| Dockerfile korrekt und mit Multi-Stage Build | 15 |
| Alle Kubernetes-Ressourcen vollständig und korrekt | 25 |
| Keine Passwörter oder Secrets im Git-Repository | 15 |
| Rolling Update und Rollback funktionieren | 20 |
| Jenkins-Pipeline um Deploy-Stage erweitert | 15 |
| Dokumentation verständlich und vollständig | 10 |
| **Gesamt** | **100** |

---

## Weiterführende Ressourcen

- [Kubernetes Dokumentation (deutsch)](https://kubernetes.io/de/docs/home/)
- [kubectl Cheat Sheet](https://kubernetes.io/docs/reference/kubectl/cheatsheet/)
- [Azure AKS Dokumentation](https://docs.microsoft.com/de-de/azure/aks/)
- [Helm Dokumentation](https://helm.sh/docs/)
- Internes Wiki: `cmp.allianz.net/kubernetes`
- Ansprechpartner: Peter Meyer (Ausbildner), Platform-Team (#k8s-support im Teams-Channel)
