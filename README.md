# Matej Š. · Linux & Platform Engineering

**[Interactive portfolio](https://matesc4.github.io/github-showcase/?lang=en) · [Interaktive Galerie](https://matesc4.github.io/github-showcase/?lang=de) · [Deutsch](#deutsch) · [LinkedIn](https://www.linkedin.com/in/matejsc/)**

Vienna, Austria · Linux · Kubernetes / OpenShift · Automation

I investigate service failures and help teams decide whether to proceed, pause or roll back a change. These labs show what I check, how I test recovery and what I tell the customer.

[![Platform labs](https://github.com/matesc4/github-showcase/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/matesc4/github-showcase/actions/workflows/ci.yml) &nbsp; **Linux** [![Linux tests](https://github.com/matesc4/linux-service-reliability-lab/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/matesc4/linux-service-reliability-lab/actions/workflows/ci.yml) &nbsp; **VM** [![VM tests](https://github.com/matesc4/infrastructure-maintenance-preflight/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/matesc4/infrastructure-maintenance-preflight/actions/workflows/ci.yml)

### Start here

| Project | Question | Take a closer look |
| --- | --- | --- |
| [Linux and systemd](https://github.com/matesc4/linux-service-reliability-lab) | The service restarted. Does it answer a fresh request correctly? | [Customer update and escalation](https://github.com/matesc4/linux-service-reliability-lab/blob/main/SUPPORT-CASE.md) |
| [Kubernetes and Kustomize](https://github.com/matesc4/github-showcase/blob/main/11-incident-triage/kind-lab/README.en.md) | Which endpoints stay ready when a rollout stalls? | [Inspect the rollback test](https://github.com/matesc4/github-showcase/blob/main/11-incident-triage/kind-lab/run.mjs) |
| [VM maintenance preflight](https://github.com/matesc4/infrastructure-maintenance-preflight) | Is there enough time to complete the update and still recover? | [Change decision and handover](https://github.com/matesc4/infrastructure-maintenance-preflight/blob/main/SUPPORT-CASE.md) |

[![GitOps · G1 → G2 → Drift → Self-heal → G3. Windows 01 · 6 primary / 1 error / 25 standby. Messwerte und Verlauf öffnen · Explore the recorded run](assets/recovery-labs.png)](https://matesc4.github.io/github-showcase/11-incident-triage/labs/index.html)

[GitOps with Argo CD](https://matesc4.github.io/github-showcase/11-incident-triage/labs/index.html?lang=en#gitops) · Follow a ConfigMap through drift and automatic repair on K3s. [Process failover](https://matesc4.github.io/github-showcase/11-incident-triage/labs/index.html?lang=en#failover) · Inspect all 320 requests across ten runs on one host.

The Linux lab supports fixture replay and an optional systemd run in a test environment. Kubernetes CI uses a temporary kind cluster. The VM, GPU and benchmark examples use synthetic data.

[GPU scheduling](https://github.com/matesc4/gpu-capacity-admission-control) · [Benchmark quality](https://github.com/matesc4/benchmark-quality-telemetry) · [Read-only MCP server](https://github.com/matesc4/read-only-mcp-server) · [All 21 samples and source code](https://github.com/matesc4/github-showcase)

### Deutsch

Ich untersuche Störungen und helfe Teams zu entscheiden, ob sie eine Änderung fortsetzen, verschieben oder zurückrollen. Die Beispiele zeigen, wie ich die Wiederherstellung prüfe und Kunden über den Stand informiere.

| Projekt | Leitfrage | Einblick |
| --- | --- | --- |
| [Linux und systemd](https://github.com/matesc4/linux-service-reliability-lab/blob/main/README.de.md) | Der Dienst läuft wieder. Beantwortet er auch eine neue Anfrage korrekt? | [Kundeninformation und Eskalation](https://github.com/matesc4/linux-service-reliability-lab/blob/main/SUPPORT-CASE.de.md) |
| [Kubernetes und Kustomize](https://github.com/matesc4/github-showcase/blob/main/11-incident-triage/kind-lab/README.md) | Welche Endpunkte bleiben bei einem blockierten Rollout bereit? | [Rollback-Test im Code](https://github.com/matesc4/github-showcase/blob/main/11-incident-triage/kind-lab/run.mjs) |
| [VM-Wartungsprüfung](https://github.com/matesc4/infrastructure-maintenance-preflight/blob/main/README.de.md) | Reicht das Zeitfenster für Update und mögliche Wiederherstellung? | [Entscheidung und Übergabe](https://github.com/matesc4/infrastructure-maintenance-preflight/blob/main/SUPPORT-CASE.de.md) |

[GitOps mit Argo CD](https://matesc4.github.io/github-showcase/11-incident-triage/labs/index.html?lang=de#gitops) · Wie korrigiert Argo CD eine Abweichung auf K3s? [Prozess-Failover](https://matesc4.github.io/github-showcase/11-incident-triage/labs/index.html?lang=de#failover) · Alle 320 Anfragen aus zehn Läufen auf einem Rechner im Detail.

Das Linux-Lab bietet feste Testfälle und einen optionalen systemd-Lauf in einer Testumgebung. Die Kubernetes-Tests laufen in einem temporären kind-Cluster. Die Beispiele zu VM-Wartung, GPU und Benchmarks nutzen synthetische Daten.

[GPU-Warteschlange](https://github.com/matesc4/gpu-capacity-admission-control/blob/main/README.de.md) · [Benchmark-Auswertung](https://github.com/matesc4/benchmark-quality-telemetry/blob/main/README.de.md) · [MCP-Server mit Lesezugriff](https://github.com/matesc4/read-only-mcp-server/blob/main/README.de.md) · [Alle 21 Arbeitsproben mit Quellcode](https://github.com/matesc4/github-showcase/blob/main/README.de.md)

*Older forks are historical references. · Ältere Forks verweisen auf die jeweiligen Originalprojekte.*
