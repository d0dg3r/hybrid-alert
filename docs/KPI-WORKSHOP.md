# KPI-Workshop — Top-10 Metriken definieren

> Teil des [Hybrid-Alert-Konzepts](../README.md) · Stand: Juli 2026

## Ziel

In einem **1-stündigen Workshop** mit Ops und Management die wichtigsten KPIs festlegen, die auf zwei Grafana-Dashboards erscheinen.

**Ergebnis:** Eine priorisierte Top-10-Liste + Zuordnung zu Executive- vs. Ops-Dashboard.

---

## Workshop-Agenda (60 Minuten)

| Zeit | Thema | Ergebnis |
|------|-------|----------|
| 0–10 min | Rückblick: Welche Alerts haben in den letzten 3 Monaten wirklich gestört? | Liste der „echten" Incidents |
| 10–25 min | Brainstorming: Was muss Management in 30 Sekunden sehen? | Executive-Kandidaten |
| 25–40 min | Brainstorming: Was braucht Ops im Alltag? | Ops-Kandidaten |
| 40–50 min | Priorisierung: Top-10 je Dashboard | Finale Liste |
| 50–60 min | Datenquelle je KPI klären (PRTG/Zabbix/Grafana/CheckMK) | Umsetzungs-Matrix |

### Teilnehmer (empfohlen)

- IT-Leitung / Chef (Executive-Perspektive)
- 2–3 Ops-Engineers (Detail-Perspektive)
- Optional: Fachbereich mit kritischen Systemen

---

## Methode: Incident-Review

Vor dem Workshop: Aus allen vier Tools die Alerts der letzten 3 Monate exportieren.

Fragen pro Incident:

1. Hat dieser Alert zu einem **echten Eingriff** geführt?
2. Wie lange bis zur Reaktion?
3. Wäre er auf einem **zentralen Dashboard** früher aufgefallen?
4. Aus welchem Tool kam er?

→ Alerts, die niemanden gestört haben, kommen **nicht** aufs Dashboard.

---

## Kandidaten-Katalog

### Kategorie: Verfügbarkeit

| # | KPI | Executive | Ops | Typische Quelle |
|---|-----|-----------|-----|-----------------|
| 1 | Verfügbarkeit kritischer Server (%) | ✅ | ✅ | Zabbix / CheckMK |
| 2 | Website/API Response Time | ✅ | ✅ | PRTG / Grafana |
| 3 | VPN/Netzwerk-Uplink Status | ✅ | ✅ | PRTG |
| 4 | Anzahl aktiver Incidents (offene Jira-Tickets) | ✅ | — | Jira (via Keep) |

### Kategorie: Kapazität

| # | KPI | Executive | Ops | Typische Quelle |
|---|-----|-----------|-----|-----------------|
| 5 | Disk-Auslastung kritischer Server (Top 5) | — | ✅ | Zabbix / CheckMK |
| 6 | CPU/RAM Trends (7-Tage) | — | ✅ | Zabbix / Grafana |
| 7 | Speicherplatz-Prognose („läuft voll in X Tagen") | ✅ | ✅ | Zabbix |

### Kategorie: Backup & Recovery

| # | KPI | Executive | Ops | Typische Quelle |
|---|-----|-----------|-----|-----------------|
| 8 | Backup-Status (letzter Lauf OK/FAIL) | ✅ | ✅ | CheckMK / Zabbix |
| 9 | Letzter erfolgreicher Backup (Zeitstempel) | — | ✅ | CheckMK |

### Kategorie: Sicherheit

| # | KPI | Executive | Ops | Typische Quelle |
|---|-----|-----------|-----|-----------------|
| 10 | SSL/TLS-Zertifikat-Ablauf (< 30 Tage) | ✅ | ✅ | CheckMK / PRTG |
| 11 | Fehlgeschlagene Login-Versuche (Trend) | — | ✅ | Grafana / Zabbix |

### Kategorie: Netzwerk

| # | KPI | Executive | Ops | Typische Quelle |
|---|-----|-----------|-----|-----------------|
| 12 | Interface-Auslastung (Uplinks) | — | ✅ | PRTG |
| 13 | Latenz/Paketverlust (Standorte) | ✅ | ✅ | PRTG |

---

## Dashboard-Konzept

### Executive Dashboard (Management)

**Zielgruppe:** Chef, IT-Leitung  
**Frage:** „Läuft alles?" — Antwort in 30 Sekunden  
**Panels:** 10–15 (nicht mehr!)

```
┌──────────────────────────────────────────────────────┐
│  HYBRID ALERT — Executive Overview                   │
├──────────────┬──────────────┬────────────────────────┤
│ Verfügbarkeit│ Offene       │ Backup-Status          │
│ 99.2%  🟢   │ Incidents: 2 │ 12/12 OK  🟢          │
├──────────────┴──────────────┴────────────────────────┤
│ Kritische Systeme                                    │
│ ┌────────┬────────┬────────┬────────┐                 │
│ │Webshop │ERP     │VPN     │Mail    │                │
│ │  🟢   │  🟢   │  🔴   │  🟢   │                │
│ └────────┴────────┴────────┴────────┘                 │
├──────────────────────────────────────────────────────┤
│ Zertifikate (< 30 Tage)          │ Disk-Prognose     │
│ 2 auslaufend  🟡                 │ server03: 14d 🟡  │
├──────────────────────────────────────────────────────┤
│ Alert-Trend (7 Tage)                                 │
│ ▁▂▁▃▅▂▁ — critical: 3, warning: 12                  │
└──────────────────────────────────────────────────────┘
```

### Ops Dashboard (Operations)

**Zielgruppe:** IT-Operations, On-Call  
**Frage:** „Was muss ich jetzt tun?" — Detail + Deep-Links  
**Panels:** 15–25

```
┌──────────────────────────────────────────────────────┐
│  HYBRID ALERT — Operations                           │
├──────────────────────────────────────────────────────┤
│ Aktive Alerts (alle Quellen)                         │
│ SOURCE   │ SEVERITY │ HOST        │ SERVICE │ AGE   │
│ zabbix   │ critical │ server03    │ Disk /  │ 12m   │
│ prtg     │ warning  │ fw-01       │ Ping    │ 45m   │
│ checkmk  │ warning  │ db-02       │ MySQL   │ 1h    │
├──────────────────────────────────────────────────────┤
│ CPU Top 5          │ Disk Top 5       │ RAM Top 5   │
│ server03: 95%  🔴 │ server03: 97% 🔴 │ ...         │
├──────────────────────────────────────────────────────┤
│ Netzwerk (PRTG)    │ Backup (CheckMK)  │ Certs      │
│ Uplink-1: 45%      │ OK: 12 FAIL: 0   │ 2 < 30d   │
└──────────────────────────────────────────────────────┘
```

Jedes Panel hat einen **Deep-Link** ins Original-Tool (PRTG-Sensor, Zabbix-Trigger, etc.).

---

## Workshop-Arbeitsblatt

Zum Ausfüllen im Workshop — Ergebnis hier eintragen:

### Executive Dashboard — Top 10

| Prio | KPI | Quelle (PRTG/Zabbix/Grafana/CheckMK) | Panel-Typ | Entschieden? |
|------|-----|--------------------------------------|-----------|--------------|
| 1 | | | | ☐ |
| 2 | | | | ☐ |
| 3 | | | | ☐ |
| 4 | | | | ☐ |
| 5 | | | | ☐ |
| 6 | | | | ☐ |
| 7 | | | | ☐ |
| 8 | | | | ☐ |
| 9 | | | | ☐ |
| 10 | | | | ☐ |

### Ops Dashboard — Top 10

| Prio | KPI | Quelle | Panel-Typ | Entschieden? |
|------|-----|--------|-----------|--------------|
| 1 | | | | ☐ |
| 2 | | | | ☐ |
| 3 | | | | ☐ |
| 4 | | | | ☐ |
| 5 | | | | ☐ |
| 6 | | | | ☐ |
| 7 | | | | ☐ |
| 8 | | | | ☐ |
| 9 | | | | ☐ |
| 10 | | | | ☐ |

### Kritische Systeme (für Ampel-Panel)

| System | Host/URL | Quelle | Owner |
|--------|----------|--------|-------|
| | | | |
| | | | |
| | | | |
| | | | |

---

## Grafana-Datasources (Referenz)

| Quelle | Grafana-Plugin | Typ | Schwierigkeit |
|--------|---------------|-----|---------------|
| Zabbix | alexanderzobnin-zabbix-app | Offiziell | Niedrig |
| PRTG | JSON API / PRTG-Plugin | Community | Mittel |
| CheckMK | checkmk-datasource | Community | Mittel |
| Prometheus/Loki | Built-in | Offiziell | Niedrig (falls vorhanden) |
| Jira (offene Incidents) | JSON API via Keep | Custom | Mittel |

---

## Was wir bewusst NICHT aufs Dashboard packen

- Alle 400 bestehenden Dashboards replizieren
- Historische Daten > 90 Tage (Executive braucht Trends, keine Archive)
- Debug-Level-Metriken (Ops findet die im Original-Tool via Deep-Link)
- Alerts mit Severity `info` (nur in Keep UI / Teams, nicht auf Dashboard)

---

## Nächster Schritt nach Workshop

1. Top-10-Listen finalisieren (dieses Dokument aktualisieren)
2. Pro KPI: Datasource + Query identifizieren
3. Grafana deployen + 2 Dashboards bauen (Phase 3)
4. Management-Demo mit echten Daten
