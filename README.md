# Matej Š. | Linux & Platform Engineering

**Vienna, Austria · Linux · Kubernetes / OpenShift · Reliability & automation**

I focus on reliable infrastructure, reproducible troubleshooting and evidence-driven automation. My public portfolio contains small, independently runnable engineering examples with explicit assumptions, tests and scope limits.

### Selected work

| Start here | What you can inspect |
| --- | --- |
| [Kubernetes readiness & rollback lab](https://github.com/matesc4/github-showcase/blob/main/11-incident-triage/kind-lab/README.en.md) | A disposable kind cluster, controlled readiness regression, workload rollback and observable recovery. [Verified CI run](https://github.com/matesc4/github-showcase/actions/runs/51333254262) |
| [Linux service reliability lab](https://github.com/matesc4/linux-service-reliability-lab) | Check whether a restarted systemd service answers a fresh request correctly. Compare recovery, stale replies and start limits. |
| [VM maintenance preflight](https://github.com/matesc4/infrastructure-maintenance-preflight) | Decide whether a change fits the maintenance window, including rollback. Seven offline checks distinguish blockers from missing evidence. |
| [GPU capacity & admission control](https://github.com/matesc4/gpu-capacity-admission-control) | Trace a simulated GPU queue to see why a job waits even when it fits, and when a request exceeds the memory budget. |
| [Benchmark quality & telemetry](https://github.com/matesc4/benchmark-quality-telemetry) | See how warm-ups reverse a ranking and when missing trials or infrastructure failures make a comparison inconclusive. |
| [Read-only MCP server](https://github.com/matesc4/read-only-mcp-server) | Search a fictional software catalog with a local client. Verify that a rejected write leaves the record and file unchanged. |
| [Incident triage](https://github.com/matesc4/github-showcase/blob/main/11-incident-triage/README.en.md) | A fictional cluster incident: correlate observations, distinguish current from stale evidence and narrow the fault. |
| [GGUF metadata comparator](https://github.com/matesc4/github-showcase/blob/main/12-gguf-comparator/README.en.md) · [Evidence & recovery](https://github.com/matesc4/github-showcase/blob/main/13-evidence-recovery/README.en.md) | Bounded local metadata checks and reliable task recovery without assuming an unverified success. |

[Explore the showcase (16 examples · EN/DE)](https://github.com/matesc4/github-showcase) · [Portfolio CI](https://github.com/matesc4/github-showcase/actions/workflows/ci.yml) · [LinkedIn](https://www.linkedin.com/in/matejsc/)

### Deutsch

Mein Schwerpunkt liegt auf zuverlässiger Infrastruktur, Linux, Kubernetes/OpenShift und nachvollziehbarer Automatisierung. Die [deutschsprachige Portfolio-Übersicht](https://github.com/matesc4/github-showcase/blob/main/README.de.md) enthält 16 Beispiele mit Tests, Reproduktionsanleitungen und klarer Abgrenzung.

**Fünf weitere Projekte mit Tests und interaktiven Beispielen**

- [Linux mit systemd](https://github.com/matesc4/linux-service-reliability-lab/blob/main/README.de.md) – Antwortet der Dienst nach dem Neustart wieder korrekt?
- [VM-Wartungscheck](https://github.com/matesc4/infrastructure-maintenance-preflight/blob/main/README.de.md) – Reichen Zeit und Ressourcen auch für einen Rollback?
- [GPU-Warteschlange](https://github.com/matesc4/gpu-capacity-admission-control/blob/main/README.de.md) – Warum wartet ein Auftrag mit 4 GiB, obwohl 8 GiB frei sind?
- [Benchmark-Auswertung](https://github.com/matesc4/benchmark-quality-telemetry/blob/main/README.de.md) – Warum wechselt die Führung, wenn die Aufwärmrunden entfallen?
- [MCP-Server mit Lesezugriff](https://github.com/matesc4/read-only-mcp-server/blob/main/README.de.md) – Wie lässt sich prüfen, dass ein Schreibversuch den Katalog unverändert lässt?

**Scope / Abgrenzung:** The examples are independent, synthetic work samples, not employer or customer systems. Offline demos use fictional data; the separately documented Kubernetes lab runs in an isolated CI cluster. Older forks are historical upstream references, not original projects. / Alle Beispiele sind eigenständige, synthetische Arbeitsproben; ältere Forks sind historische Upstream-Referenzen.
