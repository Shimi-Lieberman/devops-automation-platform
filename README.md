🚀 Event-Driven Automation Gateway with n8n on Kubernetes

This project implements a lightweight event-driven API gateway and automation router using n8n deployed on Kubernetes.
It demonstrates how n8n can be used not only for automation, but as an orchestration and routing control plane for DevOps workflows.

🔹 Architecture Overview

Incoming HTTP requests are received through an n8n Webhook endpoint.
The request payload is evaluated using a Switch node, routing the event dynamically into different execution paths.

Each route returns a structured HTTP response using a Respond to Webhook node.

Client
  |
  | HTTP POST
  v
Webhook (n8n)
  |
  v
Switch (Rules on body.event)
  |
  |--> Route 0 → Respond to Webhook (hello-prod)
  |--> Route 1 → Respond to Webhook (deploy)
  |--> Route 2 → Respond to Webhook (incident)

🔹 Event Routing Logic

Routing is based on:

{{$json.body.event}}

Event Value	Route
hello-prod	Production greeting
deploy	Deployment trigger
incident	Incident handling
🔹 Example Request
curl -X POST http://localhost:5678/webhook/hello \
  -H "Content-Type: application/json" \
  -d '{"service":"prod","event":"deploy"}'

🔹 Example Response
{
  "route": "deploy",
  "status": "ok"
}

🔹 Features

Event-driven webhook routing

Rule-based branching

Multi-path execution handling

Structured synchronous API responses

Kubernetes-hosted automation

No backend code required

Production-style API behavior

Extensible orchestration layer

🔹 Why This Project Matters

This project transforms n8n into:

Event Router

Lightweight API Gateway

Automation Orchestrator

DevOps Control Plane

It can integrate with:

CI/CD pipelines

Incident management systems

Monitoring alerts

ChatOps

Infrastructure automation

Custom backend services

🔹 Technology Stack

n8n

Kubernetes

Ingress / Port-forward access

JSON Webhooks

Event-Driven Architecture

🔹 Deployment Notes

n8n is deployed inside Kubernetes and exposed using:

kubectl port-forward svc/n8n 5678:5678 -n automation


Webhook test endpoint:

http://localhost:5678/webhook-test/hello


Production endpoint:

http://localhost:5678/webhook/hello

🔹 Use Cases

DevOps event routing

CI/CD triggers

Incident automation

API orchestration

Automation gateway

Control plane for distributed systems

🔹 Roadmap

Jenkins / GitHub Actions integration

ArgoCD deployment triggers

Alertmanager webhook integration

Slack / Teams notifications

Audit logging

Authenticated webhook access

Terraform automation

🔹 Author

Built as part of a DevOps automation portfolio project by Shimi Lieberman.
