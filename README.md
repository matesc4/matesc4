# Matej Š. | Linux & Platform Engineering

**Vienna, Austria · Linux · Kubernetes / OpenShift · Reliability & automation**

I troubleshoot Linux and Kubernetes services and explain when to hold a release or roll back a change. My [21 work samples](https://github.com/matesc4/github-showcase) include 16 offline demos and five standalone projects with tests and reproducible examples.

### Start here

| Work sample | What you can inspect |
| --- | --- |
| [Linux service reliability lab](https://github.com/matesc4/linux-service-reliability-lab) | Check whether a restarted systemd service answers a fresh request correctly. Compare recovery, stale replies and start limits. |
| [Kubernetes readiness & rollback lab](https://github.com/matesc4/github-showcase/blob/main/11-incident-triage/kind-lab/README.en.md) | A disposable kind cluster, controlled readiness regression, workload rollback and observable recovery. [Verified CI run](https://github.com/matesc4/github-showcase/actions/runs/51543762692) |
| [VM maintenance preflight](https://github.com/matesc4/infrastructure-maintenance-preflight) | Decide whether a change fits the maintenance window, including rollback. Seven offline checks distinguish blockers from missing evidence. |

The Linux lab supports fixture replay and optional live systemd runs in a test environment. Kubernetes CI uses a temporary cluster. The maintenance, GPU and benchmark examples use synthetic data.

**Two support cases · December 2026**

- **[Service active, wrong reply](https://github.com/matesc4/linux-service-reliability-lab/blob/main/SUPPORT-CASE.md)** · Why I keep the incident open, what I tell the customer and what the application team needs to investigate. [Linux tests](https://github.com/matesc4/linux-service-reliability-lab/actions/runs/51546706974)
- **[35 minutes left for maintenance](https://github.com/matesc4/infrastructure-maintenance-preflight/blob/main/SUPPORT-CASE.md)** · Why I postpone the update and how a missing restore record affects the decision. [Preflight tests](https://github.com/matesc4/infrastructure-maintenance-preflight/actions/runs/51546730377)

### More work samples

| Work sample | What you can inspect |
| --- | --- |
| [GPU capacity & admission control](https://github.com/matesc4/gpu-capacity-admission-control) | Trace a simulated GPU queue to see why a job waits even when it fits, and when a request exceeds the memory budget. |
| [Benchmark quality & telemetry](https://github.com/matesc4/benchmark-quality-telemetry) | See how warm-ups reverse a ranking and when missing trials or infrastructure failures make a comparison inconclusive. |
| [Read-only MCP server](https://github.com/matesc4/read-only-mcp-server) | Search a fictional software catalog with a local client. Verify that a rejected write leaves the record and file unchanged. |
| [Incident triage](https://github.com/matesc4/github-showcase/blob/main/11-incident-triage/README.en.md) | A fictional cluster incident: correlate observations, distinguish current from stale evidence and narrow the fault. |
| [GGUF metadata comparator](https://github.com/matesc4/github-showcase/blob/main/12-gguf-comparator/README.en.md) · [Evidence & recovery](https://github.com/matesc4/github-showcase/blob/main/13-evidence-recovery/README.en.md) | Bounded local metadata checks and reliable task recovery without assuming an unverified success. |

[Portfolio CI](https://github.com/matesc4/github-showcase/actions/workflows/ci.yml) · [LinkedIn](https://www.linkedin.com/in/matejsc/)

### Deutsch

Ich grenze Störungen auf Linux- und Kubernetes-Plattformen ein und erkläre, wann ich eine Freigabe zurückhalte oder eine Änderung zurückrolle. Die [deutschsprachige Portfolio-Übersicht](https://github.com/matesc4/github-showcase/blob/main/README.de.md) führt zu allen 21 Arbeitsproben mit 16 Offline-Demos und fünf eigenständigen Projekten.

**Einstieg**

- [Linux mit systemd](https://github.com/matesc4/linux-service-reliability-lab/blob/main/README.de.md) – Antwortet der Dienst nach dem Neustart wieder korrekt?
- [Kubernetes mit Readiness und Rollback](https://github.com/matesc4/github-showcase/blob/main/11-incident-triage/kind-lab/README.md) – Welche Endpunkte bleiben beim fehlerhaften Rollout bereit? [CI-Lauf](https://github.com/matesc4/github-showcase/actions/runs/51543762692)
- [VM-Wartungscheck](https://github.com/matesc4/infrastructure-maintenance-preflight/blob/main/README.de.md) – Reichen Zeit und Ressourcen auch für einen Rollback?

Das Linux-Lab bietet feste Testfälle und einen optionalen Lauf mit systemd in einer Testumgebung. Das Kubernetes-Lab läuft in einem temporären Cluster. Wartungsplanung, GPU-Warteschlange und Benchmark-Auswertung nutzen synthetische Daten.

**Zwei Supportfälle · Dezember 2026**

- **[Dienst aktiv, Antwort falsch](https://github.com/matesc4/linux-service-reliability-lab/blob/main/SUPPORT-CASE.de.md)** · Warum der Vorfall offen bleibt, was ich dem Kunden mitteile und welche Belege das Anwendungsteam braucht. [Linux-Tests](https://github.com/matesc4/linux-service-reliability-lab/actions/runs/51546706974)
- **[35 Minuten bis zum Ende der Wartung](https://github.com/matesc4/infrastructure-maintenance-preflight/blob/main/SUPPORT-CASE.de.md)** · Warum ich das Update verschiebe und wie ein fehlender Restore-Nachweis die Entscheidung verändert. [Wartungstests](https://github.com/matesc4/infrastructure-maintenance-preflight/actions/runs/51546730377)

**Weitere Projekte**

- [GPU-Warteschlange](https://github.com/matesc4/gpu-capacity-admission-control/blob/main/README.de.md) – Warum wartet ein Auftrag mit 4 GiB, obwohl 8 GiB frei sind?
- [Benchmark-Auswertung](https://github.com/matesc4/benchmark-quality-telemetry/blob/main/README.de.md) – Warum wechselt die Führung, wenn die Aufwärmrunden entfallen?
- [MCP-Server mit Lesezugriff](https://github.com/matesc4/read-only-mcp-server/blob/main/README.de.md) – Wie lässt sich prüfen, dass ein Schreibversuch den Katalog unverändert lässt?

These independent samples use no employer or customer data. Older forks are historical upstream references. / Die eigenständigen Arbeitsproben enthalten keine Arbeitgeber- oder Kundendaten. Ältere Forks sind historische Verweise auf die Originalprojekte.
