# Matej Š. · Linux & Platform Engineer

A colleague and I ran OpenShift and OKD clusters for development and production. I installed a bare-metal cluster on HPE Synergy blades. I also built ABBAG’s IT infrastructure and ran IT operations on my own for four years.

Vienna, Austria · [Deutsch](#deutsch) · [Portfolio](https://matesc4.github.io/github-showcase/?lang=en) · [Arbeitsproben](https://matesc4.github.io/github-showcase/?lang=de) · [LinkedIn](https://www.linkedin.com/in/matejsc/)

### Three cases from my labs

**[Kubernetes rollback](https://github.com/matesc4/github-showcase/blob/main/11-incident-triage/kind-lab/README.en.md)**<br>
In my `kind` test cluster, I deliberately set a wrong readiness path. The new pod ran but failed the check. I rolled the deployment back to the previous revision. Before the fault, during the stalled rollout and after the rollback, Kubernetes reported two ready endpoints. All three HTTP checks passed.<br>
[Triage simulation](https://matesc4.github.io/github-showcase/11-incident-triage/index.html?lang=en) · [Results (JSON)](https://github.com/matesc4/github-showcase/blob/main/11-incident-triage/kind-lab/run-27.json) · [Code](https://github.com/matesc4/github-showcase/blob/main/11-incident-triage/kind-lab/run.mjs) · [Tests](https://github.com/matesc4/github-showcase/blob/main/11-incident-triage/kind-lab/test.mjs)

**[Linux monitoring](https://matesc4.github.io/github-showcase/operations/index.html?lang=en)**<br>
I monitor OpenClaw in my Ubuntu lab with systemd, Prometheus and Grafana. Five simulated minutes show how an HTTP 503 differs from a missing observation.<br>
[Python](https://github.com/matesc4/github-showcase/blob/main/operations/monitoring/monitor.py) · [Grafana](https://github.com/matesc4/github-showcase/blob/main/operations/monitoring/grafana.json) · [Tests](https://github.com/matesc4/github-showcase/blob/main/operations/monitoring/test_monitor.py)

**[Linux / systemd](https://github.com/matesc4/linux-service-reliability-lab/blob/main/SUPPORT-CASE.md)**<br>
The restarted service was active but returned a stale value. I would keep the incident open.<br>
[Demo](https://matesc4.github.io/github-showcase/projects/linux-service-reliability-lab/index.html?lang=en) · [Code](https://github.com/matesc4/linux-service-reliability-lab/blob/main/lab.py) · [Tests](https://github.com/matesc4/linux-service-reliability-lab/blob/main/test_lab.py)

### GitOps and failover

[![Argo CD on K3s, ConfigMap values blue → green → violet → green → blue. Windows 01, 6 primary replies, 1 error, 25 standby replies.](assets/recovery-labs.png)](https://matesc4.github.io/github-showcase/11-incident-triage/labs/index.html?lang=en#gitops)

[Argo CD](https://matesc4.github.io/github-showcase/11-incident-triage/labs/index.html?lang=en#gitops) corrected a manual edit to the ConfigMap without a new commit. The next commit restored the original desired value.

In my [failover experiment](https://matesc4.github.io/github-showcase/11-incident-triage/labs/index.html?lang=en#failover) on one host, the client recorded exactly one failed request out of 32 in each of ten runs (320 requests in total).

**[More operational checks](https://github.com/matesc4/github-showcase/blob/main/operations/README.md)** · [DNS](https://github.com/matesc4/github-showcase/blob/main/operations/dns/README.md) · [FastAPI / SQLite](https://github.com/matesc4/github-showcase/blob/main/operations/benchmark/README.md) · [VM](https://matesc4.github.io/github-showcase/projects/infrastructure-maintenance-preflight/index.html?lang=en)

[GPU scheduling](https://github.com/matesc4/gpu-capacity-admission-control/blob/main/README.md) · [Benchmark quality](https://github.com/matesc4/benchmark-quality-telemetry/blob/main/README.md) · [Read-only MCP server](https://github.com/matesc4/read-only-mcp-server/blob/main/README.md) · [All work samples](https://github.com/matesc4/github-showcase/blob/main/README.md)

## Deutsch

Mit einem Kollegen betreute ich OpenShift- und OKD-Cluster für Entwicklung und Produktion. Auf HPE Synergy Blades installierte ich einen Bare-Metal-Cluster. Die IT der ABBAG baute ich auf und betrieb sie vier Jahre allein.

### Drei Fälle aus meinen Labs

**[Kubernetes-Rollback](https://github.com/matesc4/github-showcase/blob/main/11-incident-triage/kind-lab/README.md)**<br>
In meinem `kind`-Testcluster setzte ich den Pfad der Readiness-Probe absichtlich falsch. Der neue Pod lief, bestand aber die Prüfung nicht. Ich setzte das Deployment auf die vorherige Revision zurück. Vor dem Fehler, beim blockierten Rollout und nach dem Rollback meldete Kubernetes je zwei bereite Endpunkte. Alle drei HTTP-Tests waren erfolgreich.<br>
[Triage-Simulation](https://matesc4.github.io/github-showcase/11-incident-triage/index.html?lang=de) · [Messdaten (JSON)](https://github.com/matesc4/github-showcase/blob/main/11-incident-triage/kind-lab/run-27.json) · [Code](https://github.com/matesc4/github-showcase/blob/main/11-incident-triage/kind-lab/run.mjs) · [Tests](https://github.com/matesc4/github-showcase/blob/main/11-incident-triage/kind-lab/test.mjs)

**[Linux-Monitoring](https://matesc4.github.io/github-showcase/operations/index.html?lang=de)**<br>
In meinem Ubuntu-Labor überwache ich OpenClaw mit systemd, Prometheus und Grafana. Fünf simulierte Minuten zeigen, wie sich HTTP 503 und eine Messlücke unterscheiden.<br>
[Python](https://github.com/matesc4/github-showcase/blob/main/operations/monitoring/monitor.py) · [Grafana](https://github.com/matesc4/github-showcase/blob/main/operations/monitoring/grafana.de.json) · [Tests](https://github.com/matesc4/github-showcase/blob/main/operations/monitoring/test_monitor.py)

**[Linux / systemd](https://github.com/matesc4/linux-service-reliability-lab/blob/main/SUPPORT-CASE.de.md)**<br>
Der Dienst war nach dem Neustart aktiv, lieferte aber einen alten Wert. Ich würde den Vorfall offen lassen.<br>
[Demo](https://matesc4.github.io/github-showcase/projects/linux-service-reliability-lab/index.html?lang=de) · [Code](https://github.com/matesc4/linux-service-reliability-lab/blob/main/lab.py) · [Tests](https://github.com/matesc4/linux-service-reliability-lab/blob/main/test_lab.py)

### GitOps und Failover

[![Argo CD auf K3s. Die ConfigMap wechselt von blue über green und violet zurück zu green und blue. Im ersten Windows-Lauf gab es sechs primäre Antworten, einen Fehler und 25 Ersatzantworten.](assets/recovery-labs-de.png)](https://matesc4.github.io/github-showcase/11-incident-triage/labs/index.html?lang=de#gitops)

[Argo CD](https://matesc4.github.io/github-showcase/11-incident-triage/labs/index.html?lang=de#gitops) korrigierte die manuelle Änderung der ConfigMap ohne neuen Commit. Erst der nächste Commit stellte den ursprünglichen Sollwert wieder her.

Im [Failover-Versuch](https://matesc4.github.io/github-showcase/11-incident-triage/labs/index.html?lang=de#failover) auf einem Rechner schlug bei jedem der zehn Durchläufe genau eine von 32 Anfragen fehl. Insgesamt zeichnete der Client 320 Anfragen auf.

**[Weitere Betriebsprüfungen](https://github.com/matesc4/github-showcase/blob/main/operations/README.de.md)** · [DNS](https://github.com/matesc4/github-showcase/blob/main/operations/dns/README.de.md) · [FastAPI / SQLite](https://github.com/matesc4/github-showcase/blob/main/operations/benchmark/README.de.md) · [VM](https://matesc4.github.io/github-showcase/projects/infrastructure-maintenance-preflight/index.html?lang=de)

[GPU-Warteschlange](https://github.com/matesc4/gpu-capacity-admission-control/blob/main/README.de.md) · [Benchmark-Auswertung](https://github.com/matesc4/benchmark-quality-telemetry/blob/main/README.de.md) · [MCP-Server mit Lesezugriff](https://github.com/matesc4/read-only-mcp-server/blob/main/README.de.md) · [Alle Arbeitsproben](https://github.com/matesc4/github-showcase/blob/main/README.de.md)
