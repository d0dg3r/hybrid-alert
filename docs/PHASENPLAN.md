# Phasenplan — Rollout

> Teil des [Hybrid-Alert-Konzepts](../README.md) · Stand: Juli 2026

## Übersicht

| Phase | Dauer | Aufwand | Ergebnis |
|-------|-------|---------|----------|
| **1 — Quick Win** | 2–3 Wochen | 1–2 PT | Erster Alert end-to-end (Zabbix → Teams + Jira) |
| **2 — Vollanbindung** | 3–4 Wochen | 2–3 PT | Alle 4 Quellen im Hub |
| **3 — Dashboards** | 2–3 Wochen | 2–3 PT | Executive + Ops Dashboard live |
| **4 — Optional** | bei Bedarf | variabel | Eskalation, eigene App, Korrelation |

**Gesamt bis vollständiger Betrieb:** ca. 8–10 Wochen  
**Gesamtaufwand:** ca. 5–8 Personentage

---

## Phase 1 — Quick Win (2–3 Wochen)

### Ziel

Beweis, dass die Architektur funktioniert: **ein Alert von Zabbix durch die gesamte Kette**.

### Deliverables

| # | Deliverable | Verantwortlich |
|---|-------------|----------------|
| 1 | Docker-Host bereitgestellt (Rocky Linux / RHEL / Fedora) | IT-Infrastruktur |
| 2 | Keep + ntfy deployed (Docker Compose) | Ops |
| 3 | Zabbix-Provider in Keep verbunden | Ops |
| 4 | Teams-Webhook konfiguriert | Ops |
| 5 | Jira Service-Account + Workflows | Ops |
| 6 | Test-Alert end-to-end validiert | Ops |

### Woche-für-Woche

| Woche | Aufgabe | Status |
|-------|---------|--------|
| **W1** | Server/VM bereitstellen (Rocky Linux / RHEL / Fedora), Docker Engine + Compose Plugin installieren | ☐ |
| **W1** | Keep + ntfy deployen, UI erreichbar | ☐ |
| **W1** | Zabbix API-Token erstellen, Keep-Provider verbinden | ☐ |
| **W2** | Teams-Webhook einrichten, Test-Nachricht | ☐ |
| **W2** | Jira Service-Account, Workflows (create + resolve) | ☐ |
| **W2** | Test-Trigger in Zabbix → Validierung (Checkliste) | ☐ |
| **W3** | Puffer: Fehlerbehebung, Feintuning Severity-Mapping | ☐ |
| **W3** | Demo für Management / Go/No-Go Phase 2 | ☐ |

### Validierungs-Checkliste Phase 1

- [ ] Test-Alert (critical) → Keep UI
- [ ] Test-Alert (critical) → Teams-Nachricht
- [ ] Test-Alert (critical) → ntfy Push
- [ ] Test-Alert (critical) → Jira-Ticket erstellt
- [ ] Test-Alert (warning) → Teams + Jira (kein ntfy)
- [ ] Test-Alert (info) → nur Teams
- [ ] Alert auflösen → Recovery in Teams + Jira geschlossen
- [ ] Gleicher Alert 2× → kein doppeltes Jira-Ticket

### Go/No-Go Kriterien

| Kriterium | Go | No-Go |
|-----------|-----|-------|
| End-to-end in < 60 Sekunden | ✅ | Alert kommt nicht an |
| Jira-Ticket korrekt formatiert | ✅ | Felder fehlen / falsches Projekt |
| Kein doppeltes Ticket | ✅ | Deduplizierung funktioniert nicht |
| Teams-Nachricht lesbar | ✅ | Format unbrauchbar |

---

## Phase 2 — Vollanbindung (3–4 Wochen)

### Ziel

Alle vier Monitoring-Quellen senden Alerts an den Hub. Deduplizierung und Recovery funktionieren für alle.

### Deliverables

| # | Deliverable | Quelle |
|---|-------------|--------|
| 1 | PRTG HTTP Notification / Script | [INTEGRATIONEN.md](INTEGRATIONEN.md) |
| 2 | Grafana Contact Point Webhook | [INTEGRATIONEN.md](INTEGRATIONEN.md) |
| 3 | CheckMK Notification Script | [INTEGRATIONEN.md](INTEGRATIONEN.md) |
| 4 | Severity-Mapping für alle Quellen validiert | [ARCHITEKTUR.md](ARCHITEKTUR.md) |
| 5 | On-Call-Regeln dokumentiert | [BENACHRICHTIGUNGEN.md](BENACHRICHTIGUNGEN.md) |

### Woche-für-Woche

| Woche | Aufgabe | Status |
|-------|---------|--------|
| **W4** | PRTG Notification Template → Keep | ☐ |
| **W4** | Grafana Contact Point → Keep | ☐ |
| **W5** | CheckMK Notification Script → Keep | ☐ |
| **W5** | Severity-Mapping alle Quellen testen | ☐ |
| **W6** | Deduplizierung mit echten Alerts testen | ☐ |
| **W6** | On-Call-Regeln: wer bekommt ntfy wann? | ☐ |
| **W7** | Puffer: Fehlerbehebung, Alert-Sturm-Szenario | ☐ |
| **W7** | Go/No-Go Phase 3 | ☐ |

### Parallel: KPI-Workshop terminieren

Phase 3 braucht die Top-10-Liste → Workshop in W4/W5 einplanen ([KPI-WORKSHOP.md](KPI-WORKSHOP.md)).

---

## Phase 3 — Dashboards (2–3 Wochen)

### Ziel

Zwei Grafana-Dashboards live: Executive (Management) + Ops (Detail).

### Voraussetzungen

- [ ] KPI-Workshop abgeschlossen, Top-10-Listen final
- [ ] Grafana deployed (Docker, neben Keep)
- [ ] Datasources konfiguriert (Zabbix, PRTG, CheckMK)

### Woche-für-Woche

| Woche | Aufgabe | Status |
|-------|---------|--------|
| **W7** | Grafana deployen, Datasources einrichten | ☐ |
| **W8** | Executive Dashboard (10–15 Panels) | ☐ |
| **W8** | Ops Dashboard (15–25 Panels) | ☐ |
| **W9** | Deep-Links zu Original-Tools einbauen | ☐ |
| **W9** | Management-Demo mit echten Daten | ☐ |
| **W10** | Feedback einarbeiten, Go-Live Dashboards | ☐ |

---

## Phase 4 — Optional (bei Bedarf)

Diese Punkte werden **nicht** in Phase 1–3 umgesetzt. Erst prüfen, ob der Bedarf nach 4–8 Wochen Betrieb wirklich besteht.

| Feature | Trigger | Aufwand |
|---------|---------|---------|
| **Eskalation** (15 min ohne Acknowledge → 2. On-Call) | On-Call verpasst regelmäßig Alerts | 2–3 PT |
| **Host-Gruppierung** (50 Sensoren = 1 Ticket) | Jira-Ticket-Flut bei Host-Ausfall | 1–2 PT |
| **Eigene Android-App** | ntfy + Teams reichen nicht | 4–8 Wochen |
| **Korrelation** (3 Alerts gleicher Host = Major Incident) | Zu viele einzelne Tickets | 2–3 PT |
| **High Availability** (Keep-Cluster) | Hub-Ausfall = keine Alerts | 3–5 PT |
| **SSO/LDAP** für Keep | Mehr als 5 Nutzer der Keep-UI | 1–2 PT |

---

## Gesamt-Timeline

```mermaid
gantt
  title Hybrid Alert Rollout
  dateFormat YYYY-MM-DD
  axisFormat %b %d

  section Phase1
    Server + Docker           :p1a, 2026-07-14, 5d
    Keep + ntfy deploy        :p1b, after p1a, 3d
    Zabbix Pilot              :p1c, after p1b, 7d
    Teams + Jira              :p1d, after p1b, 7d
    Validierung + Demo        :p1e, after p1c, 5d

  section Phase2
    PRTG Anbindung            :p2a, after p1e, 7d
    Grafana Alerts            :p2b, after p1e, 5d
    CheckMK Script            :p2c, after p1e, 7d
    Deduplizierung + OnCall   :p2d, after p2c, 7d

  section Phase3
    KPI Workshop              :p3a, 2026-08-04, 1d
    Grafana + Datasources     :p3b, after p2d, 5d
    Executive Dashboard       :p3c, after p3b, 5d
    Ops Dashboard             :p3d, after p3b, 5d
    Management Demo           :p3e, after p3d, 3d
```

---

## Rollen & Verantwortlichkeiten

| Rolle | Phase 1 | Phase 2 | Phase 3 |
|-------|---------|---------|---------|
| **IT-Infrastruktur** | Server/VM (Rocky Linux / RHEL / Fedora), Docker, Netzwerk, firewalld | Firewall-Regeln für Webhooks | Grafana-Host |
| **Ops Engineer** | Keep, Zabbix, Teams, Jira | PRTG, Grafana, CheckMK | Dashboards bauen |
| **IT-Leitung** | Go/No-Go | Go/No-Go | Management-Demo |
| **Management** | — | KPI-Workshop | Dashboard-Feedback |

---

## Budget

| Posten | Kosten |
|--------|--------|
| Software-Lizenzen | 0 CHF (alles Open Source) |
| Server/VM | Vorhanden (Rocky Linux / RHEL / Fedora, kein Zusatzkauf) |
| Personentage (5–8 PT) | Intern |
| Jira Cloud | Bereits vorhanden |
| Microsoft Teams | Bereits vorhanden (M365) |
| ntfy Android App | 0 CHF |
| **Gesamt Zusatzkosten** | **0 CHF** |

---

## Erfolgskriterien (nach 3 Monaten Betrieb)

| Metrik | Ziel |
|--------|------|
| Mean Time to Detect (MTTD) | < 5 Minuten (vorher: unbekannt/variabel) |
| Alerts mit Jira-Ticket | > 90 % der critical/warning |
| Doppelte Jira-Tickets | < 5 % |
| Management kann Status in 30 Sek. abfragen | Ja (Executive Dashboard) |
| On-Call reagiert auf critical | < 15 Minuten |
