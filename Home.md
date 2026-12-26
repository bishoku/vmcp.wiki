# vMCP documentation

Start with the task you want to complete. A virtual server is the endpoint an
agent connects to. An upstream supplies capabilities you can publish there.

> **Version boundary** — These pages describe the v3 source tree. Use a fresh
> PostgreSQL database. For v2, open the matching [release tag](https://github.com/bishoku/vmcp/tags)
> and read its `docs/` directory. See [cutover and recovery](Deployment#v3-installation-boundary).

| If you are… | Follow this path |
|---|---|
| Trying vMCP | [Run the demo](Getting-Started) → [connect a client](Connections-and-Setup) |
| Publishing an API | [Map one REST operation](REST-Operations) or [combine several](Composite-REST) → [select tools](Virtual-Servers) |
| Granting access | [Set ownership](Teams-and-Projects) → [grant agent access](Agent-Keys-and-Authentication) → [test policies](Tool-Policies) |
| Operating a gateway | [Install](Deployment) → [choose audit guarantees](AUDIT_DURABILITY) → [monitor](OBSERVABILITY) |
| Debugging a call | [Find its operation](Audit-Log) → [check readiness and permissions](FAQ) |


## Start here

- [First tool and client](Getting-Started)
- [Connect a client](Connections-and-Setup)
- [Architecture](Architecture)
- [Troubleshooting](FAQ)

## Publish tools and content

- [Choose an upstream](Upstreams)
- [Map a REST operation](REST-Operations)
- [Mock a REST provider](Mock-Upstreams)
- [Combine REST calls](Composite-REST)
- [Build a Composite REST plugin](Composite-REST-Developer-Guide)
- [Compose a virtual server](Virtual-Servers)
- [Resources and prompts](MCP_CATALOGS)
- [Search across servers](Omni-MCP)

## Manage access

- [Agent keys](Agent-Keys-and-Authentication)
- [Agent OAuth](OAuth-for-Agents)
- [Console SSO and roles](SSO-and-RBAC)
- [Teams and approvals](Teams-and-Projects)
- [Tool policies](Tool-Policies)
- [Invocation security](Invocation-Security)
- [Approval service adapters](Invocation-Service-Adapters)
- [Rate limits](Rate-Limits)
- [PII masking](PII-Masking)

## Investigate and retain evidence

- [Read an audit trace](Audit-Log)
- [Correlate conversations](Audit-Conversation-Correlation)
- [Choose audit durability](AUDIT_DURABILITY)
- [Operate the journal](AUDIT_OPERATIONS)
- [Export events](AUDIT_EXPORTERS)
- [Metrics and traces](OBSERVABILITY)

## Install and scale

- [Installation options](Deployment)
- [Release packages](Release-Installation)
- [Kubernetes sandbox](HELM_QUICKSTART)
- [Kustomize and Argo CD](Kustomize-Installation)
- [Managed certificates for outbound TLS](Managed-Certificates)
- [Production checklist](PRODUCTION_DEPLOYMENT)
- [Availability and recovery](Resilience-and-HA)
- [WASM pools and rollout](composite-embedded)
- [Dedicated tenants](TENANT_OPERATIONS)

## Secure connections

- [Security](Security)
- [Network boundaries](MCP_NETWORK_SECURITY)
- [Provider TLS and mTLS](Upstream-TLS)
- [Provider OAuth](Upstream-OAuth)
- [Keys and security operations](SECURITY_OPERATIONS)
- [Revocation and freshness](AUTHORIZATION_CONSISTENCY)

## Integrate discovery

- [Deploy Omni](Omni-MCP-Installation)
- [Embedding models](Omni-MCP-Embedding)
- [Reranking](Omni-MCP-Reranking)
- [OpenShift AI](OpenShift-AI-Integration)

## Reference

- [Configuration reference](Configuration)
- [Management API and GitOps](REST-API)
- [Protocol versions](MCP_PROTOCOL_CONTRACT)
- [Streams and replay](MCP_DELIVERY)
- [Client features](MCP_CLIENT_FEATURES)
- [Control-plane SQL](CONTROL_PLANE_SQL)

## Source and contributions

See the [OpenAPI contract](https://github.com/bishoku/vmcp/blob/main/api/openapi.yaml), [contributing guide](https://github.com/bishoku/vmcp/blob/main/CONTRIBUTING.md)
and [maintainer guides](https://github.com/bishoku/vmcp/blob/main/maintainer/README.md).
