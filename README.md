# Matej Š. · Linux & Platform Engineer

A colleague and I managed OpenShift and OKD clusters for development and production as part of a platform team. In my own labs, I check how soon a service returns correct answers after a failure.

Vienna, Austria · [Deutsch](#deutsch) · [Portfolio](https://matesc4.github.io/github-showcase/?lang=en) · [Arbeitsproben](https://matesc4.github.io/github-showcase/?lang=de) · [LinkedIn](https://www.linkedin.com/in/matejsc/)

### Three cases from my labs

**[Linux / systemd](https://github.com/matesc4/linux-service-reliability-lab/blob/main/SUPPORT-CASE.md)**<br>
The restarted service was active but returned a stale value. I would keep the incident open.<br>
[Demo](https://matesc4.github.io/github-showcase/projects/linux-service-reliability-lab/index.html?lang=en) · [Code](https://github.com/matesc4/linux-service-reliability-lab/blob/main/lab.py) · [Tests](https://github.com/matesc4/linux-service-reliability-lab/blob/main/test_lab.py)

**[Kubernetes rollback](https://github.com/matesc4/github-showcase/blob/main/11-incident-triage/kind-lab/README.en.md)**<br>
In a `kind` cluster, both original endpoints were still ready when the rollout stalled. The rollback restored the original probe path.<br>
[Triage demo](https://matesc4.github.io/github-showcase/11-incident-triage/index.html?lang=en) · [Code](https://github.com/matesc4/github-showcase/blob/main/11-incident-triage/kind-lab/run.mjs) · [Tests](https://github.com/matesc4/github-showcase/blob/main/11-incident-triage/kind-lab/test.mjs)

**[VM maintenance](https://github.com/matesc4/infrastructure-maintenance-preflight/blob/main/SUPPORT-CASE.md)**<br>
In this simulation, 35 minutes remain. The update and a possible rollback require 45 minutes in total. I would postpone maintenance.<br>
[Demo](https://matesc4.github.io/github-showcase/projects/infrastructure-maintenance-preflight/index.html?lang=en) · [Code](https://github.com/matesc4/infrastructure-maintenance-preflight/blob/main/preflight.py) · [Tests](https://github.com/matesc4/infrastructure-maintenance-preflight/blob/main/test_preflight.py)

### GitOps and failover

[![Argo CD on K3s, ConfigMap values blue → green → violet → green → blue. Windows 01, 6 primary replies, 1 error, 25 standby replies.](assets/recovery-labs.png)](https://matesc4.github.io/github-showcase/11-incident-triage/labs/index.html)

[Argo CD](https://matesc4.github.io/github-showcase/11-incident-triage/labs/index.html?lang=en#gitops) corrected a manual edit to the ConfigMap without a new commit. The next commit restored the original desired value.

In my [failover experiment](https://matesc4.github.io/github-showcase/11-incident-triage/labs/index.html?lang=en#failover) on one host, the client recorded exactly one failed request in each of ten runs, with 320 requests in total.

[GPU scheduling](https://github.com/matesc4/gpu-capacity-admission-control/blob/main/README.md) · [Benchmark quality](https://github.com/matesc4/benchmark-quality-telemetry/blob/main/README.md) · [Read-only MCP server](https://github.com/matesc4/read-only-mcp-server/blob/main/README.md) · [All work samples](https://github.com/matesc4/github-showcase/blob/main/README.md)

## Deutsch

Im Plattformteam betreute ich mit einem Kollegen OpenShift- und OKD-Cluster für Entwicklung und Produktion. In meinen eigenen Labs prüfe ich, wann ein Dienst nach einem Ausfall wieder korrekt antwortet.

### Drei Fälle aus meinen Labs

**[Linux / systemd](https://github.com/matesc4/linux-service-reliability-lab/blob/main/SUPPORT-CASE.de.md)**<br>
Der Dienst war nach dem Neustart aktiv, lieferte aber einen alten Wert. Der Vorfall bleibt offen.<br>
[Demo](https://matesc4.github.io/github-showcase/projects/linux-service-reliability-lab/index.html?lang=de) · [Code](https://github.com/matesc4/linux-service-reliability-lab/blob/main/lab.py) · [Tests](https://github.com/matesc4/linux-service-reliability-lab/blob/main/test_lab.py)

**[Kubernetes-Rollback](https://github.com/matesc4/github-showcase/blob/main/11-incident-triage/kind-lab/README.md)**<br>
Im `kind`-Cluster blieben beide bisherigen Endpunkte beim blockierten Rollout bereit. Der Rollback stellte den ursprünglichen Prüfpfad wieder her.<br>
[Triage-Demo](https://matesc4.github.io/github-showcase/11-incident-triage/index.html?lang=de) · [Code](https://github.com/matesc4/github-showcase/blob/main/11-incident-triage/kind-lab/run.mjs) · [Tests](https://github.com/matesc4/github-showcase/blob/main/11-incident-triage/kind-lab/test.mjs)

**[VM-Wartung](https://github.com/matesc4/infrastructure-maintenance-preflight/blob/main/SUPPORT-CASE.de.md)**<br>
Im simulierten Fall bleiben 35 Minuten. Update und Rollback brauchen zusammen 45 Minuten. Ich würde die Wartung verschieben.<br>
[Demo](https://matesc4.github.io/github-showcase/projects/infrastructure-maintenance-preflight/index.html?lang=de) · [Code](https://github.com/matesc4/infrastructure-maintenance-preflight/blob/main/preflight.py) · [Tests](https://github.com/matesc4/infrastructure-maintenance-preflight/blob/main/test_preflight.py)

### GitOps und Failover

[Argo CD](https://matesc4.github.io/github-showcase/11-incident-triage/labs/index.html?lang=de#gitops) korrigierte die manuelle Änderung der ConfigMap ohne neuen Commit. Erst der nächste Commit stellte den ursprünglichen Sollwert wieder her.

Im [Failover-Versuch](https://matesc4.github.io/github-showcase/11-incident-triage/labs/index.html?lang=de#failover) auf einem Rechner schlug bei jedem der zehn Durchläufe genau eine Anfrage fehl. Insgesamt zeichnete der Client 320 Anfragen auf.

[GPU-Warteschlange](https://github.com/matesc4/gpu-capacity-admission-control/blob/main/README.de.md) · [Benchmark-Auswertung](https://github.com/matesc4/benchmark-quality-telemetry/blob/main/README.de.md) · [MCP-Server mit Lesezugriff](https://github.com/matesc4/read-only-mcp-server/blob/main/README.de.md) · [Alle Arbeitsproben](https://github.com/matesc4/github-showcase/blob/main/README.de.md)
