# Integrationen — PRTG, Zabbix, Grafana, CheckMK

> Teil des [Hybrid-Alert-Konzepts](../README.md) · Stand: Juli 2026

## Übersicht

| Tool | Rolle heute | Anbindung an Hub | Aufwand | Priorität |
|------|-------------|------------------|---------|-----------|
| **Zabbix** | Infrastruktur-Monitoring | Native Keep-Provider (Webhook) | Niedrig | **Phase 1 (Pilot)** |
| **PRTG** | Netzwerk-Monitoring | HTTP Notification / Webhook | Mittel | Phase 2 |
| **Grafana** | Alerting + evtl. Prometheus/Loki | Contact Point Webhook | Niedrig | Phase 2 |
| **CheckMK** | Service-Monitoring | Notification Script → Webhook | Mittel | Phase 2 |

Alle Tools behalten ihre Checks. Sie senden nur **zusätzlich** einen Webhook an den Alert-Hub.

---

## Zabbix (Phase 1 — Pilot)

### Warum Zabbix zuerst?

- Ausgereifteste Webhook-Integration aller vier Tools
- Keep hat einen **nativen Zabbix-Provider** — automatische Media-Type-Einrichtung
- Geringster Aufwand für den ersten end-to-end-Nachweis

### Voraussetzungen

- Zabbix **6.0 oder höher**
- API-Token mit definierten Scopes (siehe unten)
- Netzwerkzugriff: Zabbix → Keep API (Port 8080)

### Einrichtung (Überblick)

1. **Keep:** Zabbix-Provider verbinden (URL + API-Token)
2. **Keep** erstellt automatisch einen Media Type „Keep“ in Zabbix
3. **Keep** weist den Media Type allen bestehenden Usern zu
4. **Zabbix Actions** nutzen den neuen Media Type für Benachrichtigungen

### Benötigte API-Scopes

```
action.create, action.get, event.acknowledge,
mediatype.create, mediatype.get, mediatype.update,
problem.get, script.create, script.get, script.update,
user.get, user.update
```

### Alert-Mapping (Zabbix → Schema)

| Zabbix-Feld | Unser Feld |
|-------------|------------|
| `{HOST.NAME}` | `host` |
| `{TRIGGER.NAME}` | `title` |
| `{TRIGGER.SEVERITY}` | `severity` (gemappt) |
| `{TRIGGER.DESCRIPTION}` | `message` |
| `{EVENT.ID}` | Teil von `fingerprint` |
| Problem-URL | `url` |

### Test-Checkliste

- [ ] Test-Trigger in Zabbix auslösen
- [ ] Alert erscheint in Keep UI
- [ ] Teams-Nachricht im Kanal `#monitoring-alerts`
- [ ] Jira-Ticket erstellt (bei warning/critical)
- [ ] Trigger auflösen → Recovery in Teams + Jira-Transition

---

## PRTG (Phase 2)

### Anbindungsoptionen

| Methode | Voraussetzung | Aufwand |
|---------|---------------|---------|
| **HTTP Notification** (Enterprise) | PRTG Enterprise-Lizenz | Niedrig |
| **Execute Program** | Beliebige Lizenz | Mittel (kleines Script) |
| **Email → Parser** | Beliebige Lizenz | Hoch (nicht empfohlen) |

### Empfohlen: HTTP Notification (Enterprise)

PRTG Notification Template mit HTTP Action:

```
POST http://keep-hub:8080/alerts/event/prtg
Content-Type: application/json

{
  "source": "prtg",
  "severity": "%status",
  "title": "%device - %name",
  "host": "%host",
  "service": "%name",
  "message": "%message",
  "url": "%sensorurl",
  "fingerprint": "prtg-%host-%sensorid",
  "status": "%status"
}
```

### Severity-Mapping PRTG

| PRTG Status | → severity | → status |
|-------------|------------|----------|
| Down | `critical` | `firing` |
| Down (Acknowledged) | `critical` | `firing` |
| Warning | `warning` | `firing` |
| Up | — | `resolved` |
| Paused | — | kein Alert |

### Alternative: Execute Program

Falls keine Enterprise-Lizenz: kleines Script (`notify-keep.sh`), das PRTG-Variablen als JSON an den Hub sendet. Gleiches Ergebnis, etwas mehr Wartung.

### Grafana-Datasource (Dashboard)

- **PRTG-API-Datasource** oder **JSON-API-Plugin**
- Lesender Zugriff für Executive/Ops-Dashboards
- Kein Alert-Routing über Grafana nötig

---

## Grafana (Phase 2)

### Zwei Rollen

1. **Als Alert-Quelle:** Grafana Unified Alerting sendet Alerts an Keep
2. **Als Dashboard-Schicht:** Zentrale KPI-Darstellung (siehe [KPI-WORKSHOP.md](KPI-WORKSHOP.md))

### Alert-Anbindung

Grafana Contact Point konfigurieren:

```
Type: Webhook
URL: http://keep-hub:8080/alerts/event/grafana
HTTP Method: POST
```

Grafana sendet standardmäßig ein eigenes JSON-Format. Keep normalisiert es über den Grafana-Provider oder ein Mapping-Workflow.

### Typisches Grafana-Alert-Format (Eingang)

```json
{
  "receiver": "hybrid-alert",
  "status": "firing",
  "alerts": [{
    "status": "firing",
    "labels": {
      "alertname": "HighCPU",
      "severity": "critical",
      "instance": "server01:9100"
    },
    "annotations": {
      "summary": "CPU above 90%",
      "description": "server01 CPU at 95% for 5min"
    },
    "generatorURL": "https://grafana.example.com/alerting/..."
  }]
}
```

### Mapping (Grafana → Schema)

| Grafana-Feld | Unser Feld |
|--------------|------------|
| `labels.alertname` | `title` |
| `labels.severity` | `severity` |
| `labels.instance` | `host` |
| `annotations.description` | `message` |
| `generatorURL` | `url` |
| `labels.alertname` + `labels.instance` | `fingerprint` |

---

## CheckMK (Phase 2)

### Anbindung

CheckMK hat keinen nativen Webhook. Zwei Wege:

| Methode | Aufwand | Empfehlung |
|---------|---------|------------|
| **Notification Script** | Mittel | Ja — flexibel, bewährt |
| **MK Notification Module** | Niedrig (ab CheckMK 2.2) | Prüfen ob verfügbar |

### Notification Script (Überblick)

Script `/usr/local/bin/notify_keep.sh` auf dem CheckMK-Server:

```bash
#!/bin/bash
# Wird von CheckMK mit Umgebungsvariablen aufgerufen
# $NOTIFY_HOSTNAME, $NOTIFY_SERVICEDESC, $NOTIFY_WHAT, etc.

curl -s -X POST "http://keep-hub:8080/alerts/event/checkmk" \
  -H "Content-Type: application/json" \
  -d "{
    \"source\": \"checkmk\",
    \"severity\": \"$(map_severity $NOTIFY_NOTIFICATIONTYPE)\",
    \"title\": \"$NOTIFY_HOSTNAME - $NOTIFY_SERVICEDESC\",
    \"host\": \"$NOTIFY_HOSTNAME\",
    \"service\": \"$NOTIFY_SERVICEDESC\",
    \"message\": \"$NOTIFY_LONGSERVICEOUTPUT\",
    \"url\": \"https://checkmk.example.com/...\",
    \"fingerprint\": \"checkmk-$NOTIFY_HOSTNAME-$NOTIFY_SERVICEDESC\",
    \"status\": \"$(map_status $NOTIFY_WHAT)\"
  }"
```

### Severity-Mapping CheckMK

| CheckMK State | → severity | → status |
|---------------|------------|----------|
| CRIT | `critical` | `firing` |
| WARN | `warning` | `firing` |
| OK (Recovery) | — | `resolved` |
| UNKNOWN | `warning` | `firing` |

### CheckMK-Regel einrichten

1. Setup → Events → Notification rules
2. Neue Regel: „Send to Keep Hub“
3. Kontakt: Script `notify_keep.sh`
4. Filter: alle Hosts/Services oder nach Tag

### Grafana-Datasource (Dashboard)

- **CheckMK-Datasource-Plugin** für Grafana
- Lesender Zugriff auf Host/Service-Status

---

## Rollout-Reihenfolge

```mermaid
gantt
  title Integrations-Rollout
  dateFormat YYYY-MM-DD
  section Phase1
    Zabbix Pilot           :a1, 2026-07-14, 14d
    Teams + Jira Test      :a2, after a1, 7d
  section Phase2
    PRTG Anbindung         :b1, after a2, 10d
    Grafana Alerts         :b2, after a2, 7d
    CheckMK Script         :b3, after a2, 10d
    Deduplizierung fein    :b4, after b3, 7d
  section Phase3
    Grafana Dashboards     :c1, after b1, 14d
```

| Woche | Meilenstein |
|-------|-------------|
| 1–2 | Zabbix → Keep → Teams + Jira (Pilot live) |
| 3–4 | PRTG + Grafana Alerts angebunden |
| 5–6 | CheckMK angebunden, Deduplizierung getestet |
| 7–8 | Grafana Executive + Ops Dashboard live |

---

## Validierung pro Quelle

Für jede neu angebundene Quelle dieselbe Checkliste:

| # | Test | Erwartung |
|---|------|-----------|
| 1 | Test-Alert auslösen | Alert in Keep UI sichtbar |
| 2 | Severity = critical | Teams-Nachricht + ntfy-Push |
| 3 | Severity = warning | Teams-Nachricht + Jira-Ticket |
| 4 | Severity = info | Nur Teams (kein Jira, kein ntfy) |
| 5 | Gleichen Alert erneut auslösen | Kein zweites Jira-Ticket (Deduplizierung) |
| 6 | Alert auflösen | Recovery in Teams + Jira-Transition |
| 7 | Deep-Link | URL führt ins Original-Tool |
