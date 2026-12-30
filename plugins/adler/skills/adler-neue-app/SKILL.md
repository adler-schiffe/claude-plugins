---
name: adler-neue-app
description: Meldet eine neue App auf der Adler-Plattform an (Werkzeug app_anmelden), klont das neue Repo und erklärt die nächsten Schritte. Verwenden, wenn ein Kollege eine neue Anwendung bauen will, z. B. „neue App“, „App anlegen“, „App anmelden“, „ich brauche eine Anwendung für …“, „neues Projekt auf der Plattform“.
---

# Neue App anmelden

Eine neue App entsteht nur über das Werkzeug `app_anmelden` des MCP-Servers `adler`. Nie ein Repo von Hand anlegen, kopieren oder forken. Das Werkzeug beantragt die App in Eagle-AI. Sobald Felix sie freigibt, legt die Plattform das Repo `adler-schiffe/<name>` aus der Vorlage an, trägt den Kollegen als Collaborator ein und richtet Adresse, Login, Datenbank und Schlüssel ein.

## 1. Voraussetzung

Rufe `meine_apps` auf (keine Eingabe). Scheitert das (401, Werkzeug fehlt, „Dafür fehlt dir die Berechtigung“), wechsle zum Skill `adler-onboarding`.

## 2. Nachfragen

Frag die Punkte einzeln und in einfachen Worten. Mach Vorschläge, der Kollege entscheidet.

1. **Zweck:** Was soll die App können? Wer benutzt sie? Daraus leitest du die übrigen Vorschläge ab.
2. **Name** (`name`): englisch, kebab-case, nur `a-z`, Ziffern und `-`, beginnt mit einem Buchstaben, endet mit Buchstabe oder Ziffer, 3 bis 40 Zeichen, z. B. `svg-sonderfahrten`. Der Name ist zugleich Repo-Name und Teil der Adresse. Er lässt sich später nicht ändern.
3. **Titel** (`titel`): deutsch, so wie Benutzer die App sehen, höchstens 100 Zeichen, z. B. „Sonderfahrten-Anfragen“.
4. **Rollen** (`rollen`): Gruppen von Benutzern mit unterschiedlichen Rechten. Jede Rolle passt zu `[a-z][a-z0-9_]*` (Kleinbuchstaben, Ziffern, Unterstrich). Empfehlung: Präfix aus dem App-Namen, z. B. `sonderfahrten_buero`, `sonderfahrten_heim`. Ohne Rollen gibt es trotzdem einen Login. Mitglieder trägt Felix später ein.
5. **Datenbank** (`datenbank`): ja oder nein. Ja, sobald die App etwas speichern soll.
6. **Externe Schlüssel** (`schluessel`): Passwörter oder API-Keys anderer Dienste, z. B. für Mailversand. Pro Schlüssel:
   - `name`: `[A-Z][A-Z0-9_]*`, z. B. `SMTP_PASS`
   - `beschreibung`: wofür, 1 bis 500 Zeichen

   Nicht erlaubt (setzt die Plattform selbst): `DATABASE_URL`, `OIDC_ISSUER`, `OIDC_CLIENT_ID`, `OIDC_CLIENT_SECRET`, `SESSION_SECRET`, `APP_URL`, `PORT`. Frag nie nach dem Wert eines Schlüssels. Den Wert trägt der Kollege nach der Freigabe selbst in Eagle-AI ein (Plattform-Apps → App → Reiter „Schlüssel“ → „Setzen“), nie im Chat.
7. **Unternehmen** (`domain`): Frag, wenn es aus dem Gespräch nicht klar ist: „Für welches Unternehmen baust du die App, Adler-Schiffe oder SVG Busreisen?“ Nicht aus der Person oder dem App-Namen raten (z. B. `svg-sonderfahrten` kann trotzdem eine Adler-App sein).
   - Adler-Schiffe: `adler`, Adresse `<name>.app.adler-schiffe.de`, Login über `auth.app.adler-schiffe.de`
   - SVG Busreisen: `svg`, Adresse `<name>.app.svg-busreisen.de`, Login über `auth.app.svg-busreisen.de`
8. **Host** (`host`): Standard ist `<name>.<Domain des Unternehmens>`. Nur wenn der Kollege etwas anderes will: Er muss mit dem App-Namen beginnen (`<name>.…` oder `<name>-….`) und auf der Domain des gewählten Unternehmens enden. Beim Standard das Feld weglassen.

Fass alles kurz zusammen (mit Unternehmen und Adresse) und lass es bestätigen.

## 3. Anmelden

Werkzeug `app_anmelden` mit:

| Feld | Pflicht | Inhalt |
|---|---|---|
| `name` | ja | App-Name |
| `titel` | ja | Titel |
| `domain` | ja | `adler` oder `svg` |
| `github` | ja | GitHub-Login des Kollegen: `gh api user --jq .login` |
| `host` | nein | nur bei abweichendem Host |
| `datenbank` | nein | `true` oder `false` (Standard `false`) |
| `rollen` | nein | Liste, Standard leer |
| `schluessel` | nein | Liste aus `{ "name", "beschreibung" }`, Standard leer |

Typische Fehler:

- „Dein GitHub-Name ist der Plattform nicht bekannt“: `github` mitgeben (siehe Tabelle). Fehlt `gh` oder der Login: Skill `adler-onboarding`.
- Name reserviert oder schon vergeben: anderen Namen vorschlagen und erneut fragen.
- Host vergeben oder reserviert: Standard-Host nehmen oder anderen vorschlagen.
- „Die Adresse muss auf … enden“: Host und Unternehmen passen nicht zusammen. Host weglassen (Standard des Unternehmens) oder Unternehmen klären.
- „Ungültige Eingabe (…)“: Feld laut Meldung korrigieren.

## 4. Erklären, wie es weitergeht

Sag dem Kollegen in einfachen Worten:

1. **Felix gibt die App jetzt in Eagle-AI frei.** Du musst ihm nicht extra Bescheid geben, er sieht den Antrag unter Aufgaben. Erst danach entstehen Repo, Datenbank, Login und Schlüssel. Den Stand zeigt `app_status` mit `app` = App-Name.
2. Sobald `app_status` die App als freigegeben zeigt und das Repo nennt, klone es in den Ordner `~/Apps` (legt das Onboarding an; fehlt er, lege ihn an). Die Befehle klappen unter macOS und Windows:

   ```sh
   cd ~/Apps
   gh repo clone adler-schiffe/<name>
   ```
3. **Die App läuft erst nach dem ersten Merge, der einen Release auslöst**, also mit PR-Titel und Commit-Nachricht vom Typ `feat:` oder `fix:` (auch `perf`, `refactor`, `revert`). Ein PR mit `docs:` oder `chore:` deployt nichts. Bis dahin zeigt `app_status` „noch nicht deployt“. Das ist normal.
4. Fehlende Schlüssel trägt der Kollege selbst in Eagle-AI ein: Plattform-Apps → App → Reiter „Schlüssel“ → „Setzen“. Bis dahin meldet `app_status` „wartet auf Schlüssel“.
5. Die App ist später unter der Adresse aus der Antwort erreichbar (Adler: `.app.adler-schiffe.de`, SVG: `.app.svg-busreisen.de`). Nenne sie dem Kollegen.
6. Im neuen Repo zuerst `AGENTS.md` lesen. Dort steht, wie die App aufgebaut ist und wie man lokal startet.
7. **Erst planen, dann bauen:** Bevor Code entsteht, gemeinsam klären, was die App können soll, und das als Spec in `docs/superpowers/specs/` festhalten, danach den Plan in `docs/superpowers/plans/` (Skills `superpowers:brainstorming` und `superpowers:writing-plans`, falls installiert). Details im Skill `adler-aenderung-ausliefern`, Schritt 0.
8. Änderungen ausliefern: Skill `adler-aenderung-ausliefern`.

Öffne nach dem Klonen `AGENTS.md` im Repo und richte dich bei der weiteren Arbeit danach.

## Nie

- Ein App-Repo von Hand anlegen, kopieren oder forken, oder Dateien im Cluster-Repo schreiben.
- Nach Werten von Schlüsseln fragen oder sie in Chat, Code, PR oder Commit schreiben. Secrets oder `.env`-Dateien lesen.
- `ssh`, `kubectl`, `helm` oder `flux` verwenden.
- Auf `main` pushen, PRs selbst mergen.
- Eine Mail an Felix schreiben. Hilfe gibt es über `hilfe_anfordern` (Skill `adler-problem`).
