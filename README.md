# claude-plugins (Adler-Schiffe)

Marketplace `adler-schiffe` mit dem Plugin `adler`. Das Plugin verbindet Claude Code mit der Plattform in Eagle-AI (MCP-Endpunkt `https://adler-ai.app.adler-schiffe.de/api/platform/mcp`, Anmeldung per OAuth) und bringt Anleitungen (Skills) für Kollegen mit. Apps gibt es für zwei Unternehmen: Adler-Schiffe (`<app>.app.adler-schiffe.de`) und SVG Busreisen (`<app>.app.svg-busreisen.de`); `adler-neue-app` fragt danach.

## Installation für Kollegen

Die Anleitung steht in Eagle-AI unter Platform › Claude (`https://adler-ai.app.adler-schiffe.de/platform/mcp`). Kurz:

1. In Eagle-AI braucht der Kollege das Recht „Entwickelt Apps“ (vergibt Felix).
2. In Claude Code:
   ```text
   /plugin marketplace add adler-schiffe/claude-plugins
   /plugin install adler@adler-schiffe
   ```
3. Claude Code neu starten (`/exit`, dann `claude`), `/mcp` tippen, `plugin:adler:adler` wählen, „Authenticate“: Anmeldung im Browser mit dem Adler-Login, zustimmen.
4. Sagen: „Richte mich für die Adler-Plattform ein.“ Der Skill `adler-onboarding` installiert Git, GitHub CLI, Bun und Docker, verbindet GitHub und prüft die MCP-Verbindung.

Kein Token mehr: Die alten Tokens der Plattform `platform.app.adler-schiffe.de` werden nicht mehr gebraucht. Wer das Plugin schon hat: `/plugin marketplace update adler-schiffe`, Neustart, dann Schritt 3.

## Inhalt

- `.claude-plugin/marketplace.json`: Marketplace-Katalog
- `plugins/adler/.mcp.json`: HTTP-MCP-Server `adler` (Plattform in Eagle-AI, OAuth)
- `plugins/adler/skills/`: `adler-onboarding`, `adler-neue-app`, `adler-aenderung-ausliefern`, `adler-problem`

## Test

```sh
bun test
claude plugin validate plugins/adler
```

## Version

`version` in `plugins/adler/.claude-plugin/plugin.json` bei jeder Änderung am Plugin erhöhen (SemVer). Claude Code erkennt Updates an der Version; ohne Erhöhung bekommen Kollegen die Änderung nicht.

## Hinweis an Felix: Sichtbarkeit des Repos

Die Org-Basisrechte sind „No permission“. Kollegen können dieses Repo nur hinzufügen, wenn sie es lesen dürfen. Entweder das Repo öffentlich machen (es enthält keine Secrets) oder dem Kollegen-Team Lesezugriff geben.

## Hinweis an Felix: Schutz von `main`

Jeder Push auf `main` erreicht beim nächsten Plugin-Update alle Kollegen. Deshalb bekommt das Repo die Custom Property `platform = true`, damit die Org-Rulesets greifen: `platform-main` (Änderungen nur per PR mit deinem Approve, `.github/CODEOWNERS` nennt `@FelixGaebler`) und `platform-workflows` (Workflows und CODEOWNERS gesperrt; als Push-Ruleset greift es laut GitHub-Doku nur in privaten oder internen Repos). Siehe `docs/setup.md` in `adler-schiffe/adler-platform`, Schritt 1.7.
