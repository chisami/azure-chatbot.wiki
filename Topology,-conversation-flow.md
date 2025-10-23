<html><head></head><body><h1>☁️ Azure Only Cloud Infrastructure — DevSecOps Architecture Documentation</h1>
<p>The following summarizes the <strong>Azure‑only</strong> implementation of the solution, integrating complete environment isolation, Terraform automation, and DevSecOps framework controls described in the reference documents <a href="https://poe.com/citation?message_id=443899211385&amp;citation=1">[1]</a><a href="https://poe.com/citation?message_id=443899211385&amp;citation=2">[2]</a><a href="https://poe.com/citation?message_id=443899211385&amp;citation=3">[3]</a>.</p>
<hr>
<h2>🧭 <strong>1. Topology Overview</strong></h2>
<h3><strong>Hub‑and‑Spoke Architecture</strong></h3>
<pre><code>                ┌───────────────────────────┐
                │         HUB VNet          │
                │───────────────────────────│
                │ • Azure Firewall          │
                │ • Bastion Host            │
                │ • Private DNS Zones       │
                │ • Azure Key Vault         │
                │ • Azure Monitor &amp; Sentinel│
                │ • Azure Policy + Security │
                └──────────▲────────────────┘
                           │
      ┌────────────────────┼────────────────────┐
      │                    │                    │
┌───────────────┐  ┌───────────────┐  ┌───────────────┐
│ SPOKE‑Dev     │  │ SPOKE‑Staging │  │ SPOKE‑Prod    │
│---------------│  │---------------│  │---------------│
│ • App Tier    │  │ • App Tier    │  │ • App Tier    │
│ • Data Tier   │  │ • Data Tier   │  │ • Data Tier   │
│ • Integration │  │ • Integration │  │ • Integration │
│   /AI Tier    │  │   /AI Tier    │  │   /AI Tier    │
└───────────────┘  └───────────────┘  └───────────────┘
</code></pre>
<h3><strong>Key Design Principles</strong></h3>
<ul>
<li>One spoke per environment (Dev / Staging / Prod) ensures network and risk isolation <a href="https://poe.com/citation?message_id=443899211385&amp;citation=1">[1]</a>.</li>
<li>HUB handles shared security and governance components: Firewall, Sentinel, Monitor, Key Vault.</li>
<li>Each spoke contains subnets for <strong>App</strong>, <strong>Data</strong>, and <strong>Integration/AI</strong> tiers controlled by NSGs + Private Endpoints <a href="https://poe.com/citation?message_id=443899211385&amp;citation=2">[2]</a>.</li>
<li>Private DNS Zones and Firewall Policies standardize cross‑environment connectivity <a href="https://poe.com/citation?message_id=443899211385&amp;citation=3">[3]</a>.</li>
</ul>
<hr>
<h2>🧩 <strong>2. Azure Services Used by Layer</strong></h2>

Layer | Service | Purpose
-- | -- | --
App Tier | Azure App Service / Web App for Containers | Host chatbot API and frontend web logic.
  | Application Gateway (WAF) | Ingress control and web application firewall.
  | Azure Front Door (optional) | Global HTTP distribution and TLS termination.
Integration / AI Tier | Azure Bot Service | Manages chat session and dialog logic.
  | Azure Cognitive Search | Indexes and retrieves document data from Blob Storage.
  | Azure AI Language / OpenAI Service | Performs intent understanding and natural‑language generation.
  | Azure Content Moderator (Decision Category) | Filters inappropriate or policy‑violating content before AI processing.
Data Tier | Azure Blob Storage | Stores document repository (contracts, manuals, product info).
  | Azure SQL / Cosmos DB | Transaction and metadata datastore.
  | Private Endpoints | Restrict data access to in‑VNet traffic only.
Security / Ops | Azure Sentinel SIEM | Central log collection and incident response.
  | Azure Monitor + Log Analytics | Performance metrics and alerting.
  | Azure Bastion | Secure remote management access.
  | Azure Policy / Blueprints | Govern resource configurations and compliance.
  | Azure Key Vault | Secrets, keys and certificate management.
Networking | Virtual Network (VNet) / Subnets | Logical isolation per tier and environment.
  | Network Security Groups (NSG) | Traffic control and filtering per subnet.
  | Azure Firewall / Private DNS Zones | Centralized routing, inspection, and name resolution.
Automation | Terraform on Azure Pipelines / GitLab | IaC provisioning and CICD automation.
  | Managed Identities | Secure resource authentication (no hard‑coded secrets).


<hr>
<h3>✅ <strong>Summary</strong></h3>
<p>The Azure‑only design achieves:</p>
<ul>
<li><strong>Full environment isolation</strong> through per‑spoke VNets.</li>
<li><strong>Secure AI operations</strong> via Cognitive Search, AI Language, and Content Moderator.</li>
<li><strong>Centralized compliance</strong> using Sentinel, Key Vault, and Managed Identities.</li>
<li><strong>Automated DevSecOps delivery</strong> using Terraform in Azure CICD pipelines.</li>
</ul>
<p>This architecture aligns with cloud security and risk management requirements for regulated industries while ensuring scalability, observability, and compliance‑aware AI integration <a href="https://poe.com/citation?message_id=443899211385&amp;citation=1">[1]</a><a href="https://poe.com/citation?message_id=443899211385&amp;citation=2">[2]</a><a href="https://poe.com/citation?message_id=443899211385&amp;citation=3">[3]</a>.</p></body></html>[doc_1]: https://poe.com/citation?message_id=443899211385&citation=1
[doc_2]: https://poe.com/citation?message_id=443899211385&citation=2
[doc_3]: https://poe.com/citation?message_id=443899211385&citation=3
# ☁️ Azure Only Cloud Infrastructure — DevSecOps Architecture Documentation

The following summarizes the **Azure‑only** implementation of the solution, integrating complete environment isolation, Terraform automation, and DevSecOps framework controls described in the reference documents [[[1]](https://poe.com/citation?message_id=443899211385&citation=1)][doc_1][[[2]](https://poe.com/citation?message_id=443899211385&citation=2)][doc_2][[[3]](https://poe.com/citation?message_id=443899211385&citation=3)][doc_3].

---

## 🧭 **1. Topology Overview**

### **Hub‑and‑Spoke Architecture**
```
                ┌───────────────────────────┐
                │         HUB VNet          │
                │───────────────────────────│
                │ • Azure Firewall          │
                │ • Bastion Host            │
                │ • Private DNS Zones       │
                │ • Azure Key Vault         │
                │ • Azure Monitor & Sentinel│
                │ • Azure Policy + Security │
                └──────────▲────────────────┘
                           │
      ┌────────────────────┼────────────────────┐
      │                    │                    │
┌───────────────┐  ┌───────────────┐  ┌───────────────┐
│ SPOKE‑Dev     │  │ SPOKE‑Staging │  │ SPOKE‑Prod    │
│---------------│  │---------------│  │---------------│
│ • App Tier    │  │ • App Tier    │  │ • App Tier    │
│ • Data Tier   │  │ • Data Tier   │  │ • Data Tier   │
│ • Integration │  │ • Integration │  │ • Integration │
│   /AI Tier    │  │   /AI Tier    │  │   /AI Tier    │
└───────────────┘  └───────────────┘  └───────────────┘
```

### **Key Design Principles**
- One spoke per environment (Dev / Staging / Prod) ensures network and risk isolation [[[1]](https://poe.com/citation?message_id=443899211385&citation=1)][doc_1].
- HUB handles shared security and governance components: Firewall, Sentinel, Monitor, Key Vault.
- Each spoke contains subnets for **App**, **Data**, and **Integration/AI** tiers controlled by NSGs + Private Endpoints [[[2]](https://poe.com/citation?message_id=443899211385&citation=2)][doc_2].
- Private DNS Zones and Firewall Policies standardize cross‑environment connectivity [[[3]](https://poe.com/citation?message_id=443899211385&citation=3)][doc_3].

---

## 🧩 **2. Azure Services Used by Layer**

| Layer | Service | Purpose |
|:------|:---------|:--------|
| **App Tier** | Azure App Service / Web App for Containers | Host chatbot API and frontend web logic. |
|  | Application Gateway (WAF) | Ingress control and web application firewall. |
|  | Azure Front Door (optional) | Global HTTP distribution and TLS termination. |
| **Integration / AI Tier** | Azure Bot Service | Manages chat session and dialog logic. |
|  | Azure Cognitive Search | Indexes and retrieves document data from Blob Storage. |
|  | Azure AI Language / OpenAI Service | Performs intent understanding and natural‑language generation. |
|  | Azure Content Moderator (Decision Category) | Filters inappropriate or policy‑violating content before AI processing. |
| **Data Tier** | Azure Blob Storage | Stores document repository (contracts, manuals, product info). |
|  | Azure SQL / Cosmos DB | Transaction and metadata datastore. |
|  | Private Endpoints | Restrict data access to in‑VNet traffic only. |
| **Security / Ops** | Azure Sentinel SIEM | Central log collection and incident response. |
|  | Azure Monitor + Log Analytics | Performance metrics and alerting. |
|  | Azure Bastion | Secure remote management access. |
|  | Azure Policy / Blueprints | Govern resource configurations and compliance. |
|  | Azure Key Vault | Secrets, keys and certificate management. |
| **Networking** | Virtual Network (VNet) / Subnets | Logical isolation per tier and environment. |
|  | Network Security Groups (NSG) | Traffic control and filtering per subnet. |
|  | Azure Firewall / Private DNS Zones | Centralized routing, inspection, and name resolution. |
| **Automation** | Terraform on Azure Pipelines / GitLab | IaC provisioning and CICD automation. |
|  | Managed Identities | Secure resource authentication (no hard‑coded secrets). |

---

## 🔄 **3. Sample Client Conversation Flow**

### **Client Message**
> “Hi, I’d like details of Product A and what features it offers.”

### **System Flow**
| Step | Activity | Azure Component | Security / Compliance Control |
|:-----|:----------|:---------------|:------------------------------|
| 1 | Message sent through secure channel (HTTPS + TLS). | Application Gateway (WAF) → App Service | Centralized inspection + logging. |
| 2 | Input passed to Content Moderator for policy check. | Azure Content Moderator | Compliance filter (Decision service). |
| 3 | Safe message → Cognitive Search query against Blob Storage index. | Azure Cognitive Search + Blob Storage | Private Link & Managed Identity auth. |
| 4 | Search results summarized by AI Language / Azure OpenAI. | Azure AI Language Service | Token handled by Managed Identity. |
| 5 | Response formatted and returned to client. | App Service → Front Door (optional) | App Insights log captured; Sentinel audit. |

**If content violation detected:**  
Content Moderator returns flag → bot responds with neutral policy message → incident logged to Sentinel for review [[[1]](https://poe.com/citation?message_id=443899211385&citation=1)][doc_1][[[3]](https://poe.com/citation?message_id=443899211385&citation=3)][doc_3].

---

## ⚙️ **4. Indexing Behavior**

- **Cognitive Search Indexers** run as background jobs, either manually or on defined schedules (e.g., hourly).  
- Defined via Portal, SDK, REST API, or Terraform.  
- Authenticated by **Managed Identity**, not service principal.  
- Crawls Azure Blob Storage to update indexes with new or modified documents [[[2]](https://poe.com/citation?message_id=443899211385&citation=2)][doc_2][[[3]](https://poe.com/citation?message_id=443899211385&citation=3)][doc_3].

---

## 💡 **5. DevSecOps Best Practices**

| Domain | Best Practice |
|:--------|:--------------|
| **Networking** | Hub‑and‑Spoke VNets with Private Endpoints and Firewall controls for each environment. |
| **Identity & Access** | Prefer Managed Identity over Service Principal to avoid static secrets [[[2]](https://poe.com/citation?message_id=443899211385&citation=2)][doc_2]. |
| **Monitoring** | Use Sentinel SIEM and Monitor for continuous risk assessment and alerting. |
| **Automation** | Terraform with Azure DevOps CICD pipeline; Gitflow branches (Dev/Staging/Prod). |
| **Compliance** | Azure Policy + Security Center integration for real‑time governance enforcement. |
| **Data Security** | Store sensitive docs in Blob Storage with Private Access and encryption at rest (AES 256). |
| **AI Ethics** | Integrate Content Moderator before AI Language/OpenAI for safe, regulated conversation flows [[[3]](https://poe.com/citation?message_id=443899211385&citation=3)][doc_3]. |

---

### ✅ **Summary**

The Azure‑only design achieves:
- **Full environment isolation** through per‑spoke VNets.  
- **Secure AI operations** via Cognitive Search, AI Language, and Content Moderator.  
- **Centralized compliance** using Sentinel, Key Vault, and Managed Identities.  
- **Automated DevSecOps delivery** using Terraform in Azure CICD pipelines.  

This architecture aligns with cloud security and risk management requirements for regulated industries while ensuring scalability, observability, and compliance‑aware AI integration [[[1]](https://poe.com/citation?message_id=443899211385&citation=1)][doc_1][[[2]](https://poe.com/citation?message_id=443899211385&citation=2)][doc_2][[[3]](https://poe.com/citation?message_id=443899211385&citation=3)][doc_3].