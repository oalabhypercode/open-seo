# OpenSEO bei OALab

Eigene Kopie (Fork) von [every-app/open-seo](https://github.com/every-app/open-seo). Läuft unter `https://seo.oalab.de`.

**Dieses Repo ist öffentlich:** nie Passwörter, Schlüssel, Kundennamen oder Kundendaten committen.

## Ändern und veröffentlichen

1. Änderung auf `main` bringen (direkt oder per Pull Request **in `oalabhypercode/open-seo`**, nicht ins Original).
2. GitHub baut daraus das Programm (Reiter „Actions“ → „OALab-Image bauen“). Warten, bis der Lauf grün ist.
3. In Coolify (`coolify.trackmeai.de`): Projekt `oalab` → Dienst `openseo` → **Restart**. Der Server holt dabei das neue Programm. Kurz nicht erreichbar.
4. Prüfen: `https://seo.oalab.de/api/health` zeigt `ok`.

Ein Push allein ändert die Webseite nicht, erst der Restart. Ein Restart holt immer den neuesten grünen Bau.

## Für Claude

- Coolify per MCP-Server „coolify“: Dienst-UUID `qmtbp8xgj6vheo3zq4dzbomw`; `control` mit `resource: service`, `action: restart`.
- Vor dem Restart prüfen, dass der Actions-Lauf zum gewünschten Commit grün ist.
- `gh`-Befehle mit `--repo oalabhypercode/open-seo`, sonst nimmt GitHub bei Forks das Original.

## Neues aus dem Original holen

Auf GitHub **Sync fork** drücken (nie „Discard commits“). Danach wie oben: grün abwarten, Restart. Updates können die Datenbank umbauen; ein Zurück geht dann nur mit Sicherung der Daten.

## Zurück zum letzten Stand

In Coolify im Compose des Dienstes das Image `:latest` durch `:sha-<Commit>` eines früheren Baus ersetzen (bei `runtime`, `init`, `crawl-gateway`), dann Restart.

## Wo was liegt

- Programm: GitHub-Paket `ghcr.io/oalabhypercode/open-seo-standalone`
- Daten: auf dem Server in Coolify, nicht in diesem Repo
- Einstellungen und Schlüssel: Coolify → `openseo` → Environment Variables
- Betrieb: `docs/operations/openseo.md` im Repo `service-oalab`
