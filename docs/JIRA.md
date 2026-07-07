# Jira Cloud — Automatische Ticket-Erstellung

> Teil des [Hybrid-Alert-Konzepts](../README.md) · Stand: Juli 2026

## Ziel

Jeder relevante Alert (`critical` oder `warning`) erzeugt **automatisch** ein Jira-Ticket. Bei Recovery wird das Ticket geschlossen. Doppelte Tickets für denselben Ausfall werden verhindert.

---

## Regeln

### 1. Wann wird ein Ticket erstellt?

| Severity | Jira-Ticket? | Teams? | ntfy Push? |
|----------|-------------|--------|------------|
| `critical` | Ja | Ja | Ja |
| `warning` | Ja | Ja | Nein |
| `info` | Nein | Ja | Nein |

### 2. Deduplizierung

```
Gleicher fingerprint innerhalb von 4 Stunden → kein neues Ticket
```

Stattdessen:
- Kommentar am bestehenden Ticket: „Alert erneut ausgelöst um {timestamp}“
- Oder: Status bleibt unverändert (kein Spam)

**Fingerprint-Format:** `{source}-{host}-{service_normalized}`

Beispiel: Alert `zabbix-server01-disk-usage` feuert 3× in 2 Stunden → **1 Ticket**, 2 Kommentare.

### 3. Auto-Resolve bei Recovery

Wenn die Quelle `status: resolved` sendet:

1. Bestehendes Ticket wird auf **Resolved** / **Done** transitioniert
2. Kommentar: „Alert automatisch gelöst um {timestamp}“
3. Teams-Nachricht: „✅ Resolved: {title} auf {host}“

Voraussetzung: Das Ticket wurde beim ersten `firing` erstellt und die `ticket_id` ist im Alert gespeichert (Keep-Enrichment).

### 4. Alert-Sturm (viele Sensoren, ein Host)

Wenn ein Host ausfällt und 50 Sensoren alarmieren:

**Option A (empfohlen, Phase 1):** Deduplizierung pro `fingerprint` — 50 verschiedene Services = 50 Tickets (akzeptabel bei warning-Filter)

**Option B (Phase 4+):** Gruppierung pro Host — 1 Major-Incident-Ticket mit 50 Kommentaren

→ Für Phase 1 reicht Option A + Severity-Filter. Alert-Stürme betreffen meist `critical` auf Host-Ebene (Ping/Agent down) — das ist ein fingerprint.

---

## Jira-Konfiguration

### Service-Account

| Einstellung | Wert |
|-------------|------|
| Account-Typ | Atlassian Service Account (kein persönlicher User) |
| Authentifizierung | API-Token |
| Berechtigung | Create Issues, Transition Issues, Add Comments im Zielprojekt |

### Ticket-Felder

| Feld | Wert / Quelle |
|------|---------------|
| **Project** | z. B. `OPS` (festlegen vor Rollout) |
| **Issue Type** | `Incident` (oder `Task` — abstimmen mit Ops) |
| **Summary** | `[{source}] {title} — {host}` |
| **Description** | Alert-Details als JSON + Deep-Link |
| **Priority** | `critical` → Highest, `warning` → High |
| **Labels** | `monitoring`, `{source}` (z. B. `zabbix`) |
| **Components** | Optional: nach Host-Gruppe |

### Beispiel-Ticket

```
OPS-1234  [zabbix] Disk space low — server01.example.com

Labels: monitoring, zabbix
Priority: Highest
Status: Open

Description:
Automatisch erstellt von Hybrid-Alert (Keep).

Host:     server01.example.com
Service:  Disk /
Severity: critical
Message:  Free space below 5% (2.1 GB remaining)

Original-Alert: https://zabbix.example.com/tr_events.php?triggerid=...
```

---

## Keep-Workflow (Konzept)

Keep nutzt YAML-Workflows für die Automatisierung. Zwei Workflows:

### Workflow 1: Ticket erstellen

```yaml
workflow:
  id: jira-create-on-alert
  name: Jira Ticket bei Alert
  triggers:
    - type: alert
      cel: status == "firing" && (severity == "critical" || severity == "warning")
  actions:
    - name: create-jira-ticket
      if: "not '{{ alert.ticket_id }}'"
      provider:
        type: jira
        config: "{{ providers.JiraCloud }}"
        with:
          board_name: "OPS"
          issue_type: Incident
          summary: "[{{ alert.source }}] {{ alert.name }} — {{ alert.service }}"
          description: |
            Automatisch erstellt von Hybrid-Alert.

            Host: {{ alert.service }}
            Severity: {{ alert.severity }}
            Message: {{ alert.description }}

            {code:json}
            {{ alert }}
            {code}
          labels:
            - monitoring
            - "{{ alert.source }}"
          enrich_alert:
            - key: ticket_id
              value: results.issue.key
            - key: ticket_url
              value: results.ticket_url
```

### Workflow 2: Ticket schließen bei Recovery

```yaml
workflow:
  id: jira-resolve-on-recovery
  name: Jira Ticket schließen bei Recovery
  triggers:
    - type: alert
      cel: status == "resolved"
  actions:
    - name: resolve-jira-ticket
      if: "'{{ alert.ticket_id }}'"
      provider:
        type: jira
        config: "{{ providers.JiraCloud }}"
        with:
          issue_id: "{{ alert.ticket_id }}"
          transition_to: Done
          description: |
            Alert automatisch gelöst.

            Gelöst um: {{ alert.lastReceived }}
```

> Diese Workflows sind **Konzept-Vorlagen** — die exakte Syntax wird bei der Umsetzung an die Keep-Version angepasst.

---

## Entscheidungspunkte (vor Rollout klären)

| Frage | Optionen | Empfehlung |
|-------|----------|------------|
| Welches Jira-Projekt? | OPS, INFRA, SRE, … | Mit Ops abstimmen |
| Issue Type? | Incident, Bug, Task | **Incident** für Alerts |
| Wer ist Assignee? | Service-Account, On-Call-Rotation, unassigned | Unassigned + Label `monitoring` |
| SLA / Priority-Mapping? | Jira-Priorities an severity koppeln | critical → Highest, warning → High |
| Was bei info-Alerts? | Ignorieren / nur Teams | Nur Teams, kein Ticket |

---

## Risiko: Ticket-Flut

| Szenario | Ohne Schutz | Mit Schutz |
|----------|-------------|------------|
| 1 Sensor, 3× in 2h | 3 Tickets | 1 Ticket + 2 Kommentare |
| Host down, 50 Sensoren | 50 Tickets | 50 Tickets (Phase 1) → 1 Ticket (Phase 4) |
| Nightly backup warning | 365 Tickets/Jahr | 1 Ticket/Tag max (Deduplizierung) |

**Empfehlung:** Severity-Filter (`nur warning+`) und fingerprint-Deduplizierung vor Go-Live testen mit echten Alerts aus Zabbix.
