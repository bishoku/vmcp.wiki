# vMCP documentation

vMCP lets you register HTTP MCP servers and expose selected tools, resources and
prompts through virtual servers. Agents connect to one endpoint with their own
credentials; upstream credentials remain in the gateway.

New to vMCP? Follow [Getting started](Getting-Started) for a local demo from
installation to authenticated discovery. Already have a running instance? Use
[Guided setup](Connections-and-Setup) to register upstreams and connect clients.
Choose [Installation options](Deployment) for Docker, Kubernetes or published releases.

vMCP is Beta / development. The supported MCP revision is 2025-06-18. Review
[known limitations](FAQ#known-limitations) and the [production guide](PRODUCTION_DEPLOYMENT)
before production use.

## Start here

- [Getting started](Getting-Started)
- [Guided setup and client connections](Connections-and-Setup)
- [Installation options](Deployment)
- [Kubernetes quickstart](HELM_QUICKSTART)
- [Install a published release](Release-Installation)

## Use vMCP

- [Upstreams](Upstreams)
- [Virtual servers](Virtual-Servers)
- [Omni MCP](Omni-MCP)
- [Resources and prompts](MCP_CATALOGS)
- [Agent keys and authentication](Agent-Keys-and-Authentication)
- [OAuth for agents](OAuth-for-Agents)
- [SSO and roles](SSO-and-RBAC)
- [Tool policies](Tool-Policies)
- [PII masking](PII-Masking)
- [Rate limits](Rate-Limits)
- [Audit log](Audit-Log)
- [Conversation audit correlation](Audit-Conversation-Correlation)
- [FAQ and troubleshooting](FAQ)

## Deploy and operate

- [Production deployment](PRODUCTION_DEPLOYMENT)
- [OpenShift AI and MCP Gateway integration](OpenShift-AI-Integration)
- [Omni installation without Helm](Omni-MCP-Installation)
- [Omni embedding models](Omni-MCP-Embedding)
- [Omni reranking and calibration](Omni-MCP-Reranking)
- [Security](Security)
- [Network security](MCP_NETWORK_SECURITY)
- [Upstream TLS](Upstream-TLS)
- [Upstream OAuth](Upstream-OAuth)
- [Resilience and high availability](Resilience-and-HA)
- [Observability](OBSERVABILITY)
- [Audit operations](AUDIT_OPERATIONS)
- [Audit exporters](AUDIT_EXPORTERS)
- [Security operations](SECURITY_OPERATIONS)
- [Dedicated tenant operations](TENANT_OPERATIONS)

## Reference

- [Architecture](Architecture)
- [Configuration](Configuration)
- [REST API and GitOps](REST-API)
- [MCP protocol compatibility](MCP_PROTOCOL_CONTRACT)
- [SSE delivery and replay](MCP_DELIVERY)
- [Negotiated client features](MCP_CLIENT_FEATURES)
- [Authorization consistency](AUTHORIZATION_CONSISTENCY)
- [Audit durability](AUDIT_DURABILITY)

## Contribute

For source builds, tests, CI and publishing, see the repository's
[Contributing guide](https://github.com/bishoku/vmcp/blob/main/CONTRIBUTING.md) and [maintainer documentation](https://github.com/bishoku/vmcp/blob/main/maintainer/README.md).
The API contract is [OpenAPI](https://github.com/bishoku/vmcp/blob/main/api/openapi.yaml).
