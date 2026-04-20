# P06 – Full-Stack: Angular Frontend für die Bibliothek

## Projektübersicht

In diesem Projekt baust du ein vollständiges Angular-Frontend für die Bibliotheks-REST-API aus P03. Du lernst, wie moderne Single-Page-Applications (SPAs) aufgebaut sind und wie Frontend und Backend miteinander kommunizieren. Am Ende dieses Projekts hast du eine vollständige Full-Stack-Applikation, die du auf Kubernetes deployen kannst.

**Voraussetzungen:** P03 (Spring Boot API), P04 (CI/CD), P05 (Kubernetes) sollten abgeschlossen oder parallel in Bearbeitung sein.

**Zeitaufwand:** 4–5 Wochen

---

## Lernziele

Nach Abschluss dieses Projekts kannst du:

### TypeScript
- [ ] Den Unterschied zwischen TypeScript und JavaScript erklären
- [ ] Grundlegende TypeScript-Typen verwenden (string, number, boolean, Array, interface)
- [ ] Interfaces und Typen definieren und nutzen
- [ ] Optionale Properties und Union Types verwenden
- [ ] Enums und Generics in einfachen Fällen einsetzen

### Angular Grundlagen
- [ ] Die Angular-Architektur beschreiben (Modules, Components, Services, Router)
- [ ] Komponenten erstellen und die Lifecycle-Hooks erklären (ngOnInit, ngOnDestroy)
- [ ] Template-Syntax anwenden (Interpolation, Property Binding, Event Binding, ngIf, ngFor)
- [ ] Input/Output-Dekoratoren für Komponenten-Kommunikation nutzen
- [ ] Den Angular-Router für Navigation einsetzen

### Services und HTTP
- [ ] Services erstellen und per Dependency Injection nutzen
- [ ] Den HttpClient für REST-API-Aufrufe konfigurieren und verwenden
- [ ] HTTP-Anfragen (GET, POST, PUT, DELETE) ausführen
- [ ] Fehlerbehandlung mit catchError implementieren
- [ ] RxJS-Basics verstehen: Observables, Subscriptions, map, catchError, finalize

### Angular Material und Forms
- [ ] Angular Material installieren und ein Theme einrichten
- [ ] Material-Komponenten verwenden (MatTable, MatCard, MatDialog, MatSnackBar, MatInput)
- [ ] Reactive Forms erstellen und validieren
- [ ] Formulare mit Backend verbinden

### CORS und Deployment
- [ ] Erklären, was CORS ist und warum es existiert
- [ ] API-URLs umgebungsabhängig konfigurieren
- [ ] Das Angular-Projekt für Produktion bauen und in einen Container verpacken

---

## Funktionale Anforderungen

### Muss (Pflicht)

| # | Funktionalität | Beschreibung |
|---|---|---|
| F01 | Bücherliste | Alle Bücher anzeigen, paginiert, mit Suchfeld |
| F02 | Buch-Suche | Suche nach Titel, Autor, ISBN in Echtzeit |
| F03 | Buch-Filterung | Filter nach Verfügbarkeit (verfügbar / ausgeliehen) |
| F04 | Buchdetailseite | Detailansicht mit allen Buchinfos und Ausleihhistorie |
| F05 | Ausleihe | Buch ausleihen via UI |
| F06 | Rückgabe | Ausgeliehenes Buch zurückgeben |
| F07 | Responsive Design | Funktioniert auf Desktop und Mobile (Angular Material) |
| F08 | Fehlerbehandlung | Fehlermeldungen bei API-Fehlern (z. B. Buch nicht verfügbar) |

### Kann (Optional / Bonus)

| # | Funktionalität | Beschreibung |
|---|---|---|
| B01 | Login-Konzept | Einfaches Login-Formular (ohne echte Auth-Integration) |
| B02 | Dunkelmodus | Theme-Toggle zwischen Hell und Dunkel |
| B03 | Buch hinzufügen | Formular zum Anlegen neuer Bücher (Admin-Funktion) |
| B04 | Ausleihhistorie | Übersicht aller eigenen Ausleihen |

---

## Projektstruktur

```
bibliothek-frontend/
├── src/
│   ├── app/
│   │   ├── core/                        # Singleton-Services, Guards, Interceptors
│   │   │   ├── services/
│   │   │   │   ├── buch.service.ts      # HTTP-Kommunikation mit der API
│   │   │   │   └── ausleihe.service.ts
│   │   │   ├── interceptors/
│   │   │   │   └── error.interceptor.ts # Globale Fehlerbehandlung
│   │   │   └── models/
│   │   │       ├── buch.model.ts        # TypeScript-Interfaces
│   │   │       └── ausleihe.model.ts
│   │   │
│   │   ├── features/                    # Feature-Module (lazy loaded)
│   │   │   ├── buecher/
│   │   │   │   ├── buecher.module.ts
│   │   │   │   ├── buecher-liste/       # Komponente: Liste aller Bücher
│   │   │   │   │   ├── buecher-liste.component.ts
│   │   │   │   │   ├── buecher-liste.component.html
│   │   │   │   │   └── buecher-liste.component.scss
│   │   │   │   ├── buch-detail/         # Komponente: Buchdetailseite
│   │   │   │   └── buch-karte/          # Wiederverwendbare Buchkarte
│   │   │   │
│   │   │   └── ausleihe/
│   │   │       ├── ausleihe.module.ts
│   │   │       ├── ausleihe-dialog/     # Ausleihe-Dialog (Modal)
│   │   │       └── meine-ausleihen/     # Meine aktuellen Ausleihen
│   │   │
│   │   ├── shared/                      # Gemeinsam genutzte Komponenten
│   │   │   ├── components/
│   │   │   │   ├── header/
│   │   │   │   ├── footer/
│   │   │   │   ├── loading-spinner/
│   │   │   │   └── bestaetigung-dialog/ # Generischer Bestätigungs-Dialog
│   │   │   └── shared.module.ts
│   │   │
│   │   ├── app-routing.module.ts
│   │   ├── app.component.ts
│   │   └── app.module.ts
│   │
│   ├── environments/
│   │   ├── environment.ts               # Lokale Entwicklung
│   │   └── environment.prod.ts          # Produktion
│   │
│   └── assets/
│       └── i18n/                        # (Optional) Übersetzungen
│
├── Dockerfile
├── nginx.conf
├── angular.json
├── package.json
└── tsconfig.json
```

---

## Aufgabe 1: Projekt aufsetzen

### Angular CLI installieren und Projekt erstellen

```bash
# Node.js Version prüfen (min. 18 empfohlen)
node --version

# Angular CLI global installieren
npm install -g @angular/cli@17

# Neues Projekt erstellen
ng new bibliothek-frontend \
  --routing=true \
  --style=scss \
  --standalone=false

cd bibliothek-frontend

# Angular Material hinzufügen
ng add @angular/material
# Beim Setup: Theme "Indigo/Pink" wählen, Typography: Ja, Animations: Ja

# Starten
ng serve
```

### Module-Struktur anlegen

```bash
# Core Module
ng generate module core

# Feature Module
ng generate module features/buecher --routing
ng generate module features/ausleihe --routing

# Shared Module
ng generate module shared
```

### Aufgaben

1. Erstelle das Angular-Projekt mit den Befehlen oben.
2. Öffne `http://localhost:4200` und prüfe, dass die Standard-Seite angezeigt wird.
3. Erkunde die Projektstruktur: Was befindet sich in `app.module.ts`? Was ist `app-routing.module.ts`?
4. Ändere den Titel auf der Startseite und prüfe, ob Hot-Reload funktioniert.

---

## Aufgabe 2: TypeScript-Modelle und Interfaces

### Warum Interfaces?

TypeScript-Interfaces definieren die Form deiner Daten. Das Backend gibt JSON zurück – das Interface stellt sicher, dass dein Frontend die Daten korrekt verarbeitet und der TypeScript-Compiler Fehler früh erkennt.

### core/models/buch.model.ts

```typescript
// Spiegelt die Buch-Entität aus dem Backend wider
export interface Buch {
  id: number;
  isbn: string;
  titel: string;
  autor: string;
  erscheinungsjahr: number;
  verfuegbar: boolean;
  beschreibung?: string;          // Optional: nicht immer vorhanden
  coverBildUrl?: string;
}

// Für die Suche/Filterung – nur ein Teil der Felder
export interface BuchSuchkriterien {
  suchbegriff?: string;
  nurVerfuegbar?: boolean;
  seite?: number;
  seitengroesse?: number;
}

// Paginiertes Ergebnis vom Backend
export interface SeiteErgebnis<T> {
  inhalt: T[];
  gesamtAnzahl: number;
  aktuelleSeite: number;
  gesamtSeiten: number;
}

// Für neue Bücher (ohne id, die vergibt das Backend)
export type NeuesBuch = Omit<Buch, 'id' | 'verfuegbar'>;
```

### core/models/ausleihe.model.ts

```typescript
import { Buch } from './buch.model';

export interface Ausleihe {
  id: number;
  buch: Buch;
  ausleihdatum: string;       // ISO-8601 Datum als String
  faelligkeitsdatum: string;
  rueckgabedatum?: string;    // null solange ausgeliehen
  nutzerId: number;
}

export interface AusleihAnfrage {
  buchId: number;
  nutzerId: number;
}

// Hilfsfunktion: Ist die Ausleihe überfällig?
export function istUeberfaellig(ausleihe: Ausleihe): boolean {
  if (ausleihe.rueckgabedatum) return false;
  return new Date(ausleihe.faelligkeitsdatum) < new Date();
}
```

### Aufgaben

1. Erstelle die Modell-Dateien unter `src/app/core/models/`.
2. Öffne die Spring Boot API (aus P03) und vergleiche die JSON-Response mit deinen Interfaces. Stimmen die Feldnamen überein?
3. Erkläre in deinen Worten: Was ist der Vorteil von `Omit<Buch, 'id' | 'verfuegbar'>` gegenüber einem komplett neuen Interface?
4. **Lernfrage:** Was ist der Unterschied zwischen `interface` und `type` in TypeScript?

---

## Aufgabe 3: HTTP-Service erstellen

### core/services/buch.service.ts

```typescript
import { Injectable } from '@angular/core';
import { HttpClient, HttpParams, HttpErrorResponse } from '@angular/common/http';
import { Observable, throwError } from 'rxjs';
import { catchError, map } from 'rxjs/operators';
import { environment } from '../../../environments/environment';
import { Buch, BuchSuchkriterien, SeiteErgebnis, NeuesBuch } from '../models/buch.model';

@Injectable({
  providedIn: 'root'   // Singleton – nur eine Instanz in der gesamten App
})
export class BuchService {

  // API-URL kommt aus environment.ts (unterschiedlich für dev/prod)
  private readonly apiUrl = `${environment.apiUrl}/api/buecher`;

  // HttpClient wird von Angular per Dependency Injection bereitgestellt
  constructor(private http: HttpClient) {}

  // Alle Bücher laden (mit optionaler Suche/Paginierung)
  getAlleBuecher(kriterien?: BuchSuchkriterien): Observable<SeiteErgebnis<Buch>> {
    let params = new HttpParams();

    if (kriterien?.suchbegriff) {
      params = params.set('q', kriterien.suchbegriff);
    }
    if (kriterien?.nurVerfuegbar !== undefined) {
      params = params.set('verfuegbar', String(kriterien.nurVerfuegbar));
    }
    if (kriterien?.seite !== undefined) {
      params = params.set('page', String(kriterien.seite));
    }
    params = params.set('size', String(kriterien?.seitengroesse ?? 20));

    return this.http.get<SeiteErgebnis<Buch>>(this.apiUrl, { params })
      .pipe(
        catchError(this.handleError)
      );
  }

  // Einzelnes Buch per ID laden
  getBuchById(id: number): Observable<Buch> {
    return this.http.get<Buch>(`${this.apiUrl}/${id}`)
      .pipe(
        catchError(this.handleError)
      );
  }

  // Neues Buch anlegen
  buchAnlegen(buch: NeuesBuch): Observable<Buch> {
    return this.http.post<Buch>(this.apiUrl, buch)
      .pipe(
        catchError(this.handleError)
      );
  }

  // Buch aktualisieren
  buchAktualisieren(id: number, buch: Partial<Buch>): Observable<Buch> {
    return this.http.put<Buch>(`${this.apiUrl}/${id}`, buch)
      .pipe(
        catchError(this.handleError)
      );
  }

  // Zentrale Fehlerbehandlung
  private handleError(error: HttpErrorResponse): Observable<never> {
    let fehlermeldung = 'Ein unbekannter Fehler ist aufgetreten.';

    if (error.error instanceof ErrorEvent) {
      // Client-seitiger Fehler (z. B. kein Internet)
      fehlermeldung = `Netzwerkfehler: ${error.error.message}`;
    } else {
      // Server-seitiger Fehler
      switch (error.status) {
        case 400:
          fehlermeldung = 'Ungültige Eingabe. Bitte prüfe die Formulardaten.';
          break;
        case 404:
          fehlermeldung = 'Das angeforderte Buch wurde nicht gefunden.';
          break;
        case 409:
          fehlermeldung = 'Das Buch ist derzeit nicht verfügbar.';
          break;
        case 500:
          fehlermeldung = 'Serverfehler. Bitte versuche es später erneut.';
          break;
        default:
          fehlermeldung = `Fehler ${error.status}: ${error.message}`;
      }
    }

    // Fehler als Observable zurückwerfen, damit der Subscriber reagieren kann
    return throwError(() => new Error(fehlermeldung));
  }
}
```

### environments/environment.ts (lokale Entwicklung)

```typescript
export const environment = {
  production: false,
  apiUrl: 'http://localhost:8080'
};
```

### environments/environment.prod.ts (Produktion)

```typescript
export const environment = {
  production: true,
  // In Produktion: URL des Kubernetes Ingress
  apiUrl: 'https://bibliothek.dev.azch.allianz'
};
```

### Aufgaben

1. Erstelle `buch.service.ts` und `ausleihe.service.ts`.
2. Erstelle beide `environment`-Dateien.
3. Registriere den `HttpClientModule` in `app.module.ts`.
4. **Lernfrage:** Was ist ein Observable und wie unterscheidet es sich von einem Promise?
5. **Lernfrage:** Warum wird `catchError` im Service und nicht in der Komponente platziert?

---

## Aufgabe 4: Bücherliste-Komponente

### features/buecher/buecher-liste/buecher-liste.component.ts

```typescript
import { Component, OnInit, OnDestroy } from '@angular/core';
import { FormControl } from '@angular/forms';
import { Subject } from 'rxjs';
import {
  debounceTime,
  distinctUntilChanged,
  takeUntil,
  switchMap,
  startWith
} from 'rxjs/operators';
import { BuchService } from '../../../core/services/buch.service';
import { Buch, SeiteErgebnis } from '../../../core/models/buch.model';
import { MatSnackBar } from '@angular/material/snack-bar';

@Component({
  selector: 'app-buecher-liste',
  templateUrl: './buecher-liste.component.html',
  styleUrls: ['./buecher-liste.component.scss']
})
export class BuecherListeComponent implements OnInit, OnDestroy {

  buecher: Buch[] = [];
  gesamtAnzahl = 0;
  isLaden = false;

  suchfeld = new FormControl('');
  nurVerfuegbar = new FormControl(false);

  aktuelleSeite = 0;
  seitengroesse = 12;

  // Subject zum sauberen Beenden von Subscriptions (Memory Leak verhindern)
  private zerstoert$ = new Subject<void>();

  constructor(
    private buchService: BuchService,
    private snackBar: MatSnackBar
  ) {}

  ngOnInit(): void {
    // Suchfeld mit Debounce – erst nach 300ms Pause wird die Suche ausgelöst
    this.suchfeld.valueChanges.pipe(
      startWith(''),
      debounceTime(300),
      distinctUntilChanged(),
      takeUntil(this.zerstoert$)
    ).subscribe(() => {
      this.aktuelleSeite = 0;
      this.buecherLaden();
    });

    // Filter-Checkbox
    this.nurVerfuegbar.valueChanges.pipe(
      takeUntil(this.zerstoert$)
    ).subscribe(() => {
      this.aktuelleSeite = 0;
      this.buecherLaden();
    });
  }

  buecherLaden(): void {
    this.isLaden = true;

    this.buchService.getAlleBuecher({
      suchbegriff: this.suchfeld.value ?? '',
      nurVerfuegbar: this.nurVerfuegbar.value ?? false,
      seite: this.aktuelleSeite,
      seitengroesse: this.seitengroesse
    }).pipe(
      takeUntil(this.zerstoert$)
    ).subscribe({
      next: (ergebnis: SeiteErgebnis<Buch>) => {
        this.buecher = ergebnis.inhalt;
        this.gesamtAnzahl = ergebnis.gesamtAnzahl;
        this.isLaden = false;
      },
      error: (fehler: Error) => {
        this.snackBar.open(fehler.message, 'Schliessen', { duration: 5000 });
        this.isLaden = false;
      }
    });
  }

  seiteWechseln(event: { pageIndex: number; pageSize: number }): void {
    this.aktuelleSeite = event.pageIndex;
    this.seitengroesse = event.pageSize;
    this.buecherLaden();
  }

  // Wird beim Zerstören der Komponente aufgerufen
  ngOnDestroy(): void {
    this.zerstoert$.next();
    this.zerstoert$.complete();
  }
}
```

### features/buecher/buecher-liste/buecher-liste.component.html

```html
<div class="buecher-container">

  <!-- Suchleiste -->
  <mat-card class="suche-karte">
    <mat-card-content>
      <div class="suche-zeile">
        <mat-form-field appearance="outline" class="suche-feld">
          <mat-label>Bücher suchen</mat-label>
          <input matInput [formControl]="suchfeld"
                 placeholder="Titel, Autor oder ISBN...">
          <mat-icon matSuffix>search</mat-icon>
        </mat-form-field>

        <mat-checkbox [formControl]="nurVerfuegbar" color="primary">
          Nur verfügbare Bücher
        </mat-checkbox>
      </div>
    </mat-card-content>
  </mat-card>

  <!-- Ladeanzeige -->
  <div *ngIf="isLaden" class="laden-container">
    <mat-spinner diameter="50"></mat-spinner>
    <p>Bücher werden geladen...</p>
  </div>

  <!-- Keine Ergebnisse -->
  <div *ngIf="!isLaden && buecher.length === 0" class="keine-ergebnisse">
    <mat-icon>menu_book</mat-icon>
    <p>Keine Bücher gefunden.</p>
  </div>

  <!-- Bücherliste -->
  <div *ngIf="!isLaden && buecher.length > 0" class="buecher-gitter">
    <app-buch-karte
      *ngFor="let buch of buecher"
      [buch]="buch"
      (ausgeliehen)="buecherLaden()">
    </app-buch-karte>
  </div>

  <!-- Paginierung -->
  <mat-paginator
    *ngIf="gesamtAnzahl > 0"
    [length]="gesamtAnzahl"
    [pageSize]="seitengroesse"
    [pageSizeOptions]="[6, 12, 24]"
    [pageIndex]="aktuelleSeite"
    (page)="seiteWechseln($event)"
    showFirstLastButtons>
  </mat-paginator>

</div>
```

### features/buecher/buecher-liste/buecher-liste.component.scss

```scss
.buecher-container {
  max-width: 1200px;
  margin: 0 auto;
  padding: 24px 16px;
}

.suche-karte {
  margin-bottom: 24px;
}

.suche-zeile {
  display: flex;
  align-items: center;
  gap: 24px;
  flex-wrap: wrap;
}

.suche-feld {
  flex: 1;
  min-width: 280px;
}

.buecher-gitter {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(280px, 1fr));
  gap: 20px;
  margin-bottom: 24px;
}

.laden-container {
  display: flex;
  flex-direction: column;
  align-items: center;
  padding: 48px 0;
  color: #666;
}

.keine-ergebnisse {
  display: flex;
  flex-direction: column;
  align-items: center;
  padding: 48px 0;
  color: #999;

  mat-icon {
    font-size: 64px;
    width: 64px;
    height: 64px;
    margin-bottom: 16px;
  }
}

// Responsive: Auf mobilen Geräten untereinander
@media (max-width: 600px) {
  .suche-zeile {
    flex-direction: column;
    align-items: stretch;
  }

  .suche-feld {
    width: 100%;
  }
}
```

### Aufgaben

1. Implementiere die `BuecherListeKomponente` vollständig.
2. Erstelle auch die `BuchKarte`-Unterkomponente (Material Card mit Buchtitel, Autor, Verfügbarkeits-Badge).
3. Konfiguriere das Routing: `/buecher` → `BuecherListeKomponente`.
4. **Lernfrage:** Was macht `debounceTime(300)` und warum ist es bei einer Sucheingabe wichtig?
5. **Lernfrage:** Was wäre das Problem, wenn du `takeUntil(this.zerstoert$)` nicht verwenden würdest?

---

## Aufgabe 5: Buchdetailseite und Ausleihe-Dialog

### Routing einrichten

```typescript
// features/buecher/buecher-routing.module.ts
const routes: Routes = [
  { path: '', component: BuecherListeComponent },
  { path: ':id', component: BuchDetailComponent }
];
```

### Ausleihe-Dialog: features/ausleihe/ausleihe-dialog/ausleihe-dialog.component.ts

```typescript
import { Component, Inject } from '@angular/core';
import { MatDialogRef, MAT_DIALOG_DATA } from '@angular/material/dialog';
import { AusleihService } from '../../../core/services/ausleihe.service';
import { Buch } from '../../../core/models/buch.model';
import { MatSnackBar } from '@angular/material/snack-bar';

export interface AusleiheDialogDaten {
  buch: Buch;
  nutzerId: number;
}

@Component({
  selector: 'app-ausleihe-dialog',
  template: `
    <h2 mat-dialog-title>Buch ausleihen</h2>
    <mat-dialog-content>
      <p>Möchtest du <strong>{{ daten.buch.titel }}</strong> ausleihen?</p>
      <p class="hinweis">
        <mat-icon color="primary">info</mat-icon>
        Die Leihfrist beträgt 4 Wochen.
      </p>
    </mat-dialog-content>
    <mat-dialog-actions align="end">
      <button mat-button mat-dialog-close>Abbrechen</button>
      <button mat-raised-button color="primary"
              [disabled]="isLaden"
              (click)="ausleihen()">
        <mat-spinner *ngIf="isLaden" diameter="20"></mat-spinner>
        <span *ngIf="!isLaden">Ausleihen</span>
      </button>
    </mat-dialog-actions>
  `
})
export class AusleihDialogComponent {
  isLaden = false;

  constructor(
    public dialogRef: MatDialogRef<AusleihDialogComponent>,
    @Inject(MAT_DIALOG_DATA) public daten: AusleiheDialogDaten,
    private ausleihService: AusleihService,
    private snackBar: MatSnackBar
  ) {}

  ausleihen(): void {
    this.isLaden = true;
    this.ausleihService.buchAusleihen({
      buchId: this.daten.buch.id,
      nutzerId: this.daten.nutzerId
    }).subscribe({
      next: () => {
        this.snackBar.open('Buch erfolgreich ausgeliehen!', '', { duration: 3000 });
        this.dialogRef.close(true);  // true = Erfolg, Elternkomponente soll neu laden
      },
      error: (fehler: Error) => {
        this.snackBar.open(fehler.message, 'Schliessen', { duration: 5000 });
        this.isLaden = false;
      }
    });
  }
}
```

### Dialog öffnen (aus der BuchKarte-Komponente)

```typescript
// In der BuchKarte- oder BuchDetail-Komponente:
ausleiheStarten(buch: Buch): void {
  const dialogRef = this.dialog.open(AusleihDialogComponent, {
    width: '400px',
    data: { buch, nutzerId: this.aktuellerNutzer.id }
  });

  dialogRef.afterClosed().subscribe(erfolgreich => {
    if (erfolgreich) {
      this.ausgeliehen.emit();  // Elternkomponente informieren, Liste neu laden
    }
  });
}
```

### Aufgaben

1. Implementiere die `BuchDetailKomponente` (zeige alle Buchinfos + Ausleihe-Button).
2. Implementiere den `AusleihDialogComponent` vollständig.
3. Implementiere die Rückgabe-Funktion analog zur Ausleihe.
4. Prüfe: Wenn ein Buch nicht verfügbar ist, soll der "Ausleihen"-Button deaktiviert sein.

---

## Aufgabe 6: Einfaches Login-Konzept

**Hinweis:** Wir implementieren kein vollständiges Authentifizierungssystem. Das Ziel ist, das Konzept zu verstehen.

### Was wird implementiert

- Login-Formular (E-Mail + Passwort)
- Lokale Validierung (Felder ausgefüllt, E-Mail-Format)
- Simulated Login: Nach Klick auf "Login" wird ein Fake-Token gespeichert
- Auth Guard: Bestimmte Routen sind nur für "eingeloggte" Nutzer zugänglich

### Login-Formular (Reactive Form)

```typescript
import { Component } from '@angular/core';
import { FormBuilder, FormGroup, Validators } from '@angular/forms';
import { Router } from '@angular/router';

@Component({
  selector: 'app-login',
  templateUrl: './login.component.html'
})
export class LoginComponent {

  loginForm: FormGroup;
  isLaden = false;
  fehler: string | null = null;

  constructor(
    private fb: FormBuilder,
    private router: Router
  ) {
    this.loginForm = this.fb.group({
      email: ['', [Validators.required, Validators.email]],
      passwort: ['', [Validators.required, Validators.minLength(6)]]
    });
  }

  onSubmit(): void {
    if (this.loginForm.invalid) return;

    this.isLaden = true;
    this.fehler = null;

    // In einer echten App: AuthService.login() aufrufen
    // Hier: Simulation nach 1 Sekunde
    setTimeout(() => {
      const { email, passwort } = this.loginForm.value;
      if (email === 'nutzer@allianz.com' && passwort === 'passwort123') {
        localStorage.setItem('auth-token', 'fake-jwt-token');
        this.router.navigate(['/buecher']);
      } else {
        this.fehler = 'Ungültige E-Mail-Adresse oder falsches Passwort.';
      }
      this.isLaden = false;
    }, 1000);
  }

  // Hilfsmethode für Template – zeigt Fehlermeldung für ein Feld
  getFehler(feldname: string): string {
    const feld = this.loginForm.get(feldname);
    if (!feld?.touched || !feld.errors) return '';

    if (feld.errors['required']) return 'Dieses Feld ist Pflicht.';
    if (feld.errors['email']) return 'Bitte eine gültige E-Mail-Adresse eingeben.';
    if (feld.errors['minlength']) return 'Mindestens 6 Zeichen erforderlich.';
    return '';
  }
}
```

### Aufgaben

1. Erstelle die Login-Komponente mit dem Reactive Form.
2. Erstelle einen `AuthGuard`, der unangemeldete Nutzer zur Login-Seite weiterleitet.
3. Schütze die Bücher-Route mit dem Guard.
4. **Reflexionsfrage:** Was wäre in einem echten System statt `localStorage` und Fake-Token zu verwenden? Recherchiere JWT und OIDC (kurze Notiz von 5-10 Sätzen).

---

## Aufgabe 7: CORS und Backend-Verbindung

### Was ist CORS?

Wenn dein Angular-Frontend auf `localhost:4200` läuft und die API auf `localhost:8080`, blockiert der Browser die Anfragen – das ist **Cross-Origin Resource Sharing (CORS)**. Der Browser schützt damit vor unautorisierten Zugriffen.

### Lösung 1: CORS im Spring Boot Backend konfigurieren

```java
// In der Spring Boot Applikation (P03):
@Configuration
public class WebConfig implements WebMvcConfigurer {

    @Override
    public void addCorsMappings(CorsRegistry registry) {
        registry.addMapping("/api/**")
            .allowedOrigins(
                "http://localhost:4200",           // Lokale Entwicklung
                "https://bibliothek.dev.azch.allianz"  // Produktion
            )
            .allowedMethods("GET", "POST", "PUT", "DELETE", "OPTIONS")
            .allowedHeaders("*")
            .maxAge(3600);
    }
}
```

### Lösung 2: Angular Dev-Proxy (für lokale Entwicklung)

Erstelle eine Datei `proxy.conf.json` im Projekt-Root:

```json
{
  "/api": {
    "target": "http://localhost:8080",
    "secure": false,
    "changeOrigin": true,
    "logLevel": "debug"
  }
}
```

Dann in `angular.json` unter `serve > options`:

```json
"proxyConfig": "proxy.conf.json"
```

Starten: `ng serve --proxy-config proxy.conf.json`

Mit dem Proxy läuft alles auf `localhost:4200` – kein CORS-Problem.

### Aufgaben

1. Konfiguriere CORS im Spring Boot Backend (oder verwende den Proxy).
2. Prüfe im Browser-Entwicklertool (Network-Tab), welche Requests gesendet werden.
3. Erkläre den Unterschied zwischen Preflight-Request (OPTIONS) und dem eigentlichen Request.
4. Warum ist es keine gute Idee, in Produktion `allowedOrigins("*")` zu setzen?

---

## Aufgabe 8: Docker und Kubernetes Deployment

### Dockerfile für das Angular-Frontend

```dockerfile
# Stage 1: Angular Build
FROM node:20-alpine AS builder

WORKDIR /app
COPY package*.json ./
RUN npm ci --legacy-peer-deps

COPY . .
RUN npm run build -- --configuration production

# Stage 2: Nginx als Webserver
FROM nginx:alpine

# Nginx-Konfiguration für SPA (Single Page App)
COPY nginx.conf /etc/nginx/conf.d/default.conf

# Build-Output von Stage 1 kopieren
COPY --from=builder /app/dist/bibliothek-frontend/ /usr/share/nginx/html

EXPOSE 80
```

### nginx.conf (für Angular SPA)

```nginx
server {
    listen 80;
    server_name _;
    root /usr/share/nginx/html;
    index index.html;

    # Alle Routen zu index.html weiterleiten (Angular Router übernimmt)
    location / {
        try_files $uri $uri/ /index.html;
    }

    # Cache-Control für statische Assets
    location ~* \.(js|css|png|jpg|ico|woff2)$ {
        expires 1y;
        add_header Cache-Control "public, immutable";
    }

    # Sicherheits-Header
    add_header X-Frame-Options "SAMEORIGIN";
    add_header X-Content-Type-Options "nosniff";
}
```

### Aufgaben

1. Erstelle das Dockerfile und die `nginx.conf`.
2. Baue das Image: `docker build -t bibliothek-frontend:1.0.0 .`
3. Teste lokal: `docker run -p 4200:80 bibliothek-frontend:1.0.0`
4. Schreibe ein `deployment.yaml` für das Frontend (analog zu P05).
5. Erweitere den Ingress aus P05, damit `/` zum Frontend und `/api` zum Backend zeigt.

---

## Projektabgabe und Bewertungskriterien

### Was muss abgegeben werden?

- [ ] Vollständiges Angular-Projekt im GitHub-Repository
- [ ] Alle geforderten Funktionen (F01–F08) implementiert
- [ ] Dockerfile und nginx.conf vorhanden
- [ ] `README.md` mit Anleitung zum lokalen Starten
- [ ] Kurze Entwickler-Dokumentation: Welche Komponenten gibt es? Wie kommunizieren sie?

### Bewertungskriterien

| Kriterium | Punkte |
|---|---|
| Bücherliste mit Suche und Filter funktioniert | 20 |
| Buchdetailseite vollständig | 15 |
| Ausleihe und Rückgabe über UI funktionieren | 20 |
| Fehlerbehandlung (Fehlermeldungen bei API-Fehlern) | 10 |
| Responsive Design mit Angular Material | 10 |
| Login-Konzept implementiert | 10 |
| Dockerfile und lokaler Build funktionieren | 10 |
| Code-Qualität und TypeScript (Typen genutzt, keine any-Typen) | 5 |
| **Gesamt** | **100** |

---

## Weiterführende Ressourcen

- [Angular Dokumentation (englisch)](https://angular.io/docs)
- [Angular Material Komponenten](https://material.angular.io/components/categories)
- [RxJS Dokumentation](https://rxjs.dev/guide/overview)
- [TypeScript Handbook](https://www.typescriptlang.org/docs/handbook/)
- Internes Wiki: `cmp.allianz.net/angular`
- Ansprechpartner: Peter Meyer (Ausbildner), Frontend-Team (#frontend im Teams-Channel)
