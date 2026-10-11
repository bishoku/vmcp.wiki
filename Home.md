# vMCP

vMCP is an open-source gateway for the [Model Context Protocol](https://modelcontextprotocol.io). You register
**upstream** MCP servers once and curate their tools, resources, templates and prompts into **virtual servers**: one endpoint per agent or team that
exposes only the selected capabilities, with authentication, PII masking, auditing, tool policies, rate limits and
failover in between.

## Start here

- [Getting started](Getting-Started): run it in five minutes
- [Architecture](Architecture): control plane, data plane, PostgreSQL
- [Configuration reference](Configuration): every environment variable
- [Deployment](Deployment): production notes, scaling out

## Concepts and features

- [Upstreams](Upstreams), [Upstream TLS](Upstream-TLS), and [Upstream OAuth](Upstream-OAuth)
- [Virtual servers](Virtual-Servers): selecting, renaming and re-describing tools
- [Tool policies](Tool-Policies): allow / deny / read-only
- [Agent keys and authentication](Agent-Keys-and-Authentication) and [OAuth for agents](OAuth-for-Agents)
- [SSO and roles](SSO-and-RBAC)
- [PII masking](PII-Masking)
- [Audit log](Audit-Log)
- [Resilience and high availability](Resilience-and-HA)
- [Rate limits](Rate-Limits)

## Reference

- [REST API and GitOps](REST-API)
- [Security](Security)
- [Development](Development)
- [FAQ and troubleshooting](FAQ)

> The source of truth for the API is [`api/openapi.yaml`](https://github.com/bishoku/vmcp/blob/main/api/openapi.yaml).

## Protocol and operations

- [MCP protocol contract](MCP_PROTOCOL_CONTRACT) and [bidirectional SSE delivery](MCP_DELIVERY)
- [Resources and prompts](MCP_CATALOGS) and [negotiated client features](MCP_CLIENT_FEATURES)
- [Audit durability](AUDIT_DURABILITY) and [SIEM/retention operations](AUDIT_OPERATIONS)
- [Observability](OBSERVABILITY), [security operations](SECURITY_OPERATIONS) and [production deployment](PRODUCTION_DEPLOYMENT)
- [Dedicated tenants and stdio workers](TENANT_AND_STDIO_OPERATIONS)
- [Manual testing stack](https://github.com/bishoku/vmcp/blob/main/benchmark/README.md)
- [Production roadmap](https://github.com/bishoku/vmcp/blob/main/README.md#roadmap-to-production-readiness)
