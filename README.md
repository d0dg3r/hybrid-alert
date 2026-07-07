# Hybrid Alert — Konzept für zentrale Alarmierung

> **Status:** Konzept / Pitch — keine Umsetzung  
> **Zielgruppe:** Management, IT-Leitung, Operations  
> **Stand:** Juli 2026

## Das Problem in einem Satz

Wir betreiben **vier parallele Monitoring-Systeme** (PRTG, Zabbix, Grafana, CheckMK). Alerts kommen aus verschiedenen Kanälen, Tickets entstehen manuell oder gar nicht, und niemand hat **eine** verlässliche Übersicht über den Gesamtzustand der Infrastruktur.

## Die Lösung in einem Satz

Wir **ersetzen keine** Monitoring-Tools — wir bauen eine **schlanke, self-hosted Schicht** darüber, die Alerts bündelt, an Teams und Mobilgeräte sendet, automatisch Jira-Tickets erstellt und die wichtigsten KPIs auf **zwei** zentralen Dashboards zeigt.

---

## Executive Summary

| Frage | Antwort |
|-------|---------|
| **Was wollen wir erreichen?** | Eine zentrale Alarmierung, übersichtliche Darstellung der wichtigsten Daten, automatische Jira-Tickets, Benachrichtigung per Teams und Mobilgerät |
| **Was ersetzen wir?** | Nichts — PRTG, Zabbix, Grafana und CheckMK bleiben |
| **Was bauen wir neu?** | Alert-Hub + Grafana-Dashboards + Anbindungen (Webhooks) |
| **Laufende Lizenzkosten** | ~0 CHF (Open Source, self-hosted) |
| **Betriebssystem** | Rocky Linux, RHEL oder Fedora (Red-Hat-basiert) |
| **Eigene Android-App?** | Nein (Phase 1) — Teams-Mobile + ntfy reichen |
| **Zeithorizont** | Erster Nutzen in 2–3 Wochen (Pilot mit Zabbix) |

### Empfohlener Technologie-Stack

| Komponente | Tool | Kosten |
|------------|------|--------|
| Alert-Hub (Zentrale) | [Keep](https://github.com/keephq/keep) | 0 CHF |
| Dashboards | Grafana (neu aufsetzen) | 0 CHF |
| Teams-Benachrichtigung | Incoming Webhook | 0 CHF (M365) |
| Jira-Tickets | Jira Cloud REST API | vorhanden |
| Android-Push | [ntfy](https://ntfy.sh) (self-hosted) | 0 CHF |

**Fazit für die Entscheidung:** Maximaler Nutzen bei minimalem Budget. Keine Vendor-Lock-in-Lizenz, kein Big-Bang-Migrationsprojekt.

---

## Warum jetzt?

```mermaid
flowchart TB
  subgraph heute [Heute]
    PRTG1[PRTG Alerts]
    Zabbix1[Zabbix Alerts]
    Grafana1[Grafana Alerts]
    CheckMK1[CheckMK Alerts]
    PRTG1 --> Chaos[Verteilte Kanäle]
    Zabbix1 --> Chaos
    Grafana1 --> Chaos
    CheckMK1 --> Chaos
    Chaos --> Manuell[Manuelle Reaktion]
    Chaos --> KeinTicket[Kein oder doppeltes Jira-Ticket]
  end

  subgraph ziel [Ziel]
    PRTG2[PRTG]
    Zabbix2[Zabbix]
    Grafana2[Grafana]
    CheckMK2[CheckMK]
    Hub[Zentraler Alert-Hub]
    PRTG2 --> Hub
    Zabbix2 --> Hub
    Grafana2 --> Hub
    CheckMK2 --> Hub
    Hub --> Teams[Teams]
    Hub --> Jira[Jira Cloud]
    Hub --> Mobile[ntfy Push]
    Dash[Grafana Dashboards]
    PRTG2 -.-> Dash
    Zabbix2 -.-> Dash
    CheckMK2 -.-> Dash
  end
```

| Problem heute | Auswirkung | Lösung |
|---------------|------------|--------|
| Alerts aus 4 Systemen | On-Call verpasst Meldungen, Reaktionszeit steigt | Ein Kanal (Teams) + Push (ntfy) für alle Quellen |
| Kein einheitliches Format | Jira-Tickets fehlen oder werden doppelt angelegt | Normalisiertes Alert-Schema + Deduplizierung |
| Keine Management-Übersicht | Chef/Stakeholder fragen „Wie läuft's?“ — niemand hat eine Antwort in 30 Sekunden | Executive-Dashboard mit Top-10-KPIs |
| Vier Dashboard-Welten | Ops springt zwischen Tools | Ops-Dashboard + Deep-Links in Original-Tools |

---

## Was wir bewusst nicht tun

- **Keine Migration** von PRTG → Zabbix oder umgekehrt
- **Keine eigene Android-App** in Phase 1 (15–40k CHF Entwicklung)
- **Keine kommerzielle AIOps-Plattform** (BigPanda, Moogsoft, …) — 10k+ CHF/Jahr
- **Kein Kopieren aller Dashboards** — nur 2 neue: Executive + Ops

---

## Kernfunktionen

### 1. Zentrale Alarmierung

Alle vier Tools senden Alerts per **Webhook** an einen zentralen Hub (Keep). Der Hub:

- normalisiert das Format
- filtert nach Schweregrad (critical / warning / info)
- dedupliziert (gleicher Ausfall = ein Ticket, nicht fünfzig)
- routet an Teams, Jira und ntfy

→ Details: [docs/ARCHITEKTUR.md](docs/ARCHITEKTUR.md)

### 2. Automatische Jira-Tickets

Bei `critical` und `warning` wird automatisch ein Jira-Ticket erstellt. Bei Recovery (Alert gelöst) wird das Ticket geschlossen.

- Service-Account mit API-Token (kein persönlicher Account)
- Labels: `monitoring`, Quelle (`prtg`, `zabbix`, …)
- Deduplizierung über `fingerprint` verhindert Ticket-Flut

→ Details: [docs/JIRA.md](docs/JIRA.md)

### 3. Teams + Mobilgerät

- **Teams:** Incoming Webhook in Kanal `#monitoring-alerts` — alle Alerts sichtbar
- **Android:** ntfy-App abonniert Topic `ops-critical` — Push nur bei kritischen Alerts
- **Teams-Mobile** als Backup für On-Call

→ Details: [docs/BENACHRICHTIGUNGEN.md](docs/BENACHRICHTIGUNGEN.md)

### 4. Dashboards (wichtigste Daten)

Zwei Grafana-Dashboards, Daten **lesend** aus allen vier Welten:

| Dashboard | Zielgruppe | Inhalt |
|-----------|------------|--------|
| **Executive** | Management, Chef | 10–15 Panels: Verfügbarkeit, kritische Systeme, offene Incidents |
| **Ops** | IT-Operations | Detail: CPU, Disk, Backup, Netzwerk, Zertifikate |

Welche KPIs genau — wird in einem kurzen Workshop festgelegt (Vorlage: [docs/KPI-WORKSHOP.md](docs/KPI-WORKSHOP.md)).

---

## Phasenplan & Aufwand

| Phase | Dauer | Inhalt | Ergebnis |
|-------|-------|--------|----------|
| **1 — Quick Win** | 2–3 Wochen | Docker-Stack, Zabbix-Pilot, Teams + Jira | Erster Alert end-to-end durchgereicht |
| **2 — Vollanbindung** | 3–4 Wochen | PRTG, Grafana, CheckMK, Deduplizierung | Alle Quellen im Hub |
| **3 — Dashboards** | 2–3 Wochen | Grafana, KPI-Workshop, 2 Dashboards | Management-Übersicht live |
| **4 — Optional** | später | Eigene App, erweiterte Korrelation | Nur bei Bedarf |

→ Details: [docs/PHASENPLAN.md](docs/PHASENPLAN.md)

---

## Kostenvergleich

| Variante | Lizenz/Jahr | Entwicklung | Betrieb |
|----------|-------------|-------------|---------|
| **Empfohlen** (Keep + Grafana + ntfy) | 0 CHF | 1–2 Personentage Setup | Vorhandener Server |
| Grafana OnCall Cloud | Free Tier limitiert | Minimal | Gering |
| Kommerzielle AIOps | 10'000+ CHF | Minimal | SaaS |
| Eigene Android-App | 0 CHF | 15'000–40'000 CHF einmalig | Laufende Wartung |

---

## Risiken & Gegenmaßnahmen

| Risiko | Wahrscheinlichkeit | Gegenmaßnahme |
|--------|-------------------|---------------|
| Jira-Ticket-Flut | Mittel | Severity-Filter + fingerprint-Deduplizierung |
| Alert-Sturm (Host fällt aus → 50 Sensoren) | Hoch | Gruppierung pro Host im Hub |
| Vier Tools = vier Wartungswelten | Bereits Realität | Nur Alert-Export vereinheitlichen |
| Grafana-Lernkurve | Niedrig | Nur 2 Dashboards, Rest bleibt in Original-Tools |

---

## Entscheidungspunkte für Management

1. **Freigabe Phase 1** — Pilot mit Zabbix (geringes Risiko, schneller Nachweis)
2. **Jira-Projekt & Service-Account** — welches Projekt, welcher Issue-Typ (Incident)?
3. **Teams-Kanal** — wer hat Zugriff auf `#monitoring-alerts`?
4. **KPI-Workshop** — 1h Termin mit Ops + Management für Top-10-Liste
5. **On-Call-Regel** — wer bekommt `critical` nachts? (ntfy-Topic)

---

## Dokumentation

| Dokument | Inhalt |
|----------|--------|
| [docs/ARCHITEKTUR.md](docs/ARCHITEKTUR.md) | Technische Architektur, Datenfluss, Alert-Schema |
| [docs/INTEGRATIONEN.md](docs/INTEGRATIONEN.md) | Anbindung PRTG, Zabbix, Grafana, CheckMK |
| [docs/JIRA.md](docs/JIRA.md) | Ticket-Regeln, Deduplizierung, Auto-Resolve |
| [docs/BENACHRICHTIGUNGEN.md](docs/BENACHRICHTIGUNGEN.md) | Teams, ntfy, Android-Entscheidung |
| [docs/KPI-WORKSHOP.md](docs/KPI-WORKSHOP.md) | Workshop-Vorlage für Top-10-KPIs |
| [docs/PHASENPLAN.md](docs/PHASENPLAN.md) | Detaillierter Rollout-Plan |

---

## Nächster Schritt

Nach Freigabe von Phase 1:

1. Server/Docker-Host bereitstellen (Rocky Linux, RHEL oder Fedora)
2. Zabbix API-Token + Teams-Webhook + Jira Service-Account anlegen
3. Pilot: ein Test-Alert von Zabbix → Hub → Teams + Jira

**Geschätzter Aufwand bis erster sichtbarer Erfolg:** 2–3 Wochen, 1–2 Personentage.
