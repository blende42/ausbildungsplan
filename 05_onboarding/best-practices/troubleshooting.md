# Troubleshooting Guide

**Zielgruppe:** Auszubildende bei der Problemlösung im Entwicklungsalltag
**Letzte Aktualisierung:** April 2026

> **Tipp:** Bevor du deinen Ausbilder fragst, versuche das Problem selbst zu lösen. Dieser Guide deckt die häufigsten Probleme ab. Beschreibe beim Fragen immer: Was hast du getan? Was hast du erwartet? Was ist tatsächlich passiert? (Fehlermeldung kopieren!)

---

## Inhaltsverzeichnis

1. [Maven Probleme](#1-maven-probleme)
2. [Java & IntelliJ Probleme](#2-java--intellij-probleme)
3. [Spring Boot Probleme](#3-spring-boot-probleme)
4. [Git Probleme](#4-git-probleme)
5. [Kubernetes Probleme](#5-kubernetes-probleme)
6. [Jenkins Probleme](#6-jenkins-probleme)

---

## 1. Maven Probleme

### 1.1 "Could not resolve dependencies" – Abhängigkeiten können nicht heruntergeladen werden

**Fehlerbild:**
```
[ERROR] Failed to execute goal on project my-service: Could not resolve dependencies for project
        ch.allianz.youngoitv:my-service:jar:1.0.0-SNAPSHOT:
        Could not transfer artifact org.springframework.boot:spring-boot-starter:jar:3.4.0
        from/to allianz-tech-mirror (https://artifactory.allianz-tech.de/...):
        Connection refused (Connection refused)
```

**Mögliche Ursachen und Lösungen:**

**Ursache 1: VPN nicht aktiv**
```bash
# Prüfen: Kann Artifactory erreicht werden?
curl -I https://artifactory.allianz-tech.de/artifactory/

# Wenn keine Antwort: VPN starten (Cisco AnyConnect)
# Nach VPN-Verbindung erneut versuchen
```

**Ursache 2: settings.xml fehlt oder ist falsch konfiguriert**
```bash
# Prüfen, ob settings.xml existiert
ls ~/.m2/settings.xml

# Inhalt prüfen
cat ~/.m2/settings.xml

# Prüfen: Ist die Mirror-URL korrekt?
# Muss sein: https://artifactory.allianz-tech.de/artifactory/virtual-maven-repo
# Und: <mirrorOf>*</mirrorOf>
```

Stelle sicher, dass `settings.xml` dem Schema aus `dev-environment.md` entspricht.

**Ursache 3: Falscher API-Key oder Benutzername**
```bash
# Test: Artifactory-Login manuell prüfen
curl -u dein.benutzername:dein-api-key \
     https://artifactory.allianz-tech.de/artifactory/api/system/ping

# Erwartete Antwort: "OK"
# Falls "Unauthorized": API-Key in Artifactory neu generieren
```

**Ursache 4: Artefakt existiert nicht in Artifactory**
```
[ERROR] Could not find artifact ch.allianz.youngoitv:internal-lib:jar:2.1.0
```
- Prüfe in Artifactory UI, ob das Artefakt vorhanden ist: `https://artifactory.allianz-tech.de`
- Vielleicht wurde die Version noch nicht deployed? Kollegen fragen.
- Prüfe, ob SNAPSHOT-Version in der pom.xml korrekt ist.

**Ursache 5: Proxy-Konfiguration fehlt (seltener)**
```xml
<!-- In ~/.m2/settings.xml, falls ein Proxy benötigt wird -->
<proxies>
  <proxy>
    <id>allianz-tech-proxy</id>
    <active>true</active>
    <protocol>http</protocol>
    <host>proxy.allianz-tech.de</host>
    <port>8080</port>
    <nonProxyHosts>*.allianz-tech.de|localhost</nonProxyHosts>
  </proxy>
</proxies>
```

---

### 1.2 "BUILD FAILURE" bei Tests

**Fehlerbild:**
```
[INFO] -------------------------------------------------------
[INFO]  T E S T S
[INFO] -------------------------------------------------------
[ERROR] Tests run: 5, Failures: 1, Errors: 0, Skipped: 0
[ERROR] BUILD FAILURE
```

**Schritt-für-Schritt Analyse:**

**Schritt 1: Details der fehlgeschlagenen Tests lesen**
```bash
# Nur Testfehler anzeigen (kürzer als voller Output)
mvn test | grep -A 20 "FAILED\|Tests run.*Failures"

# Oder: Surefire-Testreports lesen
cat target/surefire-reports/ch.allianz.youngoitv.PaymentServiceTest.txt
```

**Schritt 2: Einzelnen Test ausführen**
```bash
# Nur eine Test-Klasse ausführen
mvn test -Dtest=PaymentServiceTest

# Nur eine Test-Methode ausführen
mvn test -Dtest=PaymentServiceTest#shouldProcessPaymentSuccessfully

# Mit ausführlichem Output
mvn test -Dtest=PaymentServiceTest -X 2>&1 | head -100
```

**Schritt 3: Häufige Testfehler**

```
org.mockito.exceptions.misusing.InvalidUseOfMatchersException
```
→ Mockito-Matcher werden falsch verwendet. Beispiel: `when(service.find(1L, anyString()))` muss `when(service.find(eq(1L), anyString()))` heissen – entweder alle Argumente mit Matchern oder gar keine.

```
java.lang.AssertionError: expected: <200> but was: <404>
```
→ Test erwartet anderen HTTP-Status. Spring MockMvc-Test schlägt fehl. URL oder Controller-Mapping prüfen.

```
org.springframework.beans.factory.NoSuchBeanDefinitionException
```
→ Ein Bean fehlt im Test-Kontext. `@SpringBootTest`, `@MockBean`, oder fehlende `@ComponentScan` prüfen.

```
Could not initialize class ... ExceptionInInitializerError
```
→ Statische Initialisierung schlägt fehl. Oft ein Konfigurationsfehler oder fehlende Testdaten.

**Schritt 4: Tests im Debug-Modus ausführen (IntelliJ)**
1. Klicke neben der Testmethode auf den grünen Pfeil → "Debug ..."
2. Breakpoint in der Testmethode setzen
3. Schrittweise durchgehen und prüfen, wo der Wert vom Erwarteten abweicht

---

### 1.3 Lokales Repository bereinigen

Manchmal werden fehlerhafte oder unvollständige JARs gecached. Das lokale Repository bereinigen hilft:

```bash
# Option 1: Nur Snapshots bereinigen (am häufigsten nötig)
mvn dependency:purge-local-repository -DsnapshotsOnly=true

# Option 2: Bestimmtes Artefakt aus dem Cache löschen
rm -rf ~/.m2/repository/ch/allianz/youngoitv/payment-service/

# Option 3: Alle corrupted Downloads entfernen
find ~/.m2/repository -name "*.lastUpdated" -delete

# Option 4: Gesamtes lokales Repository löschen (Kernlösung, dauert länger)
# VORSICHT: Alles wird neu heruntergeladen (~500 MB - 2 GB)
rm -rf ~/.m2/repository/
# Danach: mvn install lädt alles neu herunter

# Option 5: In Maven offline-Modus prüfen, was lokal verfügbar ist
mvn dependency:resolve --offline
```

---

### 1.4 "Encoding" Probleme

```
[WARNING] File encoding has not been set, using platform encoding windows-1252
```

**Lösung:** In `pom.xml` oder `settings.xml` sicherstellen:
```xml
<properties>
    <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
    <project.reporting.outputEncoding>UTF-8</project.reporting.outputEncoding>
</properties>
```

---

## 2. Java & IntelliJ Probleme

### 2.1 SDK nicht gefunden in IntelliJ

**Fehlerbild:**
- Roter Rahmen unten in IntelliJ: "Project SDK is not defined"
- Importfehler für alle Klassen, obwohl `java.lang.String` bekannt sein sollte
- Kompilierung scheitert mit "cannot find symbol" für Standard-Java-Klassen

**Lösung:**
1. **File → Project Structure** (Shortcut: `Ctrl+Alt+Shift+S`)
2. **Project → SDK** → Klicke auf das Dropdown
3. Falls kein JDK 21 sichtbar: **Add SDK → JDK** → Navigiere zu `C:\Program Files\Eclipse Adoptium\jdk-21...`
4. Wenn JDK noch nicht installiert: Installiere es gemäss `dev-environment.md`

Für Maven-Module zusätzlich:
1. **File → Project Structure → Modules**
2. Für jedes Modul: Tab "Dependencies" → Module SDK auf JDK 21 setzen

```bash
# Alternativ: Maven-Projekt neu importieren
# File → Invalidate Caches / Restart
# Dann: Rechtsklick auf pom.xml → Maven → Reimport
```

---

### 2.2 "Cannot find symbol" Kompilierungsfehler

**Fehlerbild:**
```
error: cannot find symbol
    symbol:   class OrderService
    location: class OrderController
```

**Diagnose und Lösungen:**

**Ursache 1: Import fehlt**
```java
// Fehler
public class OrderController {
    private OrderService orderService;  // OrderService nicht importiert!
}

// Lösung: In IntelliJ: Alt+Enter auf die rote Markierung → "Import class"
import ch.allianz.youngoitv.payment.service.OrderService;
```

**Ursache 2: Tippfehler**
```bash
# Klasse heisst OrderService aber du schreibst OrderServcie
# Lösung: IntelliJ zeigt es an, Alt+Enter → Korrekter Name
```

**Ursache 3: Fehlende Abhängigkeit in pom.xml**
```bash
# Die Klasse kommt aus einer externen Bibliothek, die nicht in pom.xml steht
# Lösung: In IntelliJ: Alt+Enter → "Add Maven dependency"
# Oder: Bibliothek in Artifactory suchen und manuell in pom.xml hinzufügen
```

**Ursache 4: IntelliJ-Cache veraltet**
```
# Lösung: File → Invalidate Caches / Restart → "Invalidate and Restart"
# Danach: Maven-Reload (Elefant-Icon in der Maven-Toolbox)
```

**Ursache 5: Lombok-generierte Methoden nicht gefunden** → Siehe nächster Abschnitt

---

### 2.3 Lombok-Annotierungen werden nicht erkannt

**Fehlerbild:**
```
error: cannot find symbol
    symbol:   method getCustomerId()
    location: class Order
```
Die Klasse `Order` hat `@Data` oder `@Getter`, aber IntelliJ findet `getCustomerId()` nicht.

**Diagnose:**
```bash
# Prüfen: Lombok ist als Abhängigkeit in pom.xml?
grep -r "lombok" pom.xml
# Sollte zeigen: <artifactId>lombok</artifactId>

# Prüfen: Annotation Processing aktiv?
```

**Lösungen:**

**Lösung 1: Annotation Processing aktivieren (häufigste Ursache)**
1. **File → Settings → Build, Execution, Deployment → Compiler → Annotation Processors**
2. "Enable annotation processing" aktivieren
3. "Obtain processors from project classpath" auswählen
4. Projekt neu bauen: **Build → Rebuild Project**

**Lösung 2: Lombok Plugin installieren**
1. **File → Settings → Plugins**
2. Suche nach "Lombok"
3. Installieren und IntelliJ neu starten

**Lösung 3: Lombok-Version prüfen**
```xml
<!-- In pom.xml: Lombok muss vorhanden sein -->
<dependency>
    <groupId>org.projectlombok</groupId>
    <artifactId>lombok</artifactId>
    <optional>true</optional>
    <!-- Version kommt vom Spring Boot Parent -->
</dependency>

<!-- Beim Maven Compiler Plugin: Lombok als Annotation Processor angeben -->
<plugin>
    <groupId>org.apache.maven.plugins</groupId>
    <artifactId>maven-compiler-plugin</artifactId>
    <configuration>
        <annotationProcessorPaths>
            <path>
                <groupId>org.projectlombok</groupId>
                <artifactId>lombok</artifactId>
                <version>${lombok.version}</version>
            </path>
        </annotationProcessorPaths>
    </configuration>
</plugin>
```

**Lösung 4: Projekt neu bauen**
```bash
mvn clean compile
# Falls im Terminal fehlerfrei: Problem liegt bei IntelliJ, nicht Maven
# In IntelliJ: File → Invalidate Caches / Restart
```

---

## 3. Spring Boot Probleme

### 3.1 Port already in use

**Fehlerbild:**
```
***************************
APPLICATION FAILED TO START
***************************
Description:
Web server failed to start. Port 8080 was already in use.
Action:
Identify and stop the process that's listening on port 8080 or configure this application to listen on another port.
```

**Lösung 1: Prozess auf Port 8080 finden und beenden**
```bash
# Windows: Wer benutzt Port 8080?
netstat -ano | findstr :8080
# Ausgabe: TCP  0.0.0.0:8080  0.0.0.0:0  LISTENING  12345
#                                                     ^PID

# Prozess beenden
taskkill /PID 12345 /F

# In PowerShell:
Stop-Process -Id (Get-NetTCPConnection -LocalPort 8080).OwningProcess -Force
```

**Lösung 2: Anderen Port verwenden**
```bash
# Beim Start angeben:
mvn spring-boot:run -Dspring-boot.run.arguments=--server.port=8081

# Oder in application-local.yml:
echo "server.port=8081" >> src/main/resources/application-local.yml
```

**Lösung 3: Vergessene Instanz in IntelliJ stoppen**
- In IntelliJ: Unteres Panel → "Run" oder "Services" Tab
- Alte laufende Spring Boot Instanz suchen und mit rotem Stopp-Button beenden

---

### 3.2 Application Context failed to load

**Fehlerbild:**
```
APPLICATION FAILED TO START
Description:
Failed to configure a DataSource: 'url' attribute is not specified and
no embedded datasource could be configured.
```

**Häufige Ursachen:**

**Ursache 1: Datenbankverbindung fehlt**
```yaml
# In application.yml fehlt Datenbankkonfiguration
# Für lokale Entwicklung: H2 In-Memory verwenden
spring:
  datasource:
    url: jdbc:h2:mem:testdb
    driver-class-name: org.h2.Driver
    username: sa
    password:
  h2:
    console:
      enabled: true
  jpa:
    hibernate:
      ddl-auto: create-drop
```

**Ursache 2: Fehlende Konfigurationswerte**
```
Caused by: java.lang.IllegalStateException:
  @Value annotation on field 'apiKey' requires non-null value, but got null
```
→ Eine `@Value`-Annotation referenziert eine Property, die nicht in `application.yml` gesetzt ist. Property hinzufügen oder `defaultValue` angeben:
```java
@Value("${external.api.key:fallback-key}")
private String apiKey;
```

**Ursache 3: Zirkuläre Abhängigkeiten**
```
The dependencies of some of the beans in the application context form a cycle:
orderService → paymentService → orderService
```
→ Service A hängt von Service B ab, B von A. Lösungen:
- Refactoring: gemeinsame Logik in Service C auslagern
- `@Lazy` Annotation auf einer der Abhängigkeiten
- Architektur überdenken (oft ist das ein Hinweis auf zu viele Verantwortlichkeiten)

**Ursache 4: Mehrere Bean-Kandidaten**
```
NoUniqueBeanDefinitionException: expected single matching bean but found 2:
  paymentGatewayMock, paymentGatewayImpl
```
→ Zwei Beans implementieren das gleiche Interface. Lösung:
```java
// Option A: @Primary auf dem gewünschten Bean
@Primary
@Service
public class PaymentGatewayImpl implements PaymentGateway { ... }

// Option B: @Qualifier beim Injizieren
@Autowired
@Qualifier("paymentGatewayImpl")
private PaymentGateway paymentGateway;
```

---

### 3.3 CORS-Fehler im Browser

**Fehlerbild (Browser-Konsole):**
```
Access to XMLHttpRequest at 'http://localhost:8080/api/orders'
from origin 'http://localhost:4200' has been blocked by CORS policy:
No 'Access-Control-Allow-Origin' header is present on the targeted resource.
```

**Lösung 1: Globale CORS-Konfiguration in Spring (für lokale Entwicklung)**
```java
@Configuration
public class WebConfig implements WebMvcConfigurer {

    @Override
    public void addCorsMappings(CorsRegistry registry) {
        registry.addMapping("/api/**")
                .allowedOrigins(
                    "http://localhost:4200",    // Angular Dev Server
                    "http://localhost:3000"     // andere lokale Tools
                )
                .allowedMethods("GET", "POST", "PUT", "DELETE", "OPTIONS")
                .allowedHeaders("*")
                .allowCredentials(true)
                .maxAge(3600);
    }
}
```

**Lösung 2: @CrossOrigin auf dem Controller (für einfache Fälle)**
```java
@RestController
@RequestMapping("/api/orders")
@CrossOrigin(origins = "http://localhost:4200")
public class OrderController { ... }
```

**Lösung 3: Angular Proxy (empfohlen für Produktion simulieren)**
```json
// proxy.conf.json im Angular-Projekt
{
  "/api": {
    "target": "http://localhost:8080",
    "secure": false,
    "changeOrigin": true
  }
}
```
```bash
# Angular mit Proxy starten
ng serve --proxy-config proxy.conf.json
```

> **Wichtig:** CORS-Konfigurationen mit `allowedOrigins("*")` **nie in Produktion** verwenden! Immer spezifische Origins angeben.

---

## 4. Git Probleme

### 4.1 SSL Certificate Fehler beim Clone

**Fehlerbild:**
```
fatal: unable to access 'https://github.allianz-tech.de/...':
SSL certificate problem: unable to get local issuer certificate
```

**Ursache:** Allianz Tech verwendet ein eigenes SSL-Zertifikat (CA), das nicht im Standard-Truststore enthalten ist.

**Lösung 1 (empfohlen): Unternehmens-CA zu Git hinzufügen**
```bash
# Zertifikat vom IT-Helpdesk oder Confluence holen: allianz-tech-ca.crt

# Zertifikat für diesen Repository hinzufügen
git config --global http.sslCAInfo /c/tools/certs/allianz-tech-ca.crt

# Prüfen
git config --global http.sslCAInfo
```

**Lösung 2: SSH statt HTTPS verwenden (besser langfristig)**
```bash
# SSH einrichten (wie in dev-environment.md beschrieben)
# Dann SSH-URLs verwenden:
git clone git@github.allianz-tech.de:team/repository.git
# statt:
git clone https://github.allianz-tech.de/team/repository.git
```

**Lösung 3 (NIEMALS in Produktion): SSL-Prüfung deaktivieren**
```bash
# NUR als letzter Ausweg für lokale Tests – niemals dauerhaft setzen!
git config --global http.sslVerify false
# Sicherheitsrisiko! Deaktiviere diese Option nach dem Test wieder:
git config --global http.sslVerify true
```

---

### 4.2 Merge Conflicts

Siehe ausführliche Anleitung in `git-workflow.md`, Abschnitt "Konflikte lösen".

**Schnell-Referenz:**
```bash
# Status prüfen – welche Dateien haben Konflikte?
git status

# Konflikt in einer Datei anschauen
git diff

# Nach manuellem Lösen: Datei stagen
git add <datei>

# Merge abschliessen
git commit

# Merge ganz abbrechen (zurück zum Zustand vor dem Merge)
git merge --abort
```

---

### 4.3 Accidentally committed to wrong branch

Vollständige Anleitung in `git-workflow.md`, Abschnitt 5.

**Kurzversion:**
```bash
# Commit wurde noch NICHT gepusht:
git checkout -b feature/richtiger-branch    # neuen Branch erstellen
git checkout falscher-branch                 # zurück zum falschen Branch
git reset --soft HEAD~1                      # Commit entfernen (Code bleibt)

# Commit wurde gepusht: Sofort Ausbilder informieren!
```

---

### 4.4 "Your branch has diverged"

**Fehlerbild:**
```
Your branch and 'origin/feature/PAY-123' have diverged,
and have 2 and 1 different commits each, respectively.
```

**Ursache:** Lokaler Branch und Remote-Branch haben unterschiedliche Commit-Historien. Passiert z.B. nach einem `git commit --amend` auf einem bereits gepushten Commit.

**Lösung:**
```bash
# Option 1: Remote-Version übernehmen (eigene Änderungen verwerfen)
git fetch origin
git reset --hard origin/feature/PAY-123
# VORSICHT: Lokale Commits gehen verloren!

# Option 2: Beide zusammenführen (empfohlen, wenn eigene Commits wertvoll)
git fetch origin
git rebase origin/feature/PAY-123
# Konflikte lösen, dann:
git push --force-with-lease origin feature/PAY-123
# --force-with-lease ist sicherer als --force: Schlägt fehl, wenn jemand anderes gepusht hat
```

---

### 4.5 Datei aus Git-Tracking entfernen (aber lokal behalten)

```bash
# Datei ist bereits committed und soll nicht mehr getrackt werden
# (z.B. .idea/ oder target/ wurde versehentlich committed)

# Aus Git-Tracking entfernen, aber lokal behalten
git rm --cached .idea/workspace.xml
git rm --cached -r target/

# In .gitignore hinzufügen
echo ".idea/workspace.xml" >> .gitignore
echo "target/" >> .gitignore

# Commit
git add .gitignore
git commit -m "chore: remove IDE files and target from git tracking"
```

---

## 5. Kubernetes Probleme

### 5.1 Pod im CrashLoopBackOff

**Fehlerbild:**
```bash
kubectl get pods -n mein-namespace
# NAME                          READY   STATUS             RESTARTS   AGE
# payment-service-abc123-xyz    0/1     CrashLoopBackOff   5          3m
```

**Diagnose:**
```bash
# Logs des letzten Crash anschauen
kubectl logs payment-service-abc123-xyz -n mein-namespace

# Logs des vorherigen (gecrashen) Containers
kubectl logs payment-service-abc123-xyz -n mein-namespace --previous

# Detaillierte Pod-Informationen (Events anschauen!)
kubectl describe pod payment-service-abc123-xyz -n mein-namespace
# Am Ende der Ausgabe: "Events:" – hier steht meist der echte Fehler
```

**Häufige Ursachen:**

**Ursache 1: Anwendung startet nicht (Fehler im Application Context)**
```bash
# Logs zeigen Spring Boot Fehler
# Lösung: Fehler in application.yml oder fehlende Secrets prüfen

# ConfigMap prüfen
kubectl get configmap -n mein-namespace
kubectl describe configmap payment-config -n mein-namespace

# Secrets prüfen (Werte sind base64-kodiert)
kubectl get secret -n mein-namespace
kubectl describe secret payment-secrets -n mein-namespace
```

**Ursache 2: Liveness Probe schlägt fehl**
```yaml
# In der Pod-Definition prüfen:
# Liveness Probe ist zu aggressiv konfiguriert
# Beispiel: initialDelaySeconds zu niedrig für Spring Boot Start
livenessProbe:
  httpGet:
    path: /actuator/health
    port: 8080
  initialDelaySeconds: 90   # Erhöhen, Spring Boot braucht oft 30-60s
  periodSeconds: 10
  failureThreshold: 3
```

**Ursache 3: OOMKilled (zu wenig Arbeitsspeicher)**
```bash
kubectl describe pod payment-service-abc123-xyz -n mein-namespace | grep -A5 "OOMKilled\|Last State"
# Falls OOMKilled: Memory Limit erhöhen
```

---

### 5.2 ImagePullBackOff

**Fehlerbild:**
```bash
kubectl get pods -n mein-namespace
# NAME                          READY   STATUS             RESTARTS
# payment-service-abc123-xyz    0/1     ImagePullBackOff   0
```

**Diagnose:**
```bash
kubectl describe pod payment-service-abc123-xyz -n mein-namespace
# Events:
#   Warning  Failed  2m  kubelet  Failed to pull image "artifactory.allianz-tech.de/payment-service:1.2.3":
#            rpc error: code = Unknown desc = failed to pull and unpack image ...: access denied
```

**Häufige Ursachen:**

**Ursache 1: Image existiert nicht (falscher Tag)**
```bash
# Image-Tag prüfen
kubectl get deployment payment-service -n mein-namespace -o yaml | grep image:

# In Artifactory prüfen, ob der Tag existiert:
# https://artifactory.allianz-tech.de → Docker-Repository → payment-service → Tags
```

**Ursache 2: Fehlendes ImagePullSecret**
```bash
# Prüfen ob das Pull-Secret im Namespace existiert
kubectl get secret regcred -n mein-namespace

# Falls nicht: Secret erstellen
kubectl create secret docker-registry regcred \
  --docker-server=artifactory.allianz-tech.de \
  --docker-username=dein.benutzername \
  --docker-password=dein-artifactory-api-key \
  --docker-email=vorname.nachname@allianz-tech.de \
  -n mein-namespace

# Deployment muss das Secret referenzieren
kubectl get deployment payment-service -n mein-namespace -o yaml | grep imagePullSecrets
```

**Ursache 3: Image wurde nach dem letzten Build nicht gepusht**
```bash
# Jenkins-Pipeline prüfen: War der "Docker Push"-Schritt erfolgreich?
# Jenkins → Job → Letzter Build → Console Output → "Pushing image..."
```

---

### 5.3 Service nicht erreichbar

**Fehlerbild:** Anwendung läuft (Pod ist `Running`), aber HTTP-Anfragen scheitern.

```bash
# Schritt 1: Pods prüfen – laufen sie wirklich?
kubectl get pods -n mein-namespace
# Alle Pods sollten READY 1/1 und STATUS Running sein

# Schritt 2: Service prüfen
kubectl get service -n mein-namespace
kubectl describe service payment-service -n mein-namespace
# Prüfe: Stimmt der Port? Stimmen die Selectors?

# Schritt 3: Endpoints prüfen (verknüpft Service mit Pods)
kubectl get endpoints payment-service -n mein-namespace
# Falls leer: Selector im Service passt nicht zu Pod-Labels

# Schritt 4: Pod-Labels prüfen
kubectl get pod payment-service-abc123-xyz -n mein-namespace --show-labels
# Labels müssen zum Service-Selector passen

# Schritt 5: Direkt in den Pod verbinden (umgeht Service)
kubectl exec -it payment-service-abc123-xyz -n mein-namespace -- /bin/sh
# Dann: curl http://localhost:8080/actuator/health

# Schritt 6: Port-Forwarding für lokalen Zugriff
kubectl port-forward pod/payment-service-abc123-xyz 8080:8080 -n mein-namespace
# Dann: http://localhost:8080 im Browser öffnen
```

---

### 5.4 Allgemeine Kubernetes-Debugging-Befehle

```bash
# Alle Ressourcen in einem Namespace anzeigen
kubectl get all -n mein-namespace

# Pod-Logs in Echtzeit verfolgen
kubectl logs -f payment-service-abc123-xyz -n mein-namespace

# Alle Events im Namespace (chronologisch)
kubectl get events -n mein-namespace --sort-by='.lastTimestamp'

# In einen laufenden Pod einloggen
kubectl exec -it payment-service-abc123-xyz -n mein-namespace -- /bin/bash

# Konfiguration eines Deployments anzeigen
kubectl get deployment payment-service -n mein-namespace -o yaml

# Deployment neu starten (erzwingt neues Image-Pull)
kubectl rollout restart deployment/payment-service -n mein-namespace

# Rollback auf vorherige Version
kubectl rollout undo deployment/payment-service -n mein-namespace

# Rollout-Status verfolgen
kubectl rollout status deployment/payment-service -n mein-namespace
```

---

## 6. Jenkins Probleme

### 6.1 Stage schlägt fehl

**Fehlerbild:** Jenkins-Build wird rot, eine Stage schlägt fehl.

**Diagnose:**
```
# Klicke auf den fehlgeschlagenen Build
# Klicke auf die fehlgeschlagene Stage
# Klicke auf "Console Output" für die volle Ausgabe
# Suche nach "ERROR", "FAILED", "Exception"
```

**Häufige Ursachen:**

**Ursache 1: Maven-Tests schlagen fehl**
```
[ERROR] BUILD FAILURE
[ERROR] Tests run: 15, Failures: 1
```
→ Tests lokal reproduzieren und lösen (siehe Abschnitt 1.2).

**Ursache 2: SonarQube Quality Gate fehlgeschlagen**
```
ERROR: QUALITY GATE STATUS: FAILED
ERROR: Line Coverage: 42.5% - required 80%
```
→ Test-Coverage erhöhen. Welche Klassen fehlen? In SonarQube-Report nachschauen.

**Ursache 3: Docker Build schlägt fehl**
```
ERROR [build 5/6] RUN mvn clean package -DskipTests
#8 ERROR: Process exited with code 1
```
→ Das Dockerfile hat einen Fehler. Lokal mit `docker build .` testen und debuggen.

**Ursache 4: Kubernetes-Deployment schlägt fehl**
```
Error from server (Forbidden): deployments.apps "payment-service" is forbidden:
```
→ Jenkins hat nicht die nötigen RBAC-Berechtigungen. Ausbilder informieren.

---

### 6.2 Credential-Probleme in Jenkins

**Fehlerbild:**
```
ERROR: Unable to authenticate to GitHub Enterprise
  Authentication required but no credentials provided
```

```
ERROR: Failed to push to artifactory.allianz-tech.de
  401 Unauthorized
```

**Diagnose:**
```
# Im Jenkins Console Output: Welcher Credential-ID wird verwendet?
# Meist steht da: "using credentials allianz-tech-github-token"

# In Jenkins: Manage Jenkins → Credentials → prüfen ob die ID existiert
```

**Lösung:**

1. Navigiere zu Jenkins → **Manage Jenkins → Credentials → System → Global credentials**
2. Suche nach der Credential-ID, die im Jenkinsfile referenziert wird:
   ```groovy
   // Im Jenkinsfile:
   withCredentials([usernamePassword(credentialsId: 'artifactory-deploy', ...)]) {
   ```
3. Prüfe, ob die Credential existiert und noch gültig ist
4. Falls abgelaufen: Neues Token/Passwort generieren und Credential aktualisieren

**Wichtig:** Du kannst Credentials in Jenkins in der Regel nicht selbst anlegen oder ändern. Informiere deinen Ausbilder oder den Jenkins-Administrator.

---

### 6.3 Jenkinsfile-Syntax-Fehler

**Fehlerbild:**
```
org.codehaus.groovy.control.MultipleCompilationErrorsException:
startup failed: WorkflowScript: 14: unexpected token: } @ line 14, column 5.
```

**Diagnose:**
1. Fehlerzeilenummer im Jenkinsfile prüfen (hier Zeile 14)
2. Syntax online validieren: Jenkins → "Replay" → im Groovy-Editor prüfen

**Häufige Syntax-Fehler:**
```groovy
// FALSCH: Kein Semikolon nötig in Groovy
stage('Build') {
    steps {
        sh 'mvn clean package';  // ← Semikolon entfernen
    }
}

// FALSCH: Fehlendes Komma bei mehreren Parametern
environment {
    DOCKER_IMAGE = 'payment-service'
    DOCKER_TAG = '1.0.0'    // ← bei Pipeline-Blöcken kein Komma nötig
}

// RICHTIG: Jenkinsfile-Grundstruktur
pipeline {
    agent any
    environment {
        DOCKER_IMAGE = 'payment-service'
        DOCKER_TAG = '1.0.0'
    }
    stages {
        stage('Build') {
            steps {
                sh 'mvn clean package -DskipTests'
            }
        }
        stage('Test') {
            steps {
                sh 'mvn test'
            }
            post {
                always {
                    junit 'target/surefire-reports/*.xml'
                }
            }
        }
    }
}
```

---

## Allgemeine Debugging-Strategie

Wenn keiner der obigen Lösungsvorschläge hilft, gehe systematisch vor:

1. **Fehlermeldung vollständig lesen** – nicht nur die letzte Zeile, die Ursache steht oft in der Mitte
2. **"Caused by:" suchen** – das ist meist die eigentliche Ursache
3. **Fehlermeldung googeln** – oft gibt es Stack Overflow-Lösungen
4. **Minimales Reproduzierbeispiel erstellen** – reduziere das Problem auf das Wesentliche
5. **Vor 5 Minuten funktionierte es noch?** – Was hast du geändert? `git diff` anschauen
6. **Kollegen fragen** – erkläre das Problem laut (Rubber Duck Debugging funktioniert!)
7. **Ausbilder fragen** – mit vollständiger Fehlermeldung und Beschreibung was du bereits versucht hast

> **Merke:** Das Lösen von Problemen ist kein Zeichen von Inkompetenz – es ist ein zentraler Teil des Entwickler-Alltags. Jeder kämpft regelmässig mit unklaren Fehlermeldungen.
