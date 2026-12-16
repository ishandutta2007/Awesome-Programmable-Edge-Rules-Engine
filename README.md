# Awesome-Programmable-Edge-Rules-Engine

<p align="center">
  <img src="assets/banner.svg" alt="Awesome Programmable Edge Rules Engine" width="100%"/>
</p>

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <img src="https://img.shields.io/github/last-commit/ishandutta2007/Awesome-Programmable-Edge-Rules-Engine?style=flat-square&color=58a6ff" alt="Last Commit" />
  <img src="https://img.shields.io/github/stars/ishandutta2007/Awesome-Programmable-Edge-Rules-Engine?style=flat-square&color=a371f7" alt="Stars" />
  <img src="https://img.shields.io/github/forks/ishandutta2007/Awesome-Programmable-Edge-Rules-Engine?style=flat-square&color=f78166" alt="Forks" />
  <img src="https://img.shields.io/github/issues/ishandutta2007/Awesome-Programmable-Edge-Rules-Engine?style=flat-square&color=3fb950" alt="Issues" />
  <img src="https://img.shields.io/github/license/ishandutta2007/Awesome-Programmable-Edge-Rules-Engine?style=flat-square&color=8b949e" alt="License" />
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow&style=flat-square&color=58a6ff" /></a>
</p>

---

## 📊 Sector Overview & Market Dynamics

The **Programmable Edge Rules Engine** market spans two distinct but converging layers: **WAF/Edge Request Rules** (est. **$5.2B** in 2024, growing ~18% YoY) and **Authorization/Policy Decision Points** (est. **$3.8B** in 2024, growing ~22% YoY driven by zero-trust and agentic AI). The WAF/Edge layer is **moderately concentrated** with Cloudflare, Fastly, AWS, and Akamai controlling ~70% of enterprise spend, while the AuthZ/Feature-Flag layer is **highly fragmented** with 10+ viable vendors (OPA, Cerbos, Permit, LaunchDarkly, Flagsmith, Unleash, etc.) and strong open-source gravity—no single winner-take-all dynamic yet.

---

## 🏢 SaaS/Hosted Platforms

| Product | Category | Pricing (Starting Tier) | Free Tier / Trial Limits | Company Size (Revenue/Valuation) | Description |
|---------|----------|------------------------|--------------------------|----------------------------------|-------------|
| **[Akamai Property Manager](https://www.akamai.com/)** | WAF/Edge Rules | Custom enterprise pricing (~$50K+/yr starting) | 30-day free trial; limited to 1 property, 100 rules | **$3.6B revenue (2023)** • Public (AKAM) | Nested-tree rule structure with inherited criteria. Behaviors configured per property with inherited defaults. Does not cache responses with `Vary` header (except Accept-Encoding). Best for enterprises with complex, inherited property configurations. |
| **[Cloudflare Ruleset Engine](https://developers.cloudflare.com/ruleset-engine/)** | WAF/Edge Rules | **Pro: $20/mo** (5 custom rules) • **Business: $200/mo** (20 rules) • **Enterprise: custom** (1000+ rules) | **Free: 5 custom rules**, 100K requests/day, managed rulesets (OWASP CRS) included | **$1.3B revenue (2023)** • Public (NET) • **$20B+ market cap** | Flat, sequentially evaluated rule engine with Rust-based pipeline across 330+ anycast edges. Custom rules support IP/country lists, path/header matches, size constraints, bot-score thresholds. Managed Rulesets update automatically. Best for teams wanting edge request logic with managed WAF rulesets and predictable enterprise pricing. |
| **[Fastly VCL](https://www.fastly.com/)** | WAF/Edge Rules | **Pay-as-you-go: $0.12/GB** + $50/mo minimum • **Enterprise: custom** | **Free tier: $50/mo credit** (≈400 GB), full VCL access, 30-day log retention | **$500M+ revenue (2023)** • Public (FSLY) • **$2.5B+ market cap** | Varnish Configuration Language dialect executing at fixed lifecycle hooks (`vcl_recv`, `vcl_backend_response`, etc.). VCL fully supported; Compute (WASM) offered as alternative. Best for teams needing deep caching control and programmable request lifecycle hooks. |
| **[AWS WAF](https://aws.amazon.com/waf/)** | WAF/Edge Rules | **$5/mo per Web ACL** + **$1/mo per rule** + **$0.60/million requests** • Bot Control: $10/mo + $1/million requests | **AWS Free Tier: 1 Web ACL, 10 rules, 10M requests/mo for 12 months** | **$90B+ revenue (2023)** • Public (AMZN) • **$1.8T+ market cap** | Web ACLs composed of rules/rule groups measured in WCU (1,500 default limit). Supports Count action, Bot Control, CAPTCHA/Challenge, rate-based rules (1–10 min windows). Best for AWS-native teams wanting WAF integrated with CloudFront/ALB/API Gateway. |
| **[LaunchDarkly](https://launchdarkly.com/)** | Feature Flags / AuthZ | **Foundation: $10/service connection/mo + ~$8–10/1K client MAU** • **Enterprise: custom** (Guardian, AgentControl add-ons) | **Free Developer: unlimited seats/flags, 1,000 client MAU, 5 service connections** | **$300M+ ARR (2024)** • Private • **$3B+ valuation (2021 Series F)** | Feature flag platform with multi-dimensional targeting, segments, approval workflows, audit logs (Enterprise). Guardian guarded rollouts pause/roll back on metric regressions. AgentControl provides runtime control of prompts, models, agents. SDKs evaluate locally with streaming updates. |
| **[Permit.io](https://www.permit.io/)** | AuthZ / Policy | **Team: $499/mo** (10M decisions) • **Business: $1,999/mo** (50M decisions) • **Enterprise: custom** | **Free: 1M decisions/mo**, 5 environments, GitOps sync, 14-day audit log | **$20M+ ARR (2024)** • Private • **$100M+ valuation (2023 Series A)** | Developer-first authorization-as-a-service wrapping OPA/Cedar with SDKs and hosted PDP. Pitches agent/MCP authorization alongside traditional app authz. Best for teams wanting managed authorization with policy-as-code. |
| **[Flagsmith](https://www.flagsmith.com/)** | Feature Flags | **Scale-Up: $450/mo** (10M requests) • **Enterprise: custom** (unlimited audit, Okta/ADFS/LDAP) | **Free: 1M requests/mo**, 5 environments, 10 team members, self-hostable (open-source core) | **$10M+ ARR (2024)** • Private • **$50M+ valuation (2022 Series A)** | Feature flag & remote config platform deployable as SaaS, private cloud, or fully on-premises including air-gapped. Boolean/multivariate flags, segments, percentage rollouts, scheduled flags. Edge API replicated across 8 AWS regions. Governance on Scale-Up. |

---

## 🔓 Open-Source GitHub Projects

| Project | ⭐ GitHub_Stars | Category | Description |
|---------|---------|----------|-------------|
| **[Traefik](https://github.com/traefik/traefik)** | [![Stars](https://img.shields.io/github/stars/traefik/traefik?style=social&color=white)](https://github.com/traefik/traefik/stargazers) **66,049** | Edge Proxy / Ingress | Cloud-native application proxy with dynamic configuration, Let's Encrypt, middleware pipeline for auth, rate-limiting, buffering, and custom plugins. Runs at the edge/L7. |
| **[Caddy](https://github.com/caddyserver/caddy)** | [![Stars](https://img.shields.io/github/stars/caddyserver/caddy?style=social&color=white)](https://github.com/caddyserver/caddy/stargazers) **80,189** | Edge Proxy / Web Server | Modern web server with automatic HTTPS, CEL-based matchers, and extensible middleware. Excellent for edge termination with programmable rules. |
| **[Kong](https://github.com/Kong/kong)** | [![Stars](https://img.shields.io/github/stars/Kong/kong?style=social&color=white)](https://github.com/Kong/kong/stargazers) **44,484** | API Gateway / Edge | Cloud-native API gateway with plugin architecture for auth, rate-limiting, transformations, and serverless functions. Runs at edge or in-cluster. |
| **[Envoy](https://github.com/envoyproxy/envoy)** | [![Stars](https://img.shields.io/github/stars/envoyproxy/envoy?style=social&color=white)](https://github.com/envoyproxy/envoy/stargazers) **29,378** | Service Proxy / Edge | High-performance L7 proxy with xDS dynamic config, Lua/WASM filters, and extensive auth/rate-limit/tracing extensions. Foundation for Istio, Contour, Gloo. |
| **[Temporal](https://github.com/temporalio/temporal)** | [![Stars](https://img.shields.io/github/stars/temporalio/temporal?style=social&color=white)](https://github.com/temporalio/temporal/stargazers) **25,063** | Workflow / Durable Execution | Durable execution platform with programmable workflows, activities, and signals. Can model complex edge orchestration logic as code. |
| **[Open Policy Agent (OPA)](https://github.com/open-policy-agent/opa)** | [![Stars](https://img.shields.io/github/stars/open-policy-agent/opa?style=social&color=white)](https://github.com/open-policy-agent/opa/stargazers) **12,587** | AuthZ / Policy Engine | CNCF policy engine (Rego) and de facto OSS standard policy decision point. Answers "is this principal allowed?" in milliseconds. Best for externalized, auditable authorization across apps, microservices, and agents. |
| **[Cert-Manager](https://github.com/cert-manager/cert-manager)** | [![Stars](https://img.shields.io/github/stars/cert-manager/cert-manager?style=social&color=white)](https://github.com/cert-manager/cert-manager/stargazers) **14,208** | Certificate Management | Kubernetes-native certificate management controller. Automates TLS at the edge/in-cluster via ACME/Let's Encrypt. |
| **[Unleash](https://github.com/Unleash/unleash)** | [![Stars](https://img.shields.io/github/stars/Unleash/unleash?style=social&color=white)](https://github.com/Unleash/unleash/stargazers) **14,380** | Feature Flags | Open-source feature flag platform with local SDK evaluation, streaming updates (SSE), change requests, and approval flows. Mature self-hosted choice. |
| **[Flagsmith (open-source core)](https://github.com/Flagsmith/flagsmith)** | [![Stars](https://img.shields.io/github/stars/Flagsmith/flagsmith?style=social&color=white)](https://github.com/Flagsmith/flagsmith/stargazers) **10,610** | Feature Flags | BSD-3 licensed core. Self-hostable including air-gapped. Boolean/multivariate flags, segments, percentage rollouts, remote config. Edge API across 8 AWS regions. |
| **[Kyverno](https://github.com/kyverno/kyverno)** | [![Stars](https://img.shields.io/github/stars/kyverno/kyverno?style=social&color=white)](https://github.com/kyverno/kyverno/stargazers) **8,445** | Policy Engine (K8s) | Kubernetes-native policy engine for validate/mutate/generate using declarative policies. No new language—uses K8s manifests. |
| **[ModSecurity](https://github.com/SpiderLabs/ModSecurity)** | [![Stars](https://img.shields.io/github/stars/SpiderLabs/ModSecurity?style=social&color=white)](https://github.com/SpiderLabs/ModSecurity/stargazers) **9,915** | WAF Engine | Open-source WAF module for Apache, Nginx, IIS. Requires rule set (OWASP CRS). Still supported for existing Nginx fleets; **Coraza recommended for new deployments**. |
| **[Cerbos](https://github.com/cerbos/cerbos)** | [![Stars](https://img.shields.io/github/stars/cerbos/cerbos?style=social&color=white)](https://github.com/cerbos/cerbos/stargazers) **4,689** | AuthZ / Policy Engine | Open-source, stateless authorization with human-readable policies. Positions for app and agent/tool authz. Lightweight PDP without Rego learning curve. |
| **[Coraza](https://github.com/corazawaf/coraza)** | [![Stars](https://img.shields.io/github/stars/corazawaf/coraza?style=social&color=white)](https://github.com/corazawaf/coraza/stargazers) **4,110** | WAF Engine | Go-based WAF engine, actively maintained and recommended for new self-hosted deployments in 2026. Works with OWASP CRS for generic attack detection. |
| **[OpenZiti](https://github.com/openziti/ziti)** | [![Stars](https://img.shields.io/github/stars/openziti/ziti?style=social&color=white)](https://github.com/openziti/ziti/stargazers) **4,545** | Zero-Trust Network | Zero-trust overlay network with programmable edge routers, identity-based policies, and SDKs for embedding zero-trust into applications. |
| **[RuleGo](https://github.com/rulego/rulego)** | [![Stars](https://img.shields.io/github/stars/rulego/rulego?style=social&color=white)](https://github.com/rulego/rulego/stargazers) **1,650** | Rule Engine (IoT/Edge) | Lightweight, high-performance embedded Go rule engine for IoT edge computing, data integration, and complex business logic orchestration. Component-based with DAG routing. Runs on Raspberry Pi 2 with ~19MB memory. |

### 🛠 Additional Strong Open-Source Options

- **Ruleway** — Lightweight embeddable rule engine for device automation and edge applications (Dart, MIT, SQLite-backed). Best for Flutter/Dart-adjacent edge automation.
- **OpenResty** — Nginx + LuaJIT platform for building programmable edge logic; powers Kong, APISIX, and many custom WAF/edge solutions.

---

## 🏗 Frameworks for Building Custom Systems

| Use Case | Recommended Stack | Notes |
|----------|-------------------|-------|
| **WAF / Request-Level Edge Rules** | **Coraza + OWASP CRS** | Recommended self-hosted path in 2026. You own tuning and false positives, but gain full control and zero license cost. |
| **Authorization Policy** | **OPA** | CNCF standard, likely already in production for non-AI authz. General-purpose, widely embedded. |
| **Developer-Friendly AuthZ** | **Cerbos** | Readable policy files, lightweight PDP, gentler learning curve than Rego. |
| **Feature Flags (Deployment Flexibility)** | **Flagsmith** (BSD-3, air-gap capable) or **Unleash** (streaming SSE) | Mature self-hosted choices with different strengths. |
| **IoT / Edge Rule Orchestration** | **RuleGo** | Lightweight embedded engine for device-level logic. |

> ⚠️ **None of the open-source WAF options replicate Cloudflare's global anycast edge or managed ruleset update cadence**—they run at your reverse proxy, not at 330+ PoPs.

---

## 🤝 How to Contribute

1. **Fork** the repo.
2. **Add/edit entries** in `README.md` (follow existing table format).
3. **Include**: name, link, 1–2 sentence description, category, pricing, free tier, company size (for SaaS), GitHub_Stars (for OSS).
4. **Submit PR** with a short explanation.

⭐ **Star the repo if you find it useful!**

---

## ⚖️ Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- **Two distinct layers**: WAF/edge request rules (Cloudflare, Fastly, AWS, Akamai, Coraza, ModSecurity) govern HTTP traffic at the edge or reverse proxy. Authorization/feature-flag engines (OPA, Cerbos, Permit, LaunchDarkly, Flagsmith, Unleash) govern application decisions and runtime behavior. These are not interchangeable—a WAF does not answer "can this user access this record?" and OPA does not block SQL injection.
- **Styra DAS is discontinued**: Apple acqui-hired the core OPA maintainers and several engineers from Styra in August 2025; the company wound down, DAS and Enterprise OPA were discontinued/open-sourced, and `styra.com` no longer resolves (checked July 2026). OPA itself is unaffected—it remains under CNCF with unchanged governance. Any remaining Styra DAS deployment is a migration item.
- **Rule semantics do not transfer across CDNs**: Akamai's nested tree with inherited criteria, Cloudflare's flat sequential list, and Fastly's sequential VCL hooks have fundamentally different execution models. A cache-key modification that runs early in Fastly's VCL might run after authentication elsewhere—breaking applications in ways that only appear under production traffic. Multi-CDN consistency requires explicit semantic normalization, not syntax translation.
- **"Free" WAF has engineering cost**: ModSecurity/CRS shifts spend to payroll—a senior security engineer's hourly rate exceeds a Cloudflare Pro subscription, and poor tuning either blocks legitimate traffic or becomes ineffective. Cloudflare Enterprise at 500M requests/month showed ~51% lower annual TCO than AWS WAF ($48,000 vs $98,400) due to flat-rate pricing vs per-request/per-rule billing.

---

## 📈 Star History

[![Star History Chart](https://star-history.dera.page/svg?repos=ishandutta2007/Awesome-Programmable-Edge-Rules-Engine&type=date&legend=top-left)](https://star-history.dera.page/#ishandutta2007/Awesome-Programmable-Edge-Rules-Engine&type=date&legend=top-left)
[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Programmable-Edge-Rules-Engine&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Programmable-Edge-Rules-Engine&type=date&legend=top-left)

---

## 💖 Support

Thank you for checking out this curated list! If you found it useful, please consider:

- ⭐ **Starring** this repository
- 🍴 **Forking** and contributing your favorite tools
- 📢 **Sharing** with your network
- ☕ **Buying me a coffee** via [GitHub Sponsors](https://github.com/sponsors/ishandutta2007)

Your support keeps this list updated and maintained for the community!

---

<p align="center">
  <strong>Made for platform engineers, security architects, and developers evaluating edge rules and policy decision infrastructure.</strong><br>
  Let's make edge logic choices more open, execution-model-aware, and honestly scoped. 🚀
</p>
