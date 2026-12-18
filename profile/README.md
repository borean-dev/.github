# Borea

Practical, deterministic software tools for engineering, finance, data operations, and specialty trades — instant browser calculators backed by open-source CLIs, MCP servers, and GitHub Actions.

Explore the full directory at **[borean.dev](https://borean.dev)**.

## Open-Source Developer Tools, CI Actions & MCP Servers

| Repository | What it does | Channels | Hosted Tool |
|---|---|---|---|
| **[invoicelint](https://github.com/borean-dev/invoicelint)** | Validate UBL 2.1 invoices & credit notes against 70 EN 16931 & Peppol rules | CLI · MCP · GitHub Action | [invoicelint.borean.dev](https://invoicelint.borean.dev) |
| **[mcp-contract-ci](https://github.com/borean-dev/mcp-contract-ci)** | Snapshot MCP servers and catch breaking schema changes in CI | CLI · GitHub Action | [mcpcontract.borean.dev](https://mcpcontract.borean.dev) |
| **[dockrows](https://github.com/borean-dev/dockrows)** | Extract packing slips & delivery notes into clean CSV/JSON rows | CLI · MCP | [dockrows.borean.dev](https://dockrows.borean.dev) |
| **[feedgate](https://github.com/borean-dev/feedgate)** | Validate supplier CSV feeds against contracts & quarantine bad rows | CLI · GitHub Action | [feedgate.borean.dev](https://feedgate.borean.dev) |
| **[retrylens](https://github.com/borean-dev/retrylens)** | Rank flaky tests, P95 regressions & wasted CI spend from JUnit XML | CLI · GitHub Action | [retrylens.borean.dev](https://retrylens.borean.dev) |
| **[licguard](https://github.com/borean-dev/licguard)** | Enforce SPDX license policies & export CycloneDX 1.5 / SPDX 2.3 SBOMs | CLI · MCP · GitHub Action | [licguard.borean.dev](https://licguard.borean.dev) |
| **[ddlwatch](https://github.com/borean-dev/ddlwatch)** | Catch table-locking PostgreSQL migrations in CI with safe rewrites | CLI · MCP · GitHub Action | [ddlwatch.borean.dev](https://ddlwatch.borean.dev) |
| **[planbrake](https://github.com/borean-dev/planbrake)** | Gate destructive Terraform & OpenTofu plan changes with zero secret leaks | CLI · MCP · GitHub Action | [planbrake.borean.dev](https://planbrake.borean.dev) |
| **[specdiff](https://github.com/borean-dev/specdiff)** | Diff OpenAPI 3.0 & 3.1 contracts in CI and emit changelogs & SARIF | CLI · MCP · GitHub Action | [specdiff.borean.dev](https://specdiff.borean.dev) |

## All 20 Live Web Tools on `borean.dev`

- **Finance & Accounting:** [PayoutMatch](https://payoutmatch.borean.dev) · [InvoiceLint](https://invoicelint.borean.dev) · [MonthSpread](https://monthspread.borean.dev) · [SplitDue](https://splitdue.borean.dev) · [LandedCost](https://landed.borean.dev) · [TriMatch](https://trimatch.borean.dev)
- **Engineering, CI & Data:** [MCP Contract CI](https://mcpcontract.borean.dev) · [FeedGate](https://feedgate.borean.dev) · [RetryLens](https://retrylens.borean.dev) · [LicGuard](https://licguard.borean.dev) · [DDLWatch](https://ddlwatch.borean.dev) · [PlanBrake](https://planbrake.borean.dev) · [SpecDiff](https://specdiff.borean.dev)
- **Receiving & Trade Estimating:** [DockRows](https://dockrows.borean.dev) · [SignQuote](https://signquote.borean.dev) · [PostTally](https://posttally.borean.dev) · [SlabCalc](https://slabcalc.borean.dev) · [PanelCut](https://panelcut.borean.dev) · [InkQuote](https://inkquote.borean.dev) · [RoofBOM](https://roofbom.borean.dev)

Contact: `support@borean.dev`
| **[ProtoDiff](https://github.com/borean-dev/protodiff)** | Catch wire-breaking Protobuf and gRPC schema changes in CI with SARIF, GitHub annotations, and MCP. | CLI · GitHub Action · MCP | [protodiff.borean.dev](https://protodiff.borean.dev) |
| **[EnvGuard](https://github.com/borean-dev/envguard)** | Validate .env, Docker Compose, and Kubernetes contracts in CI without ever logging secret values. | CLI · GitHub Action · MCP | [envguard.borean.dev](https://envguard.borean.dev) |
| **[CronLint](https://github.com/borean-dev/cronlint)** | Catch DST traps, impossible cron dates, and schedule overlap storms across cron, K8s, and systemd. | CLI · GitHub Action · MCP | [cronlint.borean.dev](https://cronlint.borean.dev) |
| **[KubeGate](https://github.com/borean-dev/kubegate)** | Block privileged Kubernetes pods, root Dockerfiles, missing probes, and RBAC hazards in CI. | CLI · GitHub Action · MCP | [kubegate.borean.dev](https://kubegate.borean.dev) |
| **[IAMLeast](https://github.com/borean-dev/iamleast)** | Audit AWS IAM policies in CI for privilege escalation, wildcards, and over-scoped grants. | CLI · GitHub Action · MCP | [iamleast.borean.dev](https://iamleast.borean.dev) |
| **[CSPForge](https://github.com/borean-dev/cspforge)** | Audit Content Security Policy and HTTP security headers in CI for XSS and script bypasses. | CLI · GitHub Action · MCP | [cspforge.borean.dev](https://cspforge.borean.dev) |
| **[GHALint](https://github.com/borean-dev/ghalint)** | Block risky GitHub Actions workflows, script injection, mutable tags, and token abuse in CI. | CLI · GitHub Action · MCP | [ghalint.borean.dev](https://ghalint.borean.dev) |
| **[JWTLint](https://github.com/borean-dev/jwtlint)** | Audit JWT tokens, JWKS keysets, and OIDC verifier configs in CI for alg:none and key leaks. | CLI · GitHub Action · MCP | [jwtlint.borean.dev](https://jwtlint.borean.dev) |
| **[CORSGate](https://github.com/borean-dev/corsgate)** | Audit CORS headers, origin regex bypasses, and credentialed reflection vulnerabilities in CI. | CLI · GitHub Action · MCP | [corsgate.borean.dev](https://corsgate.borean.dev) |
| **[S3Guard](https://github.com/borean-dev/s3guard)** | Audit S3 bucket policies, Terraform, and CloudFormation in CI for public buckets and TLS gaps. | CLI · GitHub Action · MCP | [s3guard.borean.dev](https://s3guard.borean.dev) |
| **[DMARCLint](https://github.com/borean-dev/dmarclint)** | Audit SPF, DKIM, DMARC, and MTA-STS email DNS policies in CI for spoofing and lookup limits. | CLI · GitHub Action · MCP | [dmarclint.borean.dev](https://dmarclint.borean.dev) |
| **[CertLint](https://github.com/borean-dev/certlint)** | Audit X.509 TLS certificates, CSRs, chains, and PEM keys in CI for SHA-1, expiry, and weak keys. | CLI · GitHub Action · MCP | [certlint.borean.dev](https://certlint.borean.dev) |
| **[SGBrake](https://github.com/borean-dev/sgbrake)** | Audit AWS security groups, Terraform, and CloudFormation in CI for open firewall ports. | CLI · GitHub Action · MCP | [sgbrake.borean.dev](https://sgbrake.borean.dev) |
| **[OAuthLint](https://github.com/borean-dev/oauthlint)** | Audit OAuth 2.1 clients, OIDC discovery, and auth URLs in CI for PKCE and open redirects. | CLI · GitHub Action · MCP | [oauthlint.borean.dev](https://oauthlint.borean.dev) |
| **[MCPGuard](https://github.com/borean-dev/mcpguard)** | Audit MCP server manifests in CI for tool poisoning, rug-pull drift, hidden Unicode, and SSRF. | CLI · GitHub Action · MCP | [mcpguard.borean.dev](https://mcpguard.borean.dev) |
| **[LLMGate](https://github.com/borean-dev/llmgate)** | Audit LLM system prompts and agent tools in CI against OWASP LLM Top 10 injection and PII risks. | CLI · GitHub Action · MCP | [llmgate.borean.dev](https://llmgate.borean.dev) |
| **[PGSec](https://github.com/borean-dev/pgsec)** | Audit PostgreSQL pg_hba.conf, postgresql.conf, and SQL roles in CI against CIS security checks. | CLI · GitHub Action · MCP | [pgsec.borean.dev](https://pgsec.borean.dev) |
| **[SRIHash](https://github.com/borean-dev/srihash)** | Audit HTML and CDN script tags in CI for missing Subresource Integrity hashes and CSP drift. | CLI · GitHub Action · MCP | [srihash.borean.dev](https://srihash.borean.dev) |
| **[SBOMVuln](https://github.com/borean-dev/sbomvuln)** | Audit CycloneDX and SPDX SBOMs in CI for NTIA and EU CRA compliance, PURL validity, and VEX triage. | CLI · GitHub Action · MCP | [sbomvuln.borean.dev](https://sbomvuln.borean.dev) |
| **[RBACLint](https://github.com/borean-dev/rbaclint)** | Audit Kubernetes RBAC manifests in CI for cluster-admin escalation, wildcards, and secret access. | CLI · GitHub Action · MCP | [rbaclint.borean.dev](https://rbaclint.borean.dev/) |
| **[NetPolSim](https://github.com/borean-dev/netpolsim)** | Simulate Kubernetes NetworkPolicy reachability in CI to catch exposed pods and missing egress. | CLI · GitHub Action · MCP | [netpolsim.borean.dev](https://netpolsim.borean.dev/) |
| **[NginxSec](https://github.com/borean-dev/nginxsec)** | Audit Nginx configs in CI for alias traversal, proxy SSRF, weak TLS, and missing security headers. | CLI · GitHub Action · MCP | [nginxsec.borean.dev](https://nginxsec.borean.dev/) |
| **[WebhookSec](https://github.com/borean-dev/webhooksec)** | Audit webhook handlers in CI for timing attacks, raw-body bugs, replay windows, and SSRF. | CLI · GitHub Action · MCP | [webhooksec.borean.dev](https://webhooksec.borean.dev/) |
