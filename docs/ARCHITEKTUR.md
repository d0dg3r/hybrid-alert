# Architektur — Zentrale Alarmierung

> Teil des [Hybrid-Alert-Konzepts](../README.md) · Stand: Juli 2026

## Design-Prinzipien

1. **Bestehende Tools bleiben** — PRTG, Zabbix, Grafana und CheckMK werden nicht abgelöst
2. **Nur Alert-Routing zentralisieren** — Checks und Detail-Dashboards bleiben in den Original-Tools
3. **Self-hosted, Open Source** — keine laufenden Lizenzkosten
4. **Schrittweise Einführung** — Pilot mit einem Tool, dann Erweiterung

---

## Gesamtarchitektur

```mermaid
flowchart LR
  subgraph sources [Monitoring-Quellen]
    PRTG[PRTG]
    Zabbix[Zabbix]
    GrafanaSrc[Grafana Alerts]
    CheckMK[CheckMK]
  end

  subgraph hub [Self-Hosted Stack]
    AlertHub[Keep Alert-Hub]
    GrafanaDash[Grafana Dashboards]
    Ntfy[ntfy Push-Server]
  end

  subgraph notify [Ausgänge]
    Teams[Microsoft Teams]
    Jira[Jira Cloud]
    Android[ntfy Android App]
  end

  PRTG -->|Webhook JSON| AlertHub
  Zabbix -->|Webhook JSON| AlertHub
  GrafanaSrc -->|Webhook JSON| AlertHub
  CheckMK -->|Script Webhook| AlertHub

  AlertHub --> Teams
  AlertHub --> Jira
  AlertHub --> Ntfy
  Ntfy --> Android

  PRTG -.->|API / Plugin| GrafanaDash
  Zabbix -.->|Datasource| GrafanaDash
  CheckMK -.->|Datasource| GrafanaDash
  GrafanaSrc -.->|intern| GrafanaDash
```

---

## Komponenten

### Keep — Alert-Hub

[Keep](https://github.com/keephq/keep) ist eine Open-Source AIOps-Plattform für Alert-Management.

| Eigenschaft | Details |
|-------------|---------|
| **Rolle** | Zentraler Empfänger aller Alerts, Routing, Deduplizierung, Workflows |
| **Deployment** | Docker Compose (3 Services: Backend, Frontend, WebSocket) |
| **Datenbank** | SQLite (Pilot) oder PostgreSQL (Produktion) |
| **UI** | Web-Oberfläche auf Port 3000 — Alert-Übersicht, Workflow-Konfiguration |
| **API** | REST auf Port 8080 — Webhook-Empfang |

**Warum Keep und kein Eigenbau?**

- Native Provider für Zabbix, Grafana, Jira, Teams (via Webhook)
- Workflow-Engine mit Bedingungen (CEL): „nur critical → Jira“
- Deduplizierung und Alert-Enrichment eingebaut
- ~0 Zeilen Eigencode für den Kern

**Alternative:** Minimaler eigener Webhook-Service (~300–500 Zeilen Python/Go). Nur sinnvoll, wenn Keep aus Policy-Gründen nicht erlaubt ist.

### Grafana — Dashboard-Schicht

| Eigenschaft | Details |
|-------------|---------|
| **Rolle** | Single Pane of Glass — lesende Darstellung der wichtigsten KPIs |
| **Deployment** | Docker, Port 3001 (neben Keep) |
| **Datenquellen** | Zabbix-Plugin, PRTG-API, CheckMK-Datasource, Prometheus/Loki |
| **Dashboards** | 2 Stück: Executive (Management) + Ops (Detail) |

Grafana wird heute bei uns kaum genutzt — aber es ist die günstigste Möglichkeit, Daten aus vier Welten in **einer** Oberfläche zu zeigen, ohne Dashboards zu migrieren.

### ntfy — Push-Benachrichtigung

| Eigenschaft | Details |
|-------------|---------|
| **Rolle** | Push an Android-Geräte ohne eigene App |
| **Deployment** | Docker, Port 80/443 |
| **Kosten** | 0 CHF — Open Source |
| **App** | Offizielle ntfy-App (Play Store / F-Droid) |

---

## Datenfluss: Ein Alert von Quelle bis Ticket

```mermaid
sequenceDiagram
  participant Z as Zabbix
  participant K as Keep Hub
  participant T as Teams
  participant J as Jira Cloud
  participant N as ntfy

  Z->>K: POST Webhook (Problem detected)
  K->>K: Normalisieren + Deduplizieren
  alt severity = critical oder warning
    K->>J: REST API — Issue erstellen
    J-->>K: ticket_id (z.B. OPS-1234)
  end
  K->>T: Incoming Webhook — Adaptive Card
  alt severity = critical
    K->>N: POST /ops-critical
  end
  Note over Z,K: Später: Problem resolved
  Z->>K: POST Webhook (Problem resolved)
  K->>J: Transition → Resolved
  K->>T: Recovery-Nachricht
```

---

## Einheitliches Alert-Schema

Alle vier Quellen liefern (direkt oder via Mapping im Hub) dasselbe JSON-Format:

```json
{
  "source": "prtg",
  "severity": "critical",
  "title": "Disk space low on server01",
  "host": "server01.example.com",
  "service": "Disk C:",
  "message": "Free space below 5% (2.1 GB remaining)",
  "url": "https://prtg.example.com/sensor.htm?id=12345",
  "fingerprint": "prtg-server01-disk-c",
  "status": "firing"
}
```

### Felder

| Feld | Typ | Pflicht | Beschreibung |
|------|-----|---------|--------------|
| `source` | enum | ja | `prtg`, `zabbix`, `grafana`, `checkmk` |
| `severity` | enum | ja | `critical`, `warning`, `info` |
| `title` | string | ja | Kurzbeschreibung für Teams/Jira |
| `host` | string | ja | Betroffener Host/Server |
| `service` | string | nein | Sensor/Check/Service-Name |
| `message` | string | nein | Detailtext |
| `url` | string | nein | Deep-Link ins Original-Tool |
| `fingerprint` | string | ja | Stabile ID für Deduplizierung |
| `status` | enum | ja | `firing` (Problem) oder `resolved` (gelöst) |

### Severity-Mapping

| Quelle | Original | → Unser Schema |
|--------|----------|----------------|
| PRTG | Down / Down (Acknowledged) | `critical` |
| PRTG | Warning | `warning` |
| PRTG | Up / Paused | `info` / kein Alert |
| Zabbix | Disaster / High | `critical` |
| Zabbix | Average / Warning | `warning` |
| Zabbix | Information / Not classified | `info` |
| Grafana | critical | `critical` |
| Grafana | warning | `warning` |
| Grafana | info | `info` |
| CheckMK | CRIT | `critical` |
| CheckMK | WARN | `warning` |
| CheckMK | OK / UNKNOWN | `info` / kein Alert |

### Fingerprint-Regeln

Der `fingerprint` verhindert doppelte Jira-Tickets für denselben Ausfall:

```
fingerprint = {source}-{host}-{service_normalized}
```

Beispiele:
- `zabbix-server01-cpu-usage`
- `prtg-fw01-ping`
- `checkmk-db02-mysql-status`

**Deduplizierungsfenster:** 4 Stunden (konfigurierbar). Gleicher fingerprint innerhalb des Fensters → kein neues Ticket, nur Kommentar.

---

## Infrastruktur-Anforderungen

### Server (Docker-Host)

| Ressource | Minimum | Empfohlen |
|-----------|---------|-----------|
| CPU | 2 vCPU | 4 vCPU |
| RAM | 4 GB | 8 GB |
| Disk | 20 GB | 50 GB |
| OS | Red-Hat-basiert | **Rocky Linux 9** (alternativ: RHEL 9, Fedora 40+) |

**Betriebssystem:** Es wird kein Ubuntu eingesetzt. Zielplattform sind **Red-Hat-basierte Distributionen** — bevorzugt **Rocky Linux** (RHEL-kompatibel, ohne Subscription), alternativ **RHEL** (mit Support-Vertrag) oder **Fedora** (für Test-/Lab-Umgebungen).

| Distribution | Einsatz | Paketmanager |
|--------------|---------|--------------|
| **Rocky Linux 9** | Produktion (empfohlen) | `dnf` |
| **RHEL 9** | Produktion (mit Red-Hat-Support) | `dnf` |
| **Fedora 40+** | Test, Entwicklung, Pilot | `dnf` |

### Docker auf Red-Hat-basierten Systemen

| Schritt | Befehl / Hinweis |
|---------|------------------|
| Docker Engine installieren | `dnf install docker-ce docker-ce-cli containerd.io docker-compose-plugin` (Docker-Repo vorher einbinden) |
| Dienst starten | `systemctl enable --now docker` |
| Compose ausführen | `docker compose up -d` (Compose Plugin, kein separates `docker-compose`) |
| SELinux | Bei Bind-Mounts ggf. `:z`-Suffix oder passende SELinux-Labels setzen |
| Firewall | Ports 3000, 3001, 8080, 80/443 in `firewalld` freigeben (nur intern/VPN) |

### Netzwerk

| Port | Service | Zugriff |
|------|---------|---------|
| 3000 | Keep UI | Intern (VPN) |
| 8080 | Keep API | Intern (Webhooks von Monitoring-Tools) |
| 3001 | Grafana | Intern (VPN) |
| 80/443 | ntfy | Intern + Mobilgeräte (On-Call) |

### Abhängigkeiten (ausgehend)

| Ziel | Protokoll | Zweck |
|------|-----------|-------|
| Jira Cloud (`*.atlassian.net`) | HTTPS | Ticket-Erstellung |
| Teams Webhook (`*.webhook.office.com`) | HTTPS | Benachrichtigung |
| PRTG / Zabbix / CheckMK | HTTPS | Dashboard-Daten (lesend) |

---

## Sicherheit

| Thema | Maßnahme |
|-------|----------|
| **Authentifizierung Keep** | DB-Auth mit JWT (kein NOAUTH in Produktion) |
| **Jira** | Dedizierter Service-Account + API-Token |
| **Teams Webhook** | URL geheim halten, Rotation bei Verdacht |
| **ntfy** | Topic mit Zugangsschutz (Token) für `ops-critical` |
| **Netzwerk** | Hub nur intern erreichbar, kein öffentliches Internet |
| **Secrets** | Umgebungsvariablen / Docker Secrets, nicht im Git |

---

## Was hier bewusst fehlt (Phase 1)

- High Availability / Clustering
- PostgreSQL statt SQLite
- SSO/LDAP für Keep
- Eigene Android-App
- Korrelation über Host-Grenzen hinweg („3 Alerts = 1 Major Incident“)

Diese Punkte sind für Phase 4+ vorgesehen, falls der Bedarf entsteht.
