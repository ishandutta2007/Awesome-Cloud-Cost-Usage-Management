![Awesome Cloud Cost & Usage Management Banner](assets/banner.svg)

# Awesome Cloud Cost & Usage Management (FinOps)

<p align="left">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

**Curated List of Top Cloud Cost Optimization SaaS Platforms & Open-Source FinOps Tools**  
*Focused on Multi-Cloud Spend Visibility, Kubernetes Cost Allocation, AWS/Azure/GCP Billing Analytics & Automated Cloud Cost Optimization*  
**Last updated: December 2026**

This repository tracks the best **enterprise SaaS FinOps platforms** and **open-source cloud cost management projects** on GitHub. These tools monitor, allocate, forecast, and optimize cloud infrastructure spend across AWS, Microsoft Azure, Google Cloud (GCP), Kubernetes clusters, and AI/GPU workloads using billing exports (CUR/FOCUS), usage telemetry, spot instance automation, and automated rightsizing policies.

**Examples** include Elastic Pricing and Cost Management, CloudHealth, Cloudability, Vantage, Kubecost, Finout, Harness Cloud Cost Management, Ternary, Cast AI, and Spot by NetApp (the category leaders). 

**Open-source emphasis**: This section is heavily expanded with every major active project for self-hosting, Kubernetes cost monitoring, cloud waste cleanup, and FOCUS-compliant billing analytics — ideal for FinOps practitioners, platform engineers, and DevOps teams building transparent cost governance pipelines.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## 📋 Table of Contents
- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS/Hosted Platforms](#️-saashosted-platforms)
- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)
- [🤝 How to Contribute](#-how-to-contribute)
- [⚠️ Disclaimer](#️-disclaimer)

## 📊 Sector Overview & Market Dynamics

The global Cloud Cost Management and FinOps market is estimated at **$12B–$18B+**, growing rapidly as multi-cloud, Kubernetes, and AI/GPU workloads drive enterprise demand for granular spend visibility and automated optimization. The sector is **moderately fragmented**, with hyperscaler-native tools and large enterprise suites (IBM Apptio/Kubecost, Broadcom CloudHealth) competing alongside specialized, high-growth cloud-native FinOps platforms (Vantage, Finout, Cast AI) rather than a single winner-take-all monopoly.

## ☁️ SaaS/Hosted Platforms

| Product | Description | Pricing | Free Tier Limit | Company Size (Revenue / Valuation) |
| :--- | :--- | :--- | :--- | :--- |
| **[CloudHealth (VMware / Broadcom)](https://vmware.com)** | Enterprise multi-cloud financial management platform providing cost allocation, governance policies, reserved instance optimization, and chargeback reporting. | Starts at ~$1,000/mo (or ~1–3% of managed cloud spend) | 14-day free trial via cloud marketplace / PoC | $51B+ rev (Broadcom) |
| **[Cloudability (IBM Apptio)](https://apptio.com)** | Comprehensive FinOps platform offering multi-cloud spend visibility, anomaly detection, container cost allocation, and commitment discount management. | Starts at ~$1,500/mo (annual spend-tiered contract) | 14-day free trial / guided PoV evaluation | $62B+ rev (IBM) / $4.6B Apptio acq. |
| **[Kubecost (IBM)](https://kubecost.com)** | Enterprise Kubernetes cost monitoring and optimization platform delivering real-time cluster spend visibility, savings insights, and multi-cluster governance. | Starts at ~$63.60/core/yr (Self-Hosted Enterprise) | Free forever up to 250 CPU cores, 15-day metric retention | $62B+ rev (IBM) |
| **[Spot by NetApp](https://spot.io)** | CloudOps and FinOps automation suite optimizing compute and storage infrastructure through predictive spot instance provisioning and commitment management. | Starts at ~15–20% of verified savings (or ~$500/mo min) | 14-day free trial / PoC via AWS, Azure, or GCP Marketplace | $6.3B+ rev (NetApp) |
| **[Elastic Pricing and Cost Management](https://elastic.co)** | Cloud cost monitoring and usage analytics capabilities integrated within Elastic Observability to correlate infrastructure spend with application performance. | Starts at $99/mo (Elastic Cloud Hosted Standard) | 14-day free trial, full platform access, no CC required | $1.3B+ rev (Elastic) |
| **[Harness Cloud Cost Management](https://harness.io)** | Intelligent cloud cost management solution providing automated cloud asset governance, idle resource auto-stopping, and Kubernetes cluster orchestration. | Starts at ~$1,000/mo (Enterprise / AutoStopping) | Free forever up to $250K/mo managed cloud spend, 60-day retention | $3.7B valuation |
| **[Cast AI](https://cast.ai)** | Autonomous Kubernetes cost optimization platform that continuously rightsizes workloads, manages spot instances, and automates bin-packing in real time. | Starts at $1,000/mo (Growth, up to 4 clusters) | Free forever for unlimited cluster cost monitoring & insights | $1.0B valuation |
| **[Finout](https://finout.io)** | Cloud-native FinOps observability platform featuring MegaBill unified cost views, virtual tagging, unit economics tracking, and anomaly alerts. | Starts at ~$500/mo (Business tier, flat annual fee) | 14-day free trial / proof-of-value evaluation | ~$200M+ est. valuation |
| **[Vantage](https://vantage.sh)** | Modern cloud cost transparency and FinOps platform supporting multi-cloud, Kubernetes, Snowflake, and Datadog spend tracking with automated savings recommendations. | Starts at $30/mo (Pro, up to $7.5K/mo spend) | Free forever up to $2,500/mo tracked spend, 3 users, 6-mo retention | ~$100M+ est. valuation |
| **[Ternary](https://ternary.app)** | Multi-cloud FinOps platform built for finance and engineering teams to manage budgets, forecast cloud spend, and operationalize cost optimization workflows. | Starts at ~$1,000/mo (spend-tiered annual contract) | Interactive sandbox & up to 60-day guided trial | ~$50M+ est. valuation |

## 🛠️ Open-Source GitHub Projects

- **[Prowler](https://github.com/prowler-cloud/prowler)** [![GitHub_Stars](https://img.shields.io/github/stars/prowler-cloud/prowler?style=social&color=white)](https://github.com/prowler-cloud/prowler/stargazers)  
  Open-source cloud security and governance tool featuring extensive compliance and hygiene checks that help identify unused, exposed, or misconfigured cloud assets.

- **[Infracost](https://github.com/infracost/infracost)** [![GitHub_Stars](https://img.shields.io/github/stars/infracost/infracost?style=social&color=white)](https://github.com/infracost/infracost/stargazers)  
  Open-source cloud cost estimation tool for Terraform and OpenTofu that displays infrastructure cost diffs directly inside pull requests before deployment.

- **[KEDA (Kubernetes Event-driven Autoscaling)](https://github.com/kedacore/keda)** [![GitHub_Stars](https://img.shields.io/github/stars/kedacore/keda?style=social&color=white)](https://github.com/kedacore/keda/stargazers)  
  CNCF-graduated Kubernetes event-driven autoscaler that scales workloads down to zero based on event queue depth to minimize idle compute spend.

- **[VPA (Vertical Pod Autoscaler)](https://github.com/kubernetes/autoscaler)** [![GitHub_Stars](https://img.shields.io/github/stars/kubernetes/autoscaler?style=social&color=white)](https://github.com/kubernetes/autoscaler/stargazers)  
  Official open-source Kubernetes autoscaling component that automatically adjusts pod CPU and memory requests based on historical usage to reduce cluster waste.

- **[Steampipe](https://github.com/turbot/steampipe)** [![GitHub_Stars](https://img.shields.io/github/stars/turbot/steampipe?style=social&color=white)](https://github.com/turbot/steampipe/stargazers)  
  Open-source SQL query engine for cloud APIs enabling teams to audit multi-cloud resource utilization, unattached volumes, and cost-allocation tags using standard SQL.

- **[Karpenter](https://github.com/aws/karpenter-provider-aws)** [![GitHub_Stars](https://img.shields.io/github/stars/aws/karpenter-provider-aws?style=social&color=white)](https://github.com/aws/karpenter-provider-aws/stargazers)  
  High-performance open-source Kubernetes node autoscaler that dynamically provisions right-sized, cost-effective compute instances and consolidates underutilized nodes.

- **[OpenCost](https://github.com/opencost/opencost)** [![GitHub_Stars](https://img.shields.io/github/stars/opencost/opencost?style=social&color=white)](https://github.com/opencost/opencost/stargazers)  
  CNCF-incubating open-source cost monitoring tool for Kubernetes and cloud infrastructure providing real-time cost allocation by namespace, pod, and label.

- **[CloudMapper](https://github.com/duo-labs/cloudmapper)** [![GitHub_Stars](https://img.shields.io/github/stars/duo-labs/cloudmapper?style=social&color=white)](https://github.com/duo-labs/cloudmapper/stargazers)  
  Open-source AWS auditing tool for analyzing account configurations, identifying unused services, and visualizing infrastructure footprints.

- **[Cloud Custodian](https://github.com/cloud-custodian/cloud-custodian)** [![GitHub_Stars](https://img.shields.io/github/stars/cloud-custodian/cloud-custodian?style=social&color=white)](https://github.com/cloud-custodian/cloud-custodian/stargazers)  
  CNCF open-source rules engine for cloud security, cost optimization, and governance that automatically detects and terminates idle or off-hours cloud resources.

- **[Cartography](https://github.com/cartography-cncf/cartography)** [![GitHub_Stars](https://img.shields.io/github/stars/cartography-cncf/cartography?style=social&color=white)](https://github.com/cartography-cncf/cartography/stargazers)  
  CNCF open-source infrastructure asset graph tool that maps relationships across cloud accounts and services to uncover orphaned resources and ownership gaps.

- **[Komiser](https://github.com/tailwarden/komiser)** [![GitHub_Stars](https://img.shields.io/github/stars/tailwarden/komiser?style=social&color=white)](https://github.com/tailwarden/komiser/stargazers)  
  Cloud-agnostic open-source resource manager and cost governance tool offering unified multi-cloud asset inventory, spend tracking, and custom policy alerts.

- **[Goldilocks](https://github.com/FairwindsOps/goldilocks)** [![GitHub_Stars](https://img.shields.io/github/stars/FairwindsOps/goldilocks?style=social&color=white)](https://github.com/FairwindsOps/goldilocks/stargazers)  
  Open-source Kubernetes utility by Fairwinds that uses Vertical Pod Autoscaler recommendations to identify over-provisioned CPU and memory requests.

- **[Cloud-Nuke](https://github.com/gruntwork-io/cloud-nuke)** [![GitHub_Stars](https://img.shields.io/github/stars/gruntwork-io/cloud-nuke?style=social&color=white)](https://github.com/gruntwork-io/cloud-nuke/stargazers)  
  Open-source CLI tool by Gruntwork for cleaning up orphaned and unused cloud resources across AWS and GCP to eliminate lingering sandbox and test spend.

- **[OptScale](https://github.com/hystax/optscale)** [![GitHub_Stars](https://img.shields.io/github/stars/hystax/optscale?style=social&color=white)](https://github.com/hystax/optscale/stargazers)  
  Enterprise-grade open-source FinOps and multi-cloud cost optimization platform featuring resource rightsizing, anomaly detection, and ML/AI workload cost tracking.

- **[Kepler (Kubernetes Efficient Power Level Exporter)](https://github.com/sustainable-computing-io/kepler)** [![GitHub_Stars](https://img.shields.io/github/stars/sustainable-computing-io/kepler?style=social&color=white)](https://github.com/sustainable-computing-io/kepler/stargazers)  
  CNCF sandbox open-source project exporting container energy consumption metrics to help correlate Kubernetes workload power usage with cloud cost and sustainability.

- **[AWS Nuke](https://github.com/ekristen/aws-nuke)** [![GitHub_Stars](https://img.shields.io/github/stars/ekristen/aws-nuke?style=social&color=white)](https://github.com/ekristen/aws-nuke/stargazers)  
  Open-source utility designed to safely remove all non-essential resources from AWS accounts based on granular filters to prevent runaway development costs.

- **[Kube-green](https://github.com/kube-green/kube-green)** [![GitHub_Stars](https://img.shields.io/github/stars/kube-green/kube-green?style=social&color=white)](https://github.com/kube-green/kube-green/stargazers)  
  Lightweight open-source Kubernetes operator that automatically scales down non-production deployments and cronjobs during nights and weekends to save compute costs.

- **[Terratag](https://github.com/env0/terratag)** [![GitHub_Stars](https://img.shields.io/github/stars/env0/terratag?style=social&color=white)](https://github.com/env0/terratag/stargazers)  
  Open-source CLI tool that automatically applies consistent cost-allocation tags and labels across AWS, Azure, and GCP resources managed via Terraform.

- **[Kubecost Cost-Model](https://github.com/kubecost/cost-analyzer-helm-chart)** [![GitHub_Stars](https://img.shields.io/github/stars/kubecost/cost-analyzer-helm-chart?style=social&color=white)](https://github.com/kubecost/cost-analyzer-helm-chart/stargazers)  
  Open-source Prometheus-backed Kubernetes cost allocation APIs, Helm charts, and custom pricing integrations.

- **[FOCUS (FinOps Open Cost and Usage Specification)](https://github.com/FinOps-Open-Cost-and-Usage-Spec/FOCUS_Spec)** [![GitHub_Stars](https://img.shields.io/github/stars/FinOps-Open-Cost-and-Usage-Spec/FOCUS_Spec?style=social&color=white)](https://github.com/FinOps-Open-Cost-and-Usage-Spec/FOCUS_Spec/stargazers)  
  Open-source technical specification backed by the FinOps Foundation defining a unified, vendor-neutral schema for cloud billing and usage datasets.

### 🌟 Additional Strong Open-Source Options

- **[Kube-downscaler](https://codeberg.org/hjacobs/kube-downscaler)** for automatically scaling down Kubernetes deployments, statefulsets, and horizontal pod autoscalers during non-working hours.
- **Grafana FinOps & OpenCost Dashboards** for building open-source multi-cloud billing visualizations and budget threshold alerts.
- Many community **FOCUS billing ingestion pipelines** and **Terraform cost-policy Sentinel/OPA packs** for automated FinOps governance.

**Frameworks for building custom systems**: Combine **OpenCost** and **Infracost** with **Cloud Custodian** (automated waste cleanup), **Karpenter** (dynamic node consolidation), and **Prometheus + Grafana** (FOCUS billing dashboards) for an end-to-end open-source FinOps stack.

## 🤝 How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## ⚠️ Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- Automated resource cleanup and downscaling tools (such as Cloud Custodian or AWS Nuke) can permanently delete live workloads or data if misconfigured; always run dry-run simulations and enforce strict tag exclusions before enabling automated deletion.
- Cloud billing exports (AWS CUR, Azure Cost Management, GCP Billing) often carry a 6-to-24-hour ingestion delay; combine billing data with real-time telemetry for accurate anomaly alerting.

---

## 📈 Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Cloud-Cost-Usage-Management&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Cloud-Cost-Usage-Management&type=date&legend=top-left)

## 💖 Support

Thank you for exploring **Awesome Cloud Cost & Usage Management**! If you found this curated list helpful, please consider **starring**, **forking**, and **sharing** the repository with your FinOps, SRE, and platform engineering peers.

☕ **[Buy me a coffee / Sponsor on GitHub](https://github.com/sponsors/ishandutta2007)**

---

**Made for FinOps practitioners, SREs, platform engineers, and open-source developers.**  
Let's make cloud cost and usage management more open, transparent, and efficient.


