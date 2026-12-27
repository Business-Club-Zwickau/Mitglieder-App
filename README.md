# Mitglieder-App des Business Club Zwickau

Hier fängst du an, wenn du dich um die Technik kümmerst.

| Du willst … | Lies |
|---|---|
| die App auf einem neuen Rechner übernehmen | [Schritt für Schritt](#neuer-rechner-schritt-für-schritt) |
| die App ändern und veröffentlichen | diese Datei |
| den Code verstehen und ändern | [ARCHITEKTUR.md](ARCHITEKTUR.md) |
| verstehen, wie alles zusammenhängt, ohne Informatiker zu sein | [LERNSKRIPT.md](LERNSKRIPT.md) |
| wissen, welche Regeln gelten (Punkte, Rechte, Datenschutz, Gestaltung) | [CLAUDE.md](CLAUDE.md), verbindlich für Menschen und KI |
| wissen, was fertig und was offen ist | [STAND.md](STAND.md) |
| die App bedienen (Vorstand, Redaktion) | [BETRIEB.md](BETRIEB.md) |
| auf die Vereinsdomain umziehen, Mails einrichten | [UMZUG_DOMAIN.md](UMZUG_DOMAIN.md) |

**Dieses Repository ist öffentlich.** Namen, Adressen, WhatsApp-Link, Bilder, Dokumente und Passwörter gehören nie hierher. Ausnahme: Anschrift und E-Mail des Vereins, sie sind Pflicht im Datenschutztext.

## In Kürze
- **App:** React und TypeScript in `src/`, gebaut mit Vite, ausgeliefert von GitHub Pages.
- **Datenbank, Anmeldung, Dateien:** Supabase, Region EU. Alle Regeln und Rechte stehen als Migrationen in `supabase/migrations`.
- **Einladungen:** Supabase-Funktion `invite-member`. `send-emails` ist vorbereitet, aber noch aus.
- **Löschfristen:** Die Datenbank ruft jede Nacht die Supabase-Funktion `cleanup` auf (Erweiterungen `pg_cron` und `pg_net`). Den Zugangsschlüssel dafür erzeugt die Datenbank selbst, er steht nur in `private.cleanup_access`.

Oft gesucht:
| Was | Wo |
|---|---|
| Name von Verein und App | `supabase/functions/_shared/club.ts` (auch in `supabase/templates`, ein Test meldet Abweichungen) |
| Text und Layout des Zertifikats | `src/certificates/certificateTemplate.ts`, Wortlaut der Einzelposten in `src/certificates/certificateItems.ts` |
| Rahmen, Wellen und Logo des Zertifikats | `certificate-background/`, siehe unten |
| Datenschutztext | `src/legal/Privacy.tsx`, Stand-Datum in `supabase/functions/_shared/club.ts` |
| Löschfristen | Tabelle `retention_periods`, nur mit neuer Migration ändern, zusammen mit dem Datenschutztext |
| Impressum (noch leer) | `src/legal/Imprint.tsx` |
| Name, Anschrift und E-Mail des Vereins im Datenschutztext | `supabase/functions/_shared/club.ts` |
| Texte der Benachrichtigungen | `supabase/functions/_shared/notifications.ts` |
| Punktwerte | Tabelle `point_values` in der Datenbank, nur mit neuer Migration ändern |
| Logo in der Kopfzeile | `src/logo.svg` (Fassung „Logo WR“, ohne leeren Rand) |
| App-Symbol | `public/` (`icon-maskable-512.png` hat mehr Rand, weil Android es rund zuschneidet) |

## Neuer Rechner: Schritt für Schritt
Für alle, die die App übernehmen. Der alte Rechner wird dafür nicht gebraucht. Beschrieben ist Windows, auf Mac und Linux sind die Befehle in Schritt 3 bis 5 gleich, außer `copy` (dort `cp`) und `notepad`.

Nur die App bedienen, also Mitglieder, Events und Zertifikate? Dafür brauchst du nichts davon, das geht im Browser ([BETRIEB.md](BETRIEB.md)).

### 1. Zugänge bereitlegen
Alles steht in der KeePassXC-Datei des Vereins, **nie bei GitHub, in einer Mail oder in einem Chat**. Lass dir die Datei und getrennt davon ihr Passwort geben.

| Eintrag in KeePassXC | Wofür | Falls er fehlt |
|---|---|---|
| `VITE_SUPABASE_URL` | Adresse der Datenbank | Supabase → Project Settings → API |
| `VITE_SUPABASE_PUBLISHABLE_KEY` | öffentlicher Schlüssel der App | Supabase → Project Settings → API Keys, nur „publishable“ |
| `APP_URL` | Adresse der App, mit Schrägstrich am Ende | GitHub → Settings → Pages |
| Supabase-Konto | Datenbank verwalten | ein anderer Besitzer der Supabase-Organisation lädt dich ein |
| Datenbank-Passwort | direkter Zugriff auf die Datenbank, selten nötig | in Supabase in den Einstellungen der Datenbank neu setzen |
| GitHub-Konto mit Rechten an `Business-Club-Zwickau` | Code ändern und veröffentlichen | ein anderer Besitzer der Organisation lädt dich ein |
| Wiederherstellungscodes für beide Konten | falls das Handy für die Anmeldung weg ist | im jeweiligen Konto neu erzeugen |
| später: Domain-Anbieter, Brevo-Konto, SMTP-Schlüssel | Adresse und Mailversand | siehe [UMZUG_DOMAIN.md](UMZUG_DOMAIN.md) |

Den geheimen Schlüssel von Supabase (`secret` oder `service_role`) brauchst du nirgends. Er bleibt bei Supabase.

### 2. Programme installieren
Jeweils die Standardeinstellungen übernehmen:
1. [KeePassXC](https://keepassxc.org), öffnet die Datei mit den Zugängen
2. [Git](https://git-scm.com), lädt den Code herunter und hoch
3. [Node.js](https://nodejs.org), Fassung „LTS“, mindestens Version 24

Danach die **Eingabeaufforderung** öffnen (Startmenü, `cmd` eintippen). Nicht PowerShell nehmen, dort sperrt Windows den Befehl `npm` oft. Zur Kontrolle, beide müssen eine Versionsnummer zeigen:

```
git --version
node --version
```

### 3. Repository herunterladen
```
cd %USERPROFILE%\Documents
git clone https://github.com/Business-Club-Zwickau/Zertifikat-App.git
cd Zertifikat-App
npm ci
```
Dafür ist keine Anmeldung nötig. `npm ci` lädt die Bausteine der App und ist meist in unter einer Minute fertig. Alle weiteren Befehle gibst du in diesem Ordner ein.

### 4. Schlüssel eintragen
```
copy .env.example .env
notepad .env
```
Die drei Werte aus KeePassXC jeweils direkt hinter das `=` schreiben, ohne Leerzeichen und Anführungszeichen, dann speichern. `.env` bleibt auf deinem Rechner, Git lädt sie nie hoch.

### 5. App starten
```
npm run dev
```
Im Browser http://localhost:5173 öffnen, die Anmeldeseite erscheint. Du meldest dich mit deinem normalen Konto der App an. Beenden mit `Strg` + `C`.

**Vorsicht:** Mit den Werten der echten Datenbank in `.env` gilt alles, was du dort änderst, auch für die Mitglieder. Zum Entwickeln nimm ein eigenes Testprojekt.

Läuft alles? Diese Befehle prüfen den Code, ohne die echte Datenbank zu berühren. Beide müssen ohne Fehler enden:

```
npm test
npm run build
```

### 6. Erst wenn du etwas ändern willst
- **Code hochladen:** Einmalig Namen und Mailadresse eintragen, beide sind bei GitHub öffentlich sichtbar. Beim ersten `git push` öffnet sich der Browser zur Anmeldung bei GitHub. Weiter bei [Veröffentlichen](#veröffentlichen).

```
git config --global user.name "Dein Name"
git config --global user.email "deine Adresse"
```

- **Datenbank ändern:** Einmalig bei Supabase anmelden, siehe [Datenbank ändern](#datenbank-ändern).

### Wenn es klemmt
| Meldung | Lösung |
|---|---|
| `npm` „kann nicht geladen werden, da die Ausführung von Skripts … deaktiviert ist“ | Du bist in PowerShell. Nimm die Eingabeaufforderung. |
| `git` oder `node` „ist entweder falsch geschrieben oder konnte nicht gefunden werden“ | Fenster schließen und neu öffnen, sonst das Programm noch einmal installieren. |
| Die Seite bleibt weiß | In `.env` fehlt ein Wert. Eintragen, dann `npm run dev` neu starten. |
| Eine andere Adresse als 5173 wird angezeigt | Die App läuft schon in einem anderen Fenster. Dort beenden. |

## Testprojekt anlegen (empfohlen)
Der Gratis-Tarif von Supabase erlaubt zwei Projekte. So probierst du gefahrlos aus:
1. Zweites Projekt anlegen, wie unten bei „In ein neues Supabase-Projekt umziehen“, Schritte 1 bis 4.
2. Dessen Adresse und öffentlichen Schlüssel in die lokale `.env` eintragen, nicht bei GitHub.
3. Erfundene Daten einspielen: `npx supabase db query --remote --file supabase/vorfuehrdaten.sql`

Prüfe vor jedem `db push`, mit welchem Projekt du verbunden bist: `npx supabase projects list` zeigt es an. Mit `npx supabase link --project-ref <Projekt-ID>` wechselst du.

## Prüfen
```
npm test
npm run build
```
Die Tests spielen alle Migrationen in eine Datenbank im Arbeitsspeicher ein und prüfen Punkteregeln und Zugriffsrechte je Rolle. Sie berühren die echte Datenbank nicht.

Einheitliche Schreibweise (Einstellungen in `.prettierrc.json`):
```
npx prettier@3 --write src tests supabase/functions
```

## Datenbank ändern
Bestehende Migrationen nie ändern, immer eine neue Datei in `supabase/migrations` anlegen (Name mit Datum und Uhrzeit vorn). Einmalig verbinden, die Projekt-ID steht in der Adresse des Dashboards:

```
npx supabase login
npx supabase link --project-ref <Projekt-ID>
```

Danach einspielen, immer **vor** dem Hochladen der App:

```
npm test
npx supabase db push
```

Supabase lehnt aus der App jedes `update` und `delete` ohne `where` ab, auch in Datenbankfunktionen. Ein Test achtet darauf.

## Einstellungen und Funktionen
```
npx supabase config diff
npx supabase config push
npx supabase functions deploy invite-member --use-api
npx supabase functions deploy cleanup --use-api
```
Nach dem ersten Hochladen von `cleanup` einmal in der App unter Verwalten → „Löschfristen“ auf „Jetzt ausführen“ tippen. Dabei merkt sich die Datenbank die Adresse der Funktion, ab dann läuft es jede Nacht.

`config push` liest `supabase/config.toml` und die Adresse der App (`APP_URL`) aus `.env`. Lies vorher die Vorschau von `config diff`. Offene Registrierung (`enable_signup`) muss aus bleiben.

## Hintergrund des Zertifikats ändern
Rahmen, Wellen und Logo liegen fertig in `src/certificates/certificateBackground.pdf`. Nach einer Änderung an `certificate-background/background.svg` oder `src/logo-name.svg` diese Datei neu erzeugen: `certificate-background/background.html` in Edge oder Chrome öffnen, als PDF drucken (A4, ohne Ränder, ohne Kopf- und Fußzeilen, mit Hintergrundgrafiken) und unter dem alten Namen speichern.

## Veröffentlichen
Jeder Push auf `main` startet auf GitHub „App veröffentlichen“: Tests, Bauen, Ausliefern. Schlägt ein Test fehl, bleibt die alte Fassung online. Den Lauf siehst du unter **Actions**.

Einmalig nötig (Settings im Repository):
- Pages → Source: „GitHub Actions“
- Secrets and variables → Actions → **Variables**: `VITE_SUPABASE_URL` und `VITE_SUPABASE_PUBLISHABLE_KEY`

„Datenbank wach halten“ läuft alle 3 Tage, damit das Gratisprojekt nicht pausiert.

## In ein neues Supabase-Projekt umziehen
1. Projekt in der EU anlegen, `link` und `db push` wie oben. Damit sind Tabellen, Rechte und Speicher da.
2. `.env` und die Variablen bei GitHub anpassen, dann `config push` und beide Funktionen hochladen (siehe oben).
3. Ersten Admin im SQL-Editor anlegen: `insert into members (name, email, role) values ('Name', 'adresse', 'admin');`
4. Unter Authentication → Users → „Add user“ mit derselben Adresse ein Konto anlegen und danach in der App über „Passwort vergessen“ ein eigenes Passwort wählen.
5. Nach der ersten Anmeldung unter „Löschfristen“ einmal „Jetzt ausführen“.

Vorhandene Daten ziehen dabei nicht mit um.
