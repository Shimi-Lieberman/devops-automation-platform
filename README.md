Kubernetes Auto-Remediation Platform

Event-Driven Self-Healing Infrastructure using Prometheus, Alertmanager, n8n and Kubernetes API

🚀 Project Overview

This project demonstrates a production-grade auto-remediation pipeline for Kubernetes workloads.

The system automatically:

Detects failures using Prometheus alerts

Routes incidents through Alertmanager webhooks

Orchestrates decisions using n8n workflows

Executes remediation actions via Kubernetes API with RBAC

Verifies recovery automatically

No humans in the loop — only controlled automation.

🧠 Architecture
Prometheus
   ↓
Alertmanager
   ↓ (Webhook JSON)
n8n Workflow Engine
   ↓ (RBAC ServiceAccount)
Kubernetes API
   ↓
Pod / Deployment Recovery


Closed loop:

Detect → Decide → Act → Verify

🔍 Monitoring

Prometheus monitors Kubernetes workloads using kube-state-metrics and node-exporter.

Example alert rule:

alert: N8nPodDown
expr: kube_pod_status_ready{namespace="automation", pod=~"n8n.*", condition="true"} == 0
for: 1m
labels:
  severity: critical
  service: n8n

📣 Alert Routing

Alertmanager forwards alerts to n8n via Webhook:

webhook_configs:
- url: http://n8n.local/webhook-test/hello

⚙️ n8n Auto-Remediation Logic

The n8n workflow:

Receives Alertmanager JSON

Switch node routes by event field

Incident branch triggers remediation logic

Uses Kubernetes API via ServiceAccount + RBAC

Sends response back to Alertmanager

Example routing expression:

{{$json.body.event}}

🔐 Kubernetes RBAC

A dedicated ServiceAccount is used:

system:serviceaccount:automation:n8n-remediator


Permissions:

get pods

delete pods

patch deployments

Verified with:

kubectl auth can-i delete pods \
  --as=system:serviceaccount:automation:n8n-remediator

🔁 Auto-Remediation Flow

When an n8n pod becomes unready:

Prometheus fires alert

Alertmanager sends webhook

n8n receives incident

Kubernetes API deletes / patches pod

Deployment recreates pod

System recovers automatically

📊 Result

✔ Fully automated self-healing pipeline
✔ Zero manual intervention
✔ RBAC-secured remediation
✔ Event-driven architecture
✔ Cloud-native DevOps design

📌 Why This Matters

This project demonstrates:

Production Kubernetes monitoring

Prometheus alert engineering

Alertmanager routing

Event-driven automation

RBAC-secured API control

Auto-remediation design patterns

DevOps reliability engineering mindset

🛠 Tech Stack

Kubernetes (Minikube)

Prometheus + Alertmanager

Grafana

n8n

Helm

RBAC

Ingress NGINX

🧭 Next Steps

Slack / Teams notifications

Incident severity routing

Stateful remediation playbooks

Rollback logic

SLO-based automation

GitOps integration


