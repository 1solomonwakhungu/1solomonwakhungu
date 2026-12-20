<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
  <img src="assets/banner-light.svg" alt="Solomon Wakhungu. Senior Software Engineer at Credera (ex-Amazon, Aviatrix). 25+ merged PRs in Terraform, Helm, VictoriaMetrics, Ollama, Trivy, and Hugo. Creator of 8 live tools on harlo.dev." width="100%">
</picture>

<p>
  <a href="https://harlo.dev/"><img src="https://img.shields.io/badge/Website-harlo.dev-1f6feb" alt="Website"></a>
  <a href="https://www.linkedin.com/in/solomon-wakhungu-2712791bb/"><img src="https://img.shields.io/badge/LinkedIn-Solomon%20Wakhungu-0A66C2" alt="LinkedIn"></a>
  <a href="https://github.com/1solomonwakhungu/homebrew-tap"><img src="https://img.shields.io/badge/Homebrew-1solomonwakhungu%2Ftap-FBB040?logo=homebrew&logoColor=black" alt="Homebrew Tap"></a>
  <a href="https://huggingface.co/solomoniw"><img src="https://img.shields.io/badge/Hugging%20Face-solomoniw-FFD21E?logo=huggingface&logoColor=black" alt="Hugging Face"></a>
  <a href="https://hub.xerj.org/contributors/1solomonwakhungu"><img src="https://hub.xerj.org/contributors/1solomonwakhungu/badge.svg" alt="XERJ Corpus Hub contributor"></a>
</p>

**Solomon Wakhungu** is a Houston-based Senior Software Engineer at **Credera** (formerly **Amazon**, **Aviatrix**, and **Neurescence**) and the creator of **[harlo.dev](https://harlo.dev)**. He builds AWS and Kubernetes platforms, local-first developer tools in Go, TypeScript, and Python, and deterministic AI agent infrastructure around MCP, SQLite, and vLLM.

- **Upstream open source:** 25+ merged PRs across 15 upstream repositories including HashiCorp `terraform-provider-aws`, CNCF `helm/helm`, `VictoriaMetrics`, `ollama/ollama`, `aquasecurity/trivy`, `gohugoio/hugo`, `go-playground/validator`, `Nike-Inc/hal`, `devcontainers`, `hashgraph-online/hol-guard`, `openrig`, and Aviatrix.
- **Systems & AI tooling:** Creator of [kFLEET](https://kfleet.harlo.dev) (14 MB Go multi-cluster Kubernetes control plane + MCP server), [gronify](https://gronify.harlo.dev) (1,000 MiB JSON flattened in 3.63s at 65 MiB RSS), [sidefx](https://sidefx.harlo.dev), [compact-ledger](https://compact-ledger.harlo.dev), [handoff-verify](https://handoff-verify.harlo.dev), [action-hub](https://github.com/1solomonwakhungu/action-hub) (10,000 tools and 5,000 skills indexed in ~600 baseline tokens), [Tonal](https://tonal.harlo.dev), [discord-cli](https://github.com/1solomonwakhungu/discord-cli) (89 commands across 20 groups), and [CallForge-1B](https://huggingface.co/solomoniw/CallForge-1B-v2).
- **Production scale:** Built an Amazon Alexa skill serving 407,000+ monthly requests on AWS Lambda, S3, and DynamoDB; automated 4-cloud (AWS, GCP, Azure, OCI) infrastructure in Go and Terraform at Aviatrix; maintained a scientific imaging platform serving 5,000+ researchers and 130,000+ images at Neurescence.
- **Background & credentials:** Computer Science at The University of Texas at Dallas · Databricks Certified Data Engineer Professional · 8 live apps on [harlo.dev](https://harlo.dev) · 6 PyPI packages · 7 Homebrew tap tools.

## Merged upstream (25+ PRs)

| Project | What I changed |
|---|---|
| [hashicorp/terraform-provider-aws](https://github.com/hashicorp/terraform-provider-aws/pull/48962) | Fixed a perpetual in-place diff on ActiveMQ brokers where `shared_resources` stayed unset after refresh. Closed two issues. |
| [helm/helm](https://github.com/helm/helm/pull/32339) | Made `get-helm-3` and `get-helm-4` bypass stale CDN responses so machines running the installer after a release get the same Helm version. |
| [VictoriaMetrics/VictoriaMetrics](https://github.com/VictoriaMetrics/VictoriaMetrics/pull/11258) | Added `.Interval` to `vmalert` templates so alert annotations and dashboard links can reference the group's evaluation interval directly. |
| [ollama/ollama](https://github.com/ollama/ollama/pull/19849) | Guarded slice bounds in the `server` registry challenge `getValue` helper. |
| [aquasecurity/trivy](https://github.com/aquasecurity/trivy/pull/11711) | Handled malformed `Fn::Select` and `Fn::FindInMap` intrinsics safely in Trivy's CloudFormation scanner. |
| [gohugoio/hugo](https://github.com/gohugoio/hugo/pulls?q=is%3Apr+author%3A1solomonwakhungu+is%3Amerged) | Two merged PRs: formatted IPv6 hosts in `BaseURL.WithPort` ([#15633](https://github.com/gohugoio/hugo/pull/15633)) and guarded reversed bounds in permalink slices ([#15634](https://github.com/gohugoio/hugo/pull/15634)). |
| [go-playground/validator](https://github.com/go-playground/validator/pull/1697) | Added BIP-350 Bech32m checksum and padding validation support to `btc_addr_bech32`. |
| [Nike-Inc/hal](https://github.com/Nike-Inc/hal/pull/161) | Accepted missing `Lambda-Runtime-Trace-Id` headers in Nike's AWS Lambda Go runtime library. |
| [devcontainers/devcontainers.github.io](https://github.com/devcontainers/devcontainers.github.io/pull/761) | Added `typst-dev-container` to the official Dev Containers template collection. |
| [hashgraph-online/hol-guard](https://github.com/hashgraph-online/hol-guard/pull/9500) | Contributed `sidefx` MCP proxy integration for write-ahead agent mutation safety. |
| [Sagargupta16/awesome-mcp-servers](https://github.com/Sagargupta16/awesome-mcp-servers/pull/1453) | Added `sidefx` to the curated Awesome MCP Servers directory under Developer Tools. |
| [YDX-2147483647/best-of-typst](https://github.com/YDX-2147483647/best-of-typst/pull/611) | Added `typst-dev-container` to the curated Typst directory. |
| [mvschwarz/openrig](https://github.com/mvschwarz/openrig/pulls?q=is%3Apr+author%3A1solomonwakhungu+is%3Amerged) | Four merged daemon fixes: retries after transient provider failures, factual startup-exit errors, retained queue-wake diagnostics, and opt-in end-to-end tests. |
| [Aviatrix Terraform modules & lab docs](https://github.com/search?q=author%3A1solomonwakhungu+is%3Apr+is%3Amerged+org%3Aterraform-aviatrix-modules+org%3AAviatrixSystems&type=pullrequests) | Nine merged PRs across `terraform-aviatrix-gcp-edge-demo` and `avxlabs-docs`, including an Edge ZTP ISO fix and CI checks for the course content pipeline. |

## Infrastructure for AI agents

**[sidefx](https://github.com/1solomonwakhungu/sidefx)** &nbsp;[![PyPI](https://img.shields.io/pypi/v/sidefx)](https://pypi.org/project/sidefx/) [![downloads](https://img.shields.io/pypi/dm/sidefx)](https://pypi.org/project/sidefx/) [![Listed in Awesome MCP Servers](https://sagargupta.online/awesome-mcp-servers/badge.svg)](https://github.com/Sagargupta16/awesome-mcp-servers)<br>
Zero-dependency Python SQLite WAL write-ahead effects journal and transparent stdio MCP proxy preventing duplicate external writes (`git push`, `gh`, webhooks, MCP mutations) after timeouts or crashes (+0.02 ms median read passthrough, 6/6 fault-injection suite). On PyPI and Homebrew. [Site](https://sidefx.harlo.dev)

**[compact-ledger](https://github.com/1solomonwakhungu/compact-ledger)** &nbsp;[![PyPI](https://img.shields.io/pypi/v/compact-ledger)](https://pypi.org/project/compact-ledger/) [![downloads](https://img.shields.io/pypi/dm/compact-ledger)](https://pypi.org/project/compact-ledger/)<br>
Deterministic, zero-LLM `PreCompact`/`SessionStart` memory hook that preserves pinned rules, failing test trajectories, and edit-thrash warnings across compaction (11.7 ms on 162 KB transcripts). On PyPI and Homebrew. [Site](https://compact-ledger.harlo.dev)

**[handoff-verify](https://github.com/1solomonwakhungu/handoff-verify)** &nbsp;[![PyPI](https://img.shields.io/pypi/v/handoff-verify)](https://pypi.org/project/handoff-verify/) [![downloads](https://img.shields.io/pypi/dm/handoff-verify)](https://pypi.org/project/handoff-verify/)<br>
Deterministic, zero-LLM transcript and citation verifier catching hallucinated `path:line` pointers, altered code quotes, and false completeness claims (100% precision and recall on 32 seeded cases at 0.60 ms median). On PyPI and Homebrew. [Site](https://handoff-verify.harlo.dev)

**[action-hub](https://github.com/1solomonwakhungu/action-hub)** &nbsp;[![release](https://img.shields.io/github/v/release/1solomonwakhungu/action-hub)](https://github.com/1solomonwakhungu/action-hub/releases)<br>
Indexed, on-demand meta-MCP layer that replaces eager tool-schema bloat with a single cache-stable search/load/execute tool (~600 baseline tokens vs. millions for large fleets). Load-tested at 44 MCP servers, 10,000 tools, and 5,000 skills. [Explainer](https://1solomonwakhungu.github.io/action-hub/)

**[CallForge-1B](https://huggingface.co/solomoniw/CallForge-1B-v2)** &nbsp;[![Hugging Face](https://img.shields.io/badge/Hugging%20Face-v0%20%7C%20v1%20%7C%20v2-FFD21E?logo=huggingface&logoColor=black)](https://huggingface.co/solomoniw/CallForge-1B-v2)<br>
Apache-2.0 fine-tuned 1B function-calling LLM (v0/v1/v2 on Hugging Face, 880+ direct downloads) built on `openbmb/MiniCPM5-1B`: 84.8% adversarial stress suite, 80.2% private eval, and 62.2% hash-pinned BFCL v3.

**[contexto](https://github.com/VentureForgre/contexto)** &nbsp;[![release](https://img.shields.io/github/v/release/VentureForgre/contexto)](https://github.com/VentureForgre/contexto/releases)<br>
Zero-dependency local proxy that keeps Claude Code and Codex requests under a fixed token bound by paging older turns to disk verbatim and exposing MCP search tools to recall them, with reproducible recall and cost benchmarks.

**[googlemcp](https://github.com/1solomonwakhungu/googlemcp)** &nbsp;[![PyPI](https://img.shields.io/pypi/v/googlemcp)](https://pypi.org/project/googlemcp/) [![downloads](https://img.shields.io/pypi/dm/googlemcp)](https://pypi.org/project/googlemcp/)<br>
Local stdio MCP server for your own Google account covering 19 Google APIs (Gmail, Calendar, Drive, Tasks, YouTube, Analytics, Search Console, Photos, and more). Read-only by default, with per-product write opt-ins, a second opt-in for destructive tools, and Terraform for API enablement.

**[runpod-vllm-deployer](https://github.com/1solomonwakhungu/runpod-vllm-deployer)** &nbsp;[![PyPI](https://img.shields.io/pypi/v/runpod-vllm-deployer)](https://pypi.org/project/runpod-vllm-deployer/) [![downloads](https://img.shields.io/pypi/dm/runpod-vllm-deployer)](https://pypi.org/project/runpod-vllm-deployer/) [![skills.sh](https://skills.sh/b/1solomonwakhungu/runpod-vllm-deployer)](https://skills.sh/1solomonwakhungu/runpod-vllm-deployer)<br>
Python CLI for deploying OpenAI-compatible vLLM servers to RunPod GPUs (A40-B200). Plans offline, requires confirmation before billable creation or teardown, verifies readiness, and runs deterministic smoke tests. [Site](https://vllm.harlo.dev)

## Kubernetes & cloud platform

**[kfleet](https://github.com/1solomonwakhungu/kfleet)** &nbsp;[![release](https://img.shields.io/github/v/release/1solomonwakhungu/kfleet)](https://github.com/1solomonwakhungu/kfleet/releases)<br>
Read-only control plane for a fleet of Kubernetes clusters: a 14 MB Go hub with an embedded Primer React UI, SQLite operational timeline, drift checks, and a built-in read-only MCP server. Each cluster agent needs only three read rules and no central kubeconfigs. [Site](https://kfleet.harlo.dev)

**[go-production-api-starter](https://github.com/1solomonwakhungu/go-production-api-starter)**<br>
Production-oriented Go REST API reference: clean layered architecture, JWT auth, structured logging (`log/slog`), graceful shutdown, PostgreSQL, Kubernetes manifests, Terraform, and CI.

**AWS Terraform modules:** [terraform-aws-private-llm](https://github.com/1solomonwakhungu/terraform-aws-private-llm) (Ollama + Open WebUI + Caddy auto-TLS), [terraform-aws-eks](https://github.com/1solomonwakhungu/terraform-aws-eks), [terraform-aws-vpc](https://github.com/1solomonwakhungu/terraform-aws-vpc), and [terraform-aws-ecs-fargate](https://github.com/1solomonwakhungu/terraform-aws-ecs-fargate).

## Developer tools & design systems

**[gronify](https://github.com/1solomonwakhungu/gronify)** &nbsp;[![npm](https://img.shields.io/npm/v/gronify)](https://www.npmjs.com/package/gronify) [![downloads](https://img.shields.io/npm/dm/gronify)](https://www.npmjs.com/package/gronify) [![skills.sh](https://skills.sh/b/1solomonwakhungu/gronify)](https://skills.sh/1solomonwakhungu/gronify)<br>
Streaming gron-style CLI on npm and Homebrew that flattens, searches, and unflattens gigabyte-scale JSON and JSON Lines with low memory use (1,000 MiB flattened in 3.63 s at 65 MiB RSS). [Site](https://gronify.harlo.dev)

**[tonal](https://github.com/1solomonwakhungu/tonal)**<br>
Editorial tonal UI design system and shadcn-compatible component registry built with 12 flat surface CSS tokens, Soft Pill and Commerce modes, dark theme, and zero heavy dependencies. Powers [harlo.dev](https://harlo.dev). [Site](https://tonal.harlo.dev)

**[discord-cli](https://github.com/1solomonwakhungu/discord-cli)** &nbsp;[![PyPI](https://img.shields.io/pypi/v/discordcli-agents)](https://pypi.org/project/discordcli-agents/) [![downloads](https://img.shields.io/pypi/dm/discordcli-agents)](https://pypi.org/project/discordcli-agents/) [![skills.sh](https://skills.sh/b/1solomonwakhungu/discord-cli)](https://skills.sh/1solomonwakhungu/discord-cli)<br>
Headless, REST-first Discord CLI (v1.9.0) for scripts, CI, and AI agents with 89 commands across 20 groups, deterministic safety policies, runtime JSON Schemas, human selectors, zero-gateway webhooks, Distroless Docker image, GitHub Action, bundled man page, and installable agent skill.

**[typst-dev-container](https://github.com/1solomonwakhungu/typst-dev-container)** &nbsp;[![stars](https://img.shields.io/github/stars/1solomonwakhungu/typst-dev-container?style=flat)](https://github.com/1solomonwakhungu/typst-dev-container) [![skills.sh](https://skills.sh/b/1solomonwakhungu/typst-dev-container)](https://skills.sh/1solomonwakhungu/typst-dev-container)<br>
Reproducible multi-arch Typst + Pandoc + Rust dev container (~132 MB compressed) published to `ghcr.io` with automated weekly smoke-tested updates; accepted into the official Dev Containers template collection. [Site](https://typst.harlo.dev)

**[openrig](https://github.com/1solomonwakhungu/openrig)**<br>
Fork of OpenRig for local multi-agent coding topologies with native runtime adapters across 10+ coding CLIs, installable via Homebrew.

## Install via Homebrew

```bash
brew tap 1solomonwakhungu/tap
brew install --cask kfleet          # Local multi-cluster Kubernetes quickstart CLI
brew install gronify                # Streaming greppable JSON CLI
brew install sidefx                 # Write-ahead SQLite effects journal & stdio MCP proxy
brew install compact-ledger         # Deterministic PreCompact/SessionStart memory hook
brew install handoff-verify         # Deterministic agent transcript & citation verifier
brew install discordcli-agents      # Headless Discord CLI (installs `discord-cli`)
brew install openrig                # Multi-agent coding topology control plane (`rig`, `openrig-tui`)
```

See [1solomonwakhungu/homebrew-tap](https://github.com/1solomonwakhungu/homebrew-tap) for caveats and dependencies.

## Homelab

[homeserver-infra](https://github.com/1solomonwakhungu/homeserver-infra) manages Proxmox VM racks with Terraform and Terragrunt. [homelab-core](https://github.com/1solomonwakhungu/homelab-core) documents routing, Prometheus/Grafana observability, backup/restore practices, and incident runbooks.
