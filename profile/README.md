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
