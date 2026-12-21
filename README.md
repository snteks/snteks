<!--
  HOW TO USE: Create a public repo named exactly like your GitHub username
  (e.g. github.com/janedoe/janedoe). Save this file as README.md in it.
  Replace every [BRACKET]. Delete this comment.
-->

# Hi, I'm Sreeram Pasham 👋

**AI Cloud Architect & DevSecOps Architect**

I design and build secure, compliance-ready platforms on AWS: multi-account architecture, Kubernetes (EKS) platforms, identity federation, and Infrastructure as Code with security built into the pipeline.

📍 Chantilly / Remote · 📫 devopseng@snteks.com · 🔗 [LinkedIn] · 🌐 [website, optional]
🟢 **Currently available for freelance projects** (30hours/week, starting ASAP)

---

## What I help with

| | |
|---|---|
| ☁️ **Cloud architecture** | Multi-account AWS design, VPC / Transit Gateway networking, private-by-default connectivity, CloudFront + WAF edge delivery |
| 🔐 **DevSecOps** | Policy as code, zero-secret-in-git, OIDC-federated CI/CD, least-privilege IAM, NIST 800-53 control mapping |
| ☸️ **Platform engineering** | EKS, Cilium, Gateway API, Karpenter, ArgoCD GitOps |
| 🧱 **Infrastructure as Code** | OpenTofu / Terraform, Terragrunt, reusable module libraries |
| 🪪 **Identity & access** | Entra ID SAML federation, ABAC, permission boundaries, delegated IAM admin |
| 🤖 **AI infrastructure** | Secure, budget-controlled LLM gateways and private LLM-powered applications on Amazon Bedrock |
| 📊 **AIOps & ML** | MLflow-integrated ML pipelines for log anomaly detection and metric prediction across infrastructure services |

---

## Featured projects

> Reference implementations built from scratch to demonstrate patterns I use in production.

| Project | What it shows |
|---|---|
| [**aws-multi-tenant-platform-reference**](https://github.com/snteks/platform-infra) | OpenTofu + Terragrunt multi-account platform: EKS with Cilium, Transit Gateway, Network Firewall, Entra ID SAML → AWS with ABAC role elevation and permission boundaries, and OIDC-based CI/CD with drift detection |
| [**platform-gitops**](https://github.com/snteks/platform-gitops) | Multi-tenant ArgoCD GitOps: tenant-isolated AppProjects and ApplicationSets, gated dev → prod promotion, Karpenter node pools, and Kyverno policy enforcement |
| [**aiops-mlflow**](https://github.com/snteks/aiops-mlflow) | ML-powered AIOps platform with MLflow integration for log anomaly detection and metric prediction across infrastructure services |
| [**github-actions-oidc-terraform**](https://github.com/snteks/cicd) | Reusable workflows: OIDC auth, plan/apply, drift detection with auto-issues, canary-gated rollouts |

<!--
| [**litellm-bedrock-gateway-eks**]([REPO URL]) | LLM gateway on EKS with per-user budgets, rate limits, and IRSA scoped to specific Bedrock models |
| [**aws-private-llm-app-reference**]([REPO URL]) | CloudFront + WAF in front of a fully private ALB (VPC Origins), NAT-free Fargate, Bedrock over VPC endpoints, Cognito PKCE, and a Step Functions refresh pipeline |
| [**aws-private-egress-network-firewall**]([REPO URL]) | Zero-internet-egress workloads with domain-allowlisted Network Firewall and SSM-only access |
| [**jira-dc-aws-iac-reference**]([REPO URL]) | Terraform + Ansible deployment with WAFv2, KMS everywhere, SSM-only access, and a parallel-standup migration with rollback |
-->

<details>
<summary>📸 aiops-mlflow dashboard</summary>

**Training Overview** — Loss curves, MSE distribution, hyperparameters from MLflow

![Training Overview](https://raw.githubusercontent.com/snteks/aiops-mlflow/main/docs/images/dashboard-training-overview.png)

**Live Inference** — Real-time anomaly detection with injected spike markers

![Live Inference](https://raw.githubusercontent.com/snteks/aiops-mlflow/main/docs/images/dashboard-live-inference.png)

</details>


---

## Toolbox

![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat&logo=amazonaws&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=flat&logo=kubernetes&logoColor=white)
![Terraform](https://img.shields.io/badge/Terraform-844FBA?style=flat&logo=terraform&logoColor=white)
![OpenTofu](https://img.shields.io/badge/OpenTofu-FFDA18?style=flat&logo=opentofu&logoColor=black)
![ArgoCD](https://img.shields.io/badge/Argo_CD-EF7B4D?style=flat&logo=argo&logoColor=white)
![Cilium](https://img.shields.io/badge/Cilium-F8C517?style=flat&logo=cilium&logoColor=black)
![Ansible](https://img.shields.io/badge/Ansible-EE0000?style=flat&logo=ansible&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat&logo=githubactions&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)

![Terragrunt](https://img.shields.io/badge/Terragrunt-5C4EE5?style=flat&logo=terraform&logoColor=white)
![Kustomize](https://img.shields.io/badge/Kustomize-326CE5?style=flat&logo=kubernetes&logoColor=white)
![Helm](https://img.shields.io/badge/Helm-0F1689?style=flat&logo=helm&logoColor=white)
![Kyverno](https://img.shields.io/badge/Kyverno-FF9800?style=flat&logo=kubernetes&logoColor=white)
![External Secrets](https://img.shields.io/badge/External_Secrets-6C47FF?style=flat&logo=kubernetes&logoColor=white)
![Karpenter](https://img.shields.io/badge/Karpenter-FF6F00?style=flat&logo=amazonaws&logoColor=white)
![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=flat&logo=prometheus&logoColor=white)
![Grafana](https://img.shields.io/badge/Grafana-F46800?style=flat&logo=grafana&logoColor=white)
![Bash](https://img.shields.io/badge/Bash-4EAA25?style=flat&logo=gnubash&logoColor=white)

---

## Principles I build by

- **Secure by default:** default-deny networking, least-privilege IAM, no secrets in git
- **Everything as code:** reproducible, reviewable, and drift-detected
- **Rollback before rollout:** every cutover has a tested way back
- **Leave it runnable:** runbooks and decision records ship with the system

---

## Let's work together

I take on architecture reviews, platform builds, DevSecOps hardening, and migrations.
👉 **[email]** or [book a call]([CALENDAR LINK])
