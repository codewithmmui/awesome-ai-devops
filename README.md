<div align="center">

<img src="assets/awesome-ai-devops.png" alt="Awesome AI DevOps: 43 open-source AI tools for DevOps, SRE and Kubernetes" width="520">

# 🤖 Awesome AI DevOps [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

**A curated list of AI agents, MCP servers and LLM tools for DevOps, SRE, Kubernetes, IaC and CI/CD.**

Stop copy-pasting `kubectl` errors into a chatbot. These are the open-source tools that put AI directly into your clusters, pipelines and terminals.

[![GitHub stars](https://img.shields.io/github/stars/codewithmmui/awesome-ai-devops?style=social)](https://github.com/codewithmmui/awesome-ai-devops/stargazers)
[![Link check](https://github.com/codewithmmui/awesome-ai-devops/actions/workflows/link-check.yml/badge.svg)](https://github.com/codewithmmui/awesome-ai-devops/actions/workflows/link-check.yml)
[![PRs welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md)
[![License: CC0-1.0](https://img.shields.io/badge/License-CC0_1.0-lightgrey.svg)](LICENSE)

⭐ **If this list saves you time, star it so other engineers can find it.**

</div>

---

## Contents

- [Start here: 5 tools to try this week](#start-here-5-tools-to-try-this-week)
- [Kubernetes AI assistants](#kubernetes-ai-assistants)
- [SRE and incident response agents](#sre-and-incident-response-agents)
- [MCP servers for DevOps](#mcp-servers-for-devops)
- [Infrastructure as Code and cloud](#infrastructure-as-code-and-cloud)
- [AI in CI/CD and code review](#ai-in-cicd-and-code-review)
- [Terminal coding agents](#terminal-coding-agents)
- [Observability and AIOps](#observability-and-aiops)
- [LLM security and testing](#llm-security-and-testing)
- [Self-hosting and serving LLMs](#self-hosting-and-serving-llms)
- [LLM observability](#llm-observability)
- [Learning resources](#learning-resources)
- [Contributing](#contributing)

---

## Start here: 5 tools to try this week

New to AI in DevOps? Start with these, each takes under 15 minutes to try:

| If you want to... | Try | Why |
|---|---|---|
| Find out why your cluster is unhappy | [K8sGPT](https://github.com/k8sgpt-ai/k8sgpt) | Scans the cluster and explains problems in plain English |
| Talk to Kubernetes in natural language | [kubectl-ai](https://github.com/gke-labs/kubectl-ai) | "scale the nginx deployment to 5" becomes the right command |
| Let an agent investigate an alert | [HolmesGPT](https://github.com/HolmesGPT/holmesgpt) | Pulls logs, metrics and events to find a root cause |
| Get AI reviews on every pull request | [Claude Code Action](https://github.com/anthropics/claude-code-action) | Runs a coding agent inside GitHub Actions |
| Run models locally, no API key | [Ollama](https://github.com/ollama/ollama) | One command to run open models on your laptop or server |

---

## Kubernetes AI assistants

- [K8sGPT](https://github.com/k8sgpt-ai/k8sgpt) ![stars](https://img.shields.io/github/stars/k8sgpt-ai/k8sgpt?style=flat-square&label=%E2%AD%90) - Scans clusters, finds issues and explains them in plain English. CNCF Sandbox project.
- [kubectl-ai](https://github.com/gke-labs/kubectl-ai) ![stars](https://img.shields.io/github/stars/gke-labs/kubectl-ai?style=flat-square&label=%E2%AD%90) - AI-powered Kubernetes assistant that turns natural language into `kubectl` actions.
- [kagent](https://github.com/kagent-dev/kagent) ![stars](https://img.shields.io/github/stars/kagent-dev/kagent?style=flat-square&label=%E2%AD%90) - Framework for building and running AI agents natively inside Kubernetes.
- [KAITO](https://github.com/kaito-project/kaito) ![stars](https://img.shields.io/github/stars/kaito-project/kaito?style=flat-square&label=%E2%AD%90) - Kubernetes operator that automates deploying AI/ML model inference on GPU nodes.

## SRE and incident response agents

- [HolmesGPT](https://github.com/HolmesGPT/holmesgpt) ![stars](https://img.shields.io/github/stars/HolmesGPT/holmesgpt?style=flat-square&label=%E2%AD%90) - Open-source SRE agent that investigates alerts and suggests root causes. CNCF Sandbox project.
- [Keep](https://github.com/keephq/keep) ![stars](https://img.shields.io/github/stars/keephq/keep?style=flat-square&label=%E2%AD%90) - Open-source AIOps and alert management platform: deduplicate, correlate and enrich alerts.

## MCP servers for DevOps

[Model Context Protocol (MCP)](https://modelcontextprotocol.io) lets AI assistants like Claude, Copilot and Cursor safely use your tools. These servers connect them to your infrastructure.

**Kubernetes and GitOps**
- [kubernetes-mcp-server](https://github.com/containers/kubernetes-mcp-server) ![stars](https://img.shields.io/github/stars/containers/kubernetes-mcp-server?style=flat-square&label=%E2%AD%90) - MCP server for Kubernetes and OpenShift.
- [mcp-server-kubernetes](https://github.com/Flux159/mcp-server-kubernetes) ![stars](https://img.shields.io/github/stars/Flux159/mcp-server-kubernetes?style=flat-square&label=%E2%AD%90) - MCP server for everyday Kubernetes management commands.
- [mcp-for-argocd](https://github.com/argoproj-labs/mcp-for-argocd) ![stars](https://img.shields.io/github/stars/argoproj-labs/mcp-for-argocd?style=flat-square&label=%E2%AD%90) - MCP server for Argo CD applications and sync status.

**Cloud and IaC**
- [AWS MCP Servers](https://github.com/awslabs/mcp) ![stars](https://img.shields.io/github/stars/awslabs/mcp?style=flat-square&label=%E2%AD%90) - Official open-source MCP servers for AWS services.
- [Microsoft MCP](https://github.com/microsoft/mcp) ![stars](https://img.shields.io/github/stars/microsoft/mcp?style=flat-square&label=%E2%AD%90) - Catalog of official Microsoft MCP servers, including Azure.
- [Terraform MCP Server](https://github.com/hashicorp/terraform-mcp-server) ![stars](https://img.shields.io/github/stars/hashicorp/terraform-mcp-server?style=flat-square&label=%E2%AD%90) - HashiCorp's MCP server for the Terraform Registry, providers and modules.

**Dev platform, observability and security**
- [GitHub MCP Server](https://github.com/github/github-mcp-server) ![stars](https://img.shields.io/github/stars/github/github-mcp-server?style=flat-square&label=%E2%AD%90) - GitHub's official MCP server: repos, issues, PRs and Actions.
- [Grafana MCP](https://github.com/grafana/mcp-grafana) ![stars](https://img.shields.io/github/stars/grafana/mcp-grafana?style=flat-square&label=%E2%AD%90) - Query dashboards, datasources and alerts in Grafana.
- [Prometheus MCP Server](https://github.com/pab1it0/prometheus-mcp-server) ![stars](https://img.shields.io/github/stars/pab1it0/prometheus-mcp-server?style=flat-square&label=%E2%AD%90) - Run PromQL queries and explore metrics from an AI assistant.
- [Trivy MCP](https://github.com/aquasecurity/trivy-mcp) ![stars](https://img.shields.io/github/stars/aquasecurity/trivy-mcp?style=flat-square&label=%E2%AD%90) - Ask an AI assistant to scan images, filesystems and repos with Trivy.
- [Docker MCP Gateway](https://github.com/docker/mcp-gateway) ![stars](https://img.shields.io/github/stars/docker/mcp-gateway?style=flat-square&label=%E2%AD%90) - Run and manage MCP servers as isolated containers.

**Find more**
- [Official MCP servers](https://github.com/modelcontextprotocol/servers) - Reference servers maintained by the MCP project.
- [awesome-mcp-servers](https://github.com/punkpeye/awesome-mcp-servers) - The largest community list of MCP servers.

## Infrastructure as Code and cloud

- [Terraform MCP Server](https://github.com/hashicorp/terraform-mcp-server) - Gives AI assistants accurate, up-to-date provider and module docs, so generated Terraform is less likely to be wrong.
- [AWS MCP Servers](https://github.com/awslabs/mcp) - Includes servers for CDK, CloudFormation, cost analysis and more.

> 💡 **Tip:** Pair a terminal coding agent (below) with the Terraform MCP server and always review `terraform plan` before you apply.

## AI in CI/CD and code review

- [Claude Code Action](https://github.com/anthropics/claude-code-action) ![stars](https://img.shields.io/github/stars/anthropics/claude-code-action?style=flat-square&label=%E2%AD%90) - Run Claude Code in GitHub Actions for PR reviews and fixes triggered by `@claude`.
- [PR-Agent](https://github.com/The-PR-Agent/pr-agent) ![stars](https://img.shields.io/github/stars/The-PR-Agent/pr-agent?style=flat-square&label=%E2%AD%90) - Open-source AI pull request reviewer for GitHub, GitLab and Bitbucket.
- [ProPR](https://github.com/integry/propr) ![stars](https://img.shields.io/github/stars/integry/propr?style=flat-square&label=%E2%AD%90) - Runs coding agents in parallel in separate Docker containers and Git worktrees, turning labeled GitHub issues into reviewable pull requests.

## Terminal coding agents

Agents that read your repo, run commands and edit files. These are great for writing Dockerfiles, Helm charts, pipelines and scripts.

- [Claude Code](https://github.com/anthropics/claude-code) ![stars](https://img.shields.io/github/stars/anthropics/claude-code?style=flat-square&label=%E2%AD%90) - Anthropic's agentic coding tool for your terminal.
- [Codex CLI](https://github.com/openai/codex) ![stars](https://img.shields.io/github/stars/openai/codex?style=flat-square&label=%E2%AD%90) - OpenAI's lightweight coding agent for the terminal.
- [Gemini CLI](https://github.com/google-gemini/gemini-cli) ![stars](https://img.shields.io/github/stars/google-gemini/gemini-cli?style=flat-square&label=%E2%AD%90) - Google's open-source Gemini agent for the terminal.
- [OpenCode](https://github.com/anomalyco/opencode) ![stars](https://img.shields.io/github/stars/anomalyco/opencode?style=flat-square&label=%E2%AD%90) - Open-source coding agent that works with many model providers.
- [Aider](https://github.com/Aider-AI/aider) ![stars](https://img.shields.io/github/stars/Aider-AI/aider?style=flat-square&label=%E2%AD%90) - AI pair programming in your terminal, with git built in.
- [goose](https://github.com/aaif-goose/goose) ![stars](https://img.shields.io/github/stars/aaif-goose/goose?style=flat-square&label=%E2%AD%90) - Extensible open-source agent that installs, runs, edits and tests.
- [Crush](https://github.com/charmbracelet/crush) ![stars](https://img.shields.io/github/stars/charmbracelet/crush?style=flat-square&label=%E2%AD%90) - Charm's polished terminal coding agent.
- [OpenHands](https://github.com/OpenHands/OpenHands) ![stars](https://img.shields.io/github/stars/OpenHands/OpenHands?style=flat-square&label=%E2%AD%90) - Platform for autonomous AI software-development agents.
- [Cline](https://github.com/cline/cline) ![stars](https://img.shields.io/github/stars/cline/cline?style=flat-square&label=%E2%AD%90) - Autonomous coding agent inside VS Code.
- [Continue](https://github.com/continuedev/continue) ![stars](https://img.shields.io/github/stars/continuedev/continue?style=flat-square&label=%E2%AD%90) - Open-source coding agent for IDEs and CI.

## Observability and AIOps

- [Keep](https://github.com/keephq/keep) - AIOps alert correlation and workflows across monitoring tools.
- [HolmesGPT](https://github.com/HolmesGPT/holmesgpt) - Connects to Prometheus, Grafana, Loki and more to investigate incidents.
- [Grafana MCP](https://github.com/grafana/mcp-grafana) and [Prometheus MCP](https://github.com/pab1it0/prometheus-mcp-server) - Let assistants query your monitoring stack directly.

## LLM security and testing

You'd test your code before shipping it. Test your AI features the same way.

- [garak](https://github.com/NVIDIA/garak) ![stars](https://img.shields.io/github/stars/NVIDIA/garak?style=flat-square&label=%E2%AD%90) - NVIDIA's LLM vulnerability scanner for prompt injection, jailbreaks, data leaks and more.
- [promptfoo](https://github.com/promptfoo/promptfoo) ![stars](https://img.shields.io/github/stars/promptfoo/promptfoo?style=flat-square&label=%E2%AD%90) - Test and red-team prompts, agents and RAG apps, with CI/CD integration.

## Self-hosting and serving LLMs

- [Ollama](https://github.com/ollama/ollama) ![stars](https://img.shields.io/github/stars/ollama/ollama?style=flat-square&label=%E2%AD%90) - Run open models locally with one command.
- [Open WebUI](https://github.com/open-webui/open-webui) ![stars](https://img.shields.io/github/stars/open-webui/open-webui?style=flat-square&label=%E2%AD%90) - Self-hosted ChatGPT-style UI for Ollama and OpenAI-compatible APIs.
- [vLLM](https://github.com/vllm-project/vllm) ![stars](https://img.shields.io/github/stars/vllm-project/vllm?style=flat-square&label=%E2%AD%90) - High-throughput, memory-efficient LLM inference and serving engine.
- [LiteLLM](https://github.com/BerriAI/litellm) ![stars](https://img.shields.io/github/stars/BerriAI/litellm?style=flat-square&label=%E2%AD%90) - One OpenAI-style gateway for 100+ LLM providers, with budgets and rate limits.
- [KServe](https://github.com/kserve/kserve) ![stars](https://img.shields.io/github/stars/kserve/kserve?style=flat-square&label=%E2%AD%90) - Standard model inference platform on Kubernetes.
- [llm-d](https://github.com/llm-d/llm-d) ![stars](https://img.shields.io/github/stars/llm-d/llm-d?style=flat-square&label=%E2%AD%90) - Kubernetes-native distributed LLM inference at scale.
- [Docker GenAI Stack](https://github.com/docker/genai-stack) - Docker Compose starter for GenAI apps with Ollama and Neo4j.

## LLM observability

Running AI in production? Monitor it like any other service.

- [Langfuse](https://github.com/langfuse/langfuse) ![stars](https://img.shields.io/github/stars/langfuse/langfuse?style=flat-square&label=%E2%AD%90) - Open-source LLM engineering platform: traces, evals, prompt management and metrics.
- [OpenLLMetry](https://github.com/traceloop/openllmetry) ![stars](https://img.shields.io/github/stars/traceloop/openllmetry?style=flat-square&label=%E2%AD%90) - OpenTelemetry-based observability for LLM apps.
- [Phoenix](https://github.com/Arize-ai/phoenix) ![stars](https://img.shields.io/github/stars/Arize-ai/phoenix?style=flat-square&label=%E2%AD%90) - Open-source AI observability and evaluation.

## Learning resources

- [MCP for Beginners](https://github.com/microsoft/mcp-for-beginners) - Microsoft's free course on the Model Context Protocol.
- [Model Context Protocol docs](https://modelcontextprotocol.io) - The official spec and guides.

---

## Contributing

Know a great open-source tool that belongs here? Contributions are very welcome. Read the [contribution guidelines](CONTRIBUTING.md), then open a pull request.

## More from me

- [k8s-troubleshooting-playbook](https://github.com/codewithmmui/k8s-troubleshooting-playbook) - Step-by-step fixes for common Kubernetes errors.
- [devops-scenario-interviews](https://github.com/codewithmmui/devops-scenario-interviews) - Real-world DevOps interview scenarios with model answers.
- [devops-ai-prompts](https://github.com/codewithmmui/devops-ai-prompts) - Copy-paste AI prompts for Kubernetes, Terraform, CI/CD and incidents.
- [agents-md-for-infra](https://github.com/codewithmmui/agents-md-for-infra) - AGENTS.md / CLAUDE.md templates that keep AI agents safe in infra repos.

## Related lists

- [devops-exercises](https://github.com/bregman-arie/devops-exercises) - DevOps interview questions and exercises.
- [awesome-kubernetes](https://github.com/ramitsurana/awesome-kubernetes) - Curated Kubernetes resources.
- [awesome-sre](https://github.com/dastergon/awesome-sre) - Curated Site Reliability Engineering resources.

---

<div align="center">

Maintained by [@codewithmmui](https://github.com/codewithmmui) · DevOps engineer exploring AI-assisted operations

**⭐ Star the repo** to follow updates · **🍴 Fork it** to build your own toolkit

</div>
