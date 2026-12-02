---
name: adler-aenderung-ausliefern
description: Liefert eine Änderung an einer App auf der Adler-Plattform aus, mit Spec und Plan, Branch, kleinen Conventional Commits, Prüfungen, Pull Request, KI-Review aus Eagle-AI (pr_status), Felix' Freigabe und Kontrolle per app_status. Verwenden, wenn eine Änderung fertig ist oder live gehen soll, z. B. „ausliefern“, „veröffentlichen“, „live stellen“, „deployen“, „Pull Request machen“, „PR erstellen“, „hochladen“, „Änderung fertig“.
---

# Änderung ausliefern

Jede Änderung geht über einen Pull Request. Felix genehmigt und mergt. Danach läuft der Release automatisch und Flux deployt die neue Version. Erkläre dem Kollegen jeden Schritt kurz in einfachen Worten.

Gilt im Repo der App (`adler-schiffe/<app>`). Lies dort `AGENTS.md`, falls noch nicht geschehen.

## 0. Spec und Plan

Bei einer neuen Funktion oder einer größeren Änderung gilt: erst klären, dann planen, dann bauen.

1. **Spec:** Mit dem Kollegen klären, was gebaut werden soll und warum (Skill `superpowers:brainstorming`, falls installiert). Ergebnis als `docs/superpowers/specs/JJJJ-MM-TT-<thema>-design.md` ablegen und vom Kollegen freigeben lassen.
2. **Plan:** Daraus den Umsetzungsplan als `docs/superpowers/plans/JJJJ-MM-TT-<thema>.md` schreiben (Skill `superpowers:writing-plans`).
3. **Umsetzen:** Tests zuerst, dann der Code, in kleinen Commits (Schritt 2).

Bei Kleinkram (Tippfehler, Text, kleiner Fix) reicht die Absprache im Chat, ohne Dateien. Spec und Plan kommen mit in den PR.

## 1. Branch

Nie direkt auf `main` arbeiten. Vor dem Start:

```sh
git switch main && git pull --rebase
git switch -c feat/<thema>      # neue Funktion
git switch -c fix/<thema>       # Fehlerbehebung
```

`<thema>` englisch, kurz, kebab-case, z. B. `feat/booking-form`.

## 2. Klein committen

Ein Commit pro logischer Änderung, Conventional Commits:

```text
<type>(<scope>)?: <beschreibung im Imperativ, englisch, klein, ohne Punkt>

feat(ui): add booking form
fix(db): handle missing user on login
```

| Type | Löst einen Release aus |
|---|---|
| `feat`, `fix`, `perf`, `refactor`, `revert`, Breaking Change (`!`) | ja |
| `docs`, `chore`, `style`, `test`, `build`, `ci` | nein |

Generierte Dateien in denselben Commit wie ihre Quelle (`contract.json`/`contract.d.ts` zu `contract.prisma`, `bun.lock` zu `package.json`, Migrationen zum Contract). Nie `--no-verify`.

## 3. Prüfen vor dem Push

```sh
bun run lint
bun run typecheck
bun run test
bun run build
```

Alles muss grün sein. Fehler zuerst beheben. Wenn der Kollege Docker laufen hat und die Oberfläche geändert wurde, zusätzlich `bun run test:e2e`.

## 4. Pull Request

Vorher prüfen: Ist es eine neue Funktion oder größere Änderung, muss eine Spec in `docs/superpowers/specs/` dazu im Branch liegen. Fehlt sie, erst nachholen (Schritt 0) und mit dem Kollegen abstimmen, dann den PR öffnen. Im PR-Body auf Spec und Plan verlinken.

```sh
git push -u origin HEAD
gh pr create --reviewer FelixGaebler --title "feat: add booking form" --body "<was und warum, auf Deutsch>"
```

- **Felix ist immer Reviewer** (`--reviewer FelixGaebler`). Gibt es den PR schon ohne ihn: `gh pr edit --add-reviewer FelixGaebler`.

- **Commit-Nachrichten und PR-Titel** müssen Conventional Commits sein, Hook und CI prüfen beides. Beim Squash-Merge nimmt GitHub bei mehreren Commits den PR-Titel als Commit-Nachricht auf `main`, bei einem einzelnen Commit dessen Nachricht. Diese Nachricht entscheidet, ob ein Release entsteht. Für eine Änderung, die live gehen soll: Titel und Commits mit `feat:` oder `fix:`.
- Im Body kurz beschreiben, was sich ändert. Migrationen mit `DROP`, Typänderung oder `NOT NULL` ohne Default begründen. Chart-Änderungen begründen.
- Gib dem Kollegen den Link zum PR.

## 5. KI-Review und Checks abarbeiten

Eagle-AI prüft jeden neuen Stand des PR mit einer KI und schreibt das Ergebnis als Kommentar in den PR (blockierende Befunde und Hinweise). Nach ein paar Minuten Werkzeug `pr_status` mit `app` = App-Name (und `nummer` = PR-Nummer) aufrufen, dazu:

```sh
gh pr view --comments
gh pr checks
```

Jeden **blockierenden** Befund beheben, committen, pushen; danach prüft Eagle-AI den neuen Stand erneut. Hinweise abwägen, ggf. im PR kurz begründen (`gh pr comment --body "…"`). Kommentare von Copilot, falls vorhanden, ebenso. Fehlgeschlagene Checks beheben.

## 6. Auf Felix warten

Felix entscheidet in Eagle-AI: mergen oder Änderungen anfordern. **Nicht selbst mergen**, auch wenn es technisch ginge. Der Kollege muss Felix nicht extra anschreiben. Stand prüfen mit `pr_status` oder:

```sh
gh pr view --json state,reviewDecision
```

Fordert Felix Änderungen an: wie in Schritt 5 abarbeiten und pushen.

## 7. Nach dem Merge prüfen

Der Release dauert einige Minuten (Image bauen, Chart, dann Flux). Danach Werkzeug `app_status` mit `app` = App-Name.

- Unter „Release“ steht die neue Version und „bereit“: fertig. Dem Kollegen die Adresse `https://<host>` nennen.
- Noch die alte Version: ein paar Minuten warten und erneut prüfen. Der Release-Lauf ist in GitHub sichtbar: `gh run list --workflow release.yml --limit 3`.
- Kein Release entstanden: Enthielt der Merge nur `docs`, `chore` oder ähnliches, gibt es absichtlich keinen Release. Das ist kein Fehler.
- Version nicht bereit, Pods mit Neustarts oder Fehler: Skill `adler-problem`.

Danach lokal aufräumen:

```sh
git switch main && git pull --rebase
```

## Nie

- Auf `main` pushen oder committen, Force-Push auf `main`, `--no-verify`.
- PRs selbst mergen oder Felix' Freigabe umgehen.
- Tags oder Releases von Hand anlegen.
- `ssh`, `kubectl`, `helm` oder `flux` verwenden.
- Secrets oder `.env`-Dateien lesen, Secret-Werte in Code, Commit, PR oder Chat schreiben.
- Eine Mail an Felix schreiben. Hilfe gibt es über `hilfe_anfordern` (Skill `adler-problem`).
