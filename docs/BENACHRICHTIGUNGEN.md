# Benachrichtigungen — Teams, ntfy, Android

> Teil des [Hybrid-Alert-Konzepts](../README.md) · Stand: Juli 2026

## Übersicht

| Kanal | Zielgruppe | Wann | Kosten | Aufwand |
|-------|------------|------|--------|---------|
| **Microsoft Teams** | Alle (Ops + Management) | Jeder Alert | 0 CHF | < 1 Stunde |
| **ntfy Push** | On-Call (Android) | Nur `critical` | 0 CHF | < 2 Stunden |
| **Teams Mobile** | On-Call (Backup) | Jeder Alert | 0 CHF | 0 (App vorhanden) |
| **Eigene Android-App** | — | — | 15–40k CHF | 4–8 Wochen |

**Empfehlung:** Teams + ntfy. Keine eigene App in Phase 1.

---

## Microsoft Teams

### Warum Teams?

- Bereits im Einsatz (M365)
- Incoming Webhook — kein Bot, kein Azure AD App Registration nötig
- Mobile App vorhanden (Backup für On-Call)
- Adaptive Cards für formatierte Alerts

### Einrichtung

1. Teams-Kanal erstellen: `#monitoring-alerts`
2. Kanal → Connectors → **Incoming Webhook** → URL kopieren
3. URL als Secret in Keep hinterlegen
4. Keep-Workflow: bei jedem Alert → POST an Webhook

### Nachrichtenformat (Adaptive Card)

```
┌─────────────────────────────────────────┐
│ 🔴 CRITICAL — [zabbix]                  │
│                                         │
│ Disk space low on server01              │
│ Host: server01.example.com              │
│ Service: Disk /                         │
│                                         │
│ Free space below 5% (2.1 GB remaining)  │
│                                         │
│ [Zabbix öffnen]  [Jira OPS-1234]        │
└─────────────────────────────────────────┘
```

### Severity-Farben

| Severity | Icon | Farbe |
|----------|------|-------|
| `critical` | 🔴 | Rot |
| `warning` | 🟡 | Gelb |
| `info` | 🔵 | Blau |
| `resolved` | ✅ | Grün |

### Zugriffskontrolle

| Wer | Zugriff | Begründung |
|-----|---------|------------|
| IT-Operations | Lesen + Reagieren | Primäre Zielgruppe |
| IT-Leitung | Lesen | Überblick |
| Management | Optional (nur Executive-Summary) | KPI-Workshop entscheidet |
| Externe | Nein | Kein Zugriff auf interne Alerts |

---

## ntfy — Android Push ohne eigene App

### Warum ntfy?

- **Open Source**, self-hosted — 0 CHF
- Offizielle **Android-App** (Play Store + F-Droid)
- Kein App-Store-Entwicklung, kein Code, keine Wartung
- Topic-basiert: On-Call abonniert `ops-critical`

### Architektur

```mermaid
flowchart LR
  Hub[Keep Alert-Hub] -->|POST /ops-critical| Ntfy[ntfy Server]
  Ntfy -->|Push| App[ntfy Android App]
  App --> OnCall[On-Call Person]
```

### Einrichtung

1. ntfy als Docker-Container deployen (Port 80)
2. Topic `ops-critical` mit Zugangsschutz (Token) konfigurieren
3. On-Call installiert ntfy-App, abonniert `ops-critical` mit Token
4. Keep-Workflow: bei `severity == critical` → POST an ntfy

### Push-Nachricht (Beispiel)

```
🔴 CRITICAL [zabbix]
Disk space low — server01.example.com
Free space below 5%
```

Kurz und lesbar auf dem Sperrbildschirm — Details in Teams oder Jira.

### On-Call-Regeln

| Frage | Empfehlung |
|-------|------------|
| Wer bekommt ntfy? | On-Call-Rotation (1 Person pro Woche) |
| Welche Severity? | Nur `critical` |
| Was nachts? | ntfy mit hoher Priorität + Sound |
| Was tagsüber? | Teams reicht meist — ntfy als Backup |

---

## Warum keine eigene Android-App?

| Aspekt | ntfy + Teams | Eigene App |
|--------|-------------|------------|
| Entwicklung | 0 Stunden | 4–8 Wochen |
| Kosten | 0 CHF | 15'000–40'000 CHF |
| Wartung | 0 (ntfy-Team) | Laufend (Updates, OS-Kompatibilität) |
| App-Store | ntfy bereits dort | Eigenes Listing nötig |
| Features | Push, Topics, Priorität | Alles selbst bauen |
| Abdeckung | ~95 % des Bedarfs | 100 %, aber teuer |

### Wann eine eigene App sinnvoll wäre (Phase 4+)

- Acknowledge/Eskalation direkt aus der App
- Integration mit interner Telefonie/Paging
- Custom UI mit Firmen-Branding
- Offline-Queue für Alerts

→ Erst prüfen, ob ntfy + Teams diesen Bedarf nicht bereits decken.

---

## Benachrichtigungs-Matrix

| Event | Teams | ntfy | Jira |
|-------|-------|------|------|
| Alert `critical` firing | ✅ | ✅ | ✅ Ticket erstellen |
| Alert `warning` firing | ✅ | ❌ | ✅ Ticket erstellen |
| Alert `info` firing | ✅ | ❌ | ❌ |
| Alert resolved (critical) | ✅ „Resolved" | ❌ | ✅ Ticket schließen |
| Alert resolved (warning) | ✅ „Resolved" | ❌ | ✅ Ticket schließen |
| Deduplizierung (Repeat) | ✅ Kommentar | ❌ | ✅ Kommentar |
| Alert-Sturm (50× gleicher Host) | ✅ (kann laut werden) | ✅ (nur 1× critical) | ⚠️ siehe JIRA.md |

---

## Eskalation (Phase 4+, optional)

Falls ntfy + Teams nicht reichen:

```mermaid
flowchart TD
  Alert[Alert critical] --> T1[Teams + ntfy]
  T1 --> Wait{Acknowledged in 15 min?}
  Wait -->|Ja| Done[Erledigt]
  Wait -->|Nein| T2[Eskalation: 2. On-Call]
  T2 --> Wait2{Acknowledged in 15 min?}
  Wait2 -->|Nein| T3[Eskalation: IT-Leitung]
```

Dafür bietet Keep (oder Grafana OnCall) On-Call-Schedules — erst relevant, wenn das Basis-Routing stabil läuft.
