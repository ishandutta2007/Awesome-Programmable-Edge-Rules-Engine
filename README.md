# Awesome-Programmable-Edge-Rules-Engine

# Top Programmable Edge Rules Engine Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Edge Logic, WAF Rule Languages & Policy Decision Points*  
**Last updated: March 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Programmable Edge Rules Engines**. These tools let you express request-level logic—caching behavior, access control, traffic shaping, header manipulation—and execute it at the edge or at a policy decision point, without redeploying application code.

**Examples** include Cloudflare Ruleset Engine, Fastly VCL, AWS WAF Rules, Akamai Property Manager, OPA (Open Policy Agent), Cerbos, Permit.io, LaunchDarkly, Flagsmith, and their open-source equivalents (the category leaders and notable projects).

**Open-source emphasis**: This category splits into two distinct layers, and the open-source story differs sharply between them. For **WAF/edge request rules**, open-source options exist but are self-managed reverse-proxy add-ons (**ModSecurity + OWASP CRS**, **Coraza**) rather than global edge networks—you own tuning, false positives, and rule updates . For **authorization and feature-flag policy engines**, open-source is the *dominant* model: **Open Policy Agent (OPA)** is the de facto standard policy decision point, **Cerbos** and **Permit.io** provide developer-friendly authorization, and **Flagsmith** and **Unleash** offer self-hostable feature flags . **Styra DAS is discontinued**—Apple acqui-hired the core OPA team in August 2025 and the company wound down .

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saas-hosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Cloudflare Ruleset Engine](https://developers.cloudflare.com/ruleset-engine/)**  
  Flat, sequentially evaluated rule engine with a Rust-based pipeline across 330+ anycast edges. Custom rules in Cloudflare's Rules language support IP/country lists, path/header matches, size constraints, and bot-score thresholds. Managed Rulesets (Cloudflare Managed, OWASP Core Ruleset, Free Managed) update without customer involvement; custom rules are tier-gated (5, 20, 100, or 1,000 by plan) . **Best for**: teams wanting edge request logic with managed WAF rulesets and predictable enterprise pricing.

- **[Fastly VCL](https://www.fastly.com/)**  
  Varnish Configuration Language dialect derived from Varnish 2.1.5, executing at fixed lifecycle hooks (`vcl_recv`, `vcl_backend_response`, etc.). Fastly's docs call its variant "a separate language" from modern Varnish—open-source Varnish 4.0 renamed hooks, so code does not paste cleanly . **VCL is fully supported**; Compute (WASM) is offered as an alternative for code-heavy work, not a forced migration . **Best for**: teams needing deep caching control and programmable request lifecycle hooks.

- **[AWS WAF](https://aws.amazon.com/waf/)**  
  Web ACLs composed of rules and rule groups, measured in **WCU (Web ACL Capacity Units)** with a 1,500 WCU default limit per Web ACL. Supports Count action before blocking, Bot Control, CAPTCHA/Challenge, and rate-based rules over 1–10 minute windows. Pricing: **$5/web ACL, $1/rule, $0.60/million requests**; Bot Control and fraud control priced separately . **Best for**: AWS-native teams wanting WAF integrated with CloudFront/ALB/API Gateway.

- **[Akamai Property Manager](https://www.akamai.com/)**  
  Nested-tree rule structure with inherited criteria—structurally different from Cloudflare's flat list or Fastly's sequential VCL. Behaviors are configured per property with inherited defaults. Akamai does **not cache responses carrying a Vary header** (except Accept-Encoding), while Fastly and Cloudflare will—a semantic default that causes cache hit ratio divergence in multi-CDN setups . **Best for**: enterprises with complex, inherited property configurations.

- **[LaunchDarkly](https://launchdarkly.com/)**  
  Feature flag platform with multi-dimensional targeting, segments, approval workflows, and audit logs (approvals and audit on Enterprise). **Guardian** guarded rollouts pause or roll back on metric regressions (Enterprise add-on). **AgentControl** provides runtime control of prompts, models, and agents. SDKs evaluate locally with streaming updates; server SDKs support local evaluation . Free Developer plan: unlimited seats/flags, 1,000 client MAU, 5 service connections. Foundation: pay-as-you-go at **$10/service connection + ~$8–10 per 1,000 client MAU** .

- **[Permit.io](https://www.permit.io/)**  
  Developer-first authorization-as-a-service wrapping OPA/Cedar, with SDKs and a hosted PDP. Pitches agent/MCP authorization alongside traditional app authz . **Best for**: teams wanting managed authorization with policy-as-code.

- **[Flagsmith](https://www.flagsmith.com/)**  
  Feature flag and remote configuration platform deployable as SaaS, private cloud, or fully on-premises including air-gapped—from an **open-source (BSD-3) core**. Boolean and multivariate flags, segments, percentage rollouts, scheduled flags, and remote config values. Edge API replicated across eight AWS regions for low-latency delivery. Governance (SAML, RBAC, change requests, audit logs) on Scale-Up; unlimited audit history and Okta/ADFS/LDAP on Enterprise .

## Open-Source GitHub Projects

- **[Open Policy Agent (OPA)](https://github.com/open-policy-agent/opa)**  
  CNCF policy engine (Rego) and the **de facto OSS standard policy decision point**, general-purpose and widely embedded. Answers "is this principal allowed to do this action on this resource, right now?" in milliseconds. For agentic AI, the principal is increasingly an agent acting on behalf of a user—OPA constrains sensitive-data reads and egress actions per request . **Best for**: any team needing externalized, auditable authorization policy across apps, microservices, and agents.

- **[Cerbos](https://github.com/cerbos/cerbos)**  
  Open-source, stateless authorization with human-readable policies; positions for app and agent/tool authz. Cross-listed to MCP gateway patterns. Independent venture-backed project (Cerbos Cloud managed option available) . **Best for**: teams wanting readable policy files and a lightweight PDP without OPA's Rego learning curve.

- **[Coraza](https://github.com/corazawaf/coraza)**  
  Go-based WAF engine, **actively maintained** and recommended for new self-hosted deployments in 2026. Works with **OWASP Core Rule Set (CRS)** for generic attack detection (SQLi, XSS, RCE, LFI/RFI, scanner detection). Tuning loop: deploy CRS at paranoia level 1 in detection-only mode, replay traffic, write targeted exclusions, promote to blocking once false-positive rate is under threshold (commonly <0.1% of legitimate requests), re-tune on every CRS release . **Best for**: self-hosted WAF at the reverse proxy when you need full control and zero license cost.

- **[ModSecurity](https://github.com/SpiderLabs/ModSecurity)**  
  Open-source WAF engine module for Apache, Nginx, and IIS. Still supported for existing Nginx fleets but **Coraza is recommended for new deployments** . Alone the engine does nothing—requires a rule set, most commonly OWASP CRS. **Cost caveat**: "free" shifts spend to engineering time—a senior security engineer's hourly rate exceeds a Cloudflare Pro monthly subscription, and poorly tuned ModSecurity either blocks legitimate traffic or becomes too permissive .

- **[Flagsmith (open-source core)](https://github.com/Flagsmith/flagsmith)**  
  BSD-3 licensed core of the Flagsmith platform. Self-hostable including air-gapped deployments. Boolean/multivariate flags, segments, percentage rollouts, remote config. Edge API replicated across eight AWS regions . **Best for**: security-conscious teams wanting feature flags with full deployment flexibility.

- **[Unleash](https://github.com/Unleash/unleash)**  
  Open-source feature flag platform with SDKs evaluating locally, streaming updates (SSE), and change requests. Comparison table shows Unleash as self-host/managed with free OSS tier, good SDK quality, and change requests for approval flows . **Best for**: teams wanting a mature self-hosted feature flag platform with streaming evaluation.

### Additional Strong Open-Source Options

- **RuleGo** — Lightweight, high-performance embedded Go rule engine for IoT edge computing, data integration, and complex business logic orchestration. Component-based with DAG routing, dynamic rule chain updates via Go plugins, and an optional Endpoint module for HTTP/MQTT/Kafka/gRPC/WebSocket/TCP/UDP inputs. Runs on Raspberry Pi 2 with ~19MB memory under concurrent load . **Best for**: IoT/edge scenarios needing embedded rule orchestration rather than HTTP request policy.
- **Ruleway** — Lightweight embeddable rule engine for device automation and edge applications (Dart, MIT, SQLite-backed) . **Best for**: Flutter/Dart-adjacent edge automation.

**Frameworks for building custom systems**: For **WAF/request-level edge rules**, **Coraza + OWASP CRS** is the recommended self-hosted path in 2026—you own tuning and false positives, but gain full control and zero license cost . For **authorization policy**, **OPA** is the default—it is the CNCF standard and likely already in production for non-AI authz . For **developer-friendly authz with readable policies**, **Cerbos** offers a gentler learning curve. For **feature flags with deployment flexibility**, **Flagsmith** (BSD-3, air-gap capable) or **Unleash** (streaming SSE) are the mature self-hosted choices . For **IoT/edge rule orchestration**, **RuleGo** provides a lightweight embedded engine . None of the open-source WAF options replicate Cloudflare's global anycast edge or managed ruleset update cadence—they run at your reverse proxy, not at 330 PoPs.

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- **Two distinct layers**: WAF/edge request rules (Cloudflare, Fastly, AWS, Akamai, Coraza, ModSecurity) govern HTTP traffic at the edge or reverse proxy. Authorization/feature-flag engines (OPA, Cerbos, Permit, LaunchDarkly, Flagsmith, Unleash) govern application decisions and runtime behavior. These are not interchangeable—a WAF does not answer "can this user access this record?" and OPA does not block SQL injection.
- **Styra DAS is discontinued**: Apple acqui-hired the core OPA maintainers and several engineers from Styra in August 2025; the company wound down, DAS and Enterprise OPA were discontinued/open-sourced, and `styra.com` no longer resolves (checked July 2026) . OPA itself is unaffected—it remains under CNCF with unchanged governance. Any remaining Styra DAS deployment is a migration item.
- **Rule semantics do not transfer across CDNs**: Akamai's nested tree with inherited criteria, Cloudflare's flat sequential list, and Fastly's sequential VCL hooks have fundamentally different execution models. A cache-key modification that runs early in Fastly's VCL might run after authentication elsewhere—breaking applications in ways that only appear under production traffic . Multi-CDN consistency requires explicit semantic normalization, not syntax translation.
- **"Free" WAF has engineering cost**: ModSecurity/CRS shifts spend to payroll—a senior security engineer's hourly rate exceeds a Cloudflare Pro subscription, and poor tuning either blocks legitimate traffic or becomes ineffective . Cloudflare Enterprise at 500M requests/month showed ~51% lower annual TCO than AWS WAF ($48,000 vs $98,400) due to flat-rate pricing vs per-request/per-rule billing .

---

**Made for platform engineers, security architects, and developers evaluating edge rules and policy decision infrastructure.**  
Let's make edge logic choices more open, execution-model-aware, and honestly scoped.
