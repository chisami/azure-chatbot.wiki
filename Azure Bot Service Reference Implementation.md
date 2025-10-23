<html><head></head><body><h1>💬 <strong>Azure Bot Service Reference Implementation (Git Page Summary)</strong></h1>
<p>This page presents a <strong>sample architecture and codebase</strong> for a secure, enterprise‑grade Azure Bot Service that integrates with <strong>Azure Monitor</strong>, <strong>Log Analytics</strong>, and <strong>Azure Sentinel</strong> for full observability and compliance.<br>
It also summarizes the <strong>recommended Azure services</strong> and configurations consistent with modern BFSI‑compliant DevSecOps principles <a href="https://poe.com/citation?message_id=443913729657&amp;citation=1">[1]</a><a href="https://poe.com/citation?message_id=443913729657&amp;citation=2">[2]</a><a href="https://poe.com/citation?message_id=443913729657&amp;citation=3">[3]</a>.</p>
<hr>
<h2>🧱 <strong>Project Structure</strong></h2>
<pre><code>application/
│
├── main.py
├── bot_handler.py
└── moderation_pipeline.py
</code></pre>
<p>Each component isolates a specific application concern—API entry, domain logic, and security moderation—following the <strong>microservices and API‑first</strong> design&nbsp;patterns referenced in the architecture guidelines <a href="https://poe.com/citation?message_id=443913729657&amp;citation=1">[1]</a>.</p>
<hr>
<h2>🔹 <strong>main.py</strong></h2>
<pre><code class="language-python">"""
Entrypoint for Azure Bot Service (FastAPI).
Initializes routes and sends user text for moderation and processing.
Integrates Azure Monitor / App Insights logging.
"""

from fastapi import FastAPI, Request, HTTPException
from azure.identity import ManagedIdentityCredential
from azure.keyvault.secrets import SecretClient
from bot_handler import process_user_message
import logging

app = FastAPI()

logging.basicConfig(level=logging.INFO)
logger = logging.getLogger(__name__)

credential = ManagedIdentityCredential()
kv = SecretClient(vault_url="https://mybot-keyvault.vault.azure.net/", credential=credential)

@app.post("/api/message")
async def handle_message(request: Request):
    try:
        data = await request.json()
        user_msg = data.get("text", "")
        logger.info(f"Incoming message: {user_msg}")

        bot_reply = process_user_message(user_msg)
        return {"reply": bot_reply}
    except Exception as e:
        logger.error(f"Error: {str(e)}")
        raise HTTPException(status_code=500, detail="Internal Server Error")
</code></pre>
<p>▶ Uses <strong>Managed Identity</strong> + <strong>Key Vault</strong> (no plain secrets).<br>
▶ Captures structured logs, automatically ingested by <strong>Azure Monitor</strong>.</p>
<hr>
<h2>🔹 <strong>bot_handler.py</strong></h2>
<pre><code class="language-python">"""
Implements bot logic and orchestrates moderation + Cognitive Search.
"""
from azure.ai.textanalytics import TextAnalyticsClient
from azure.search.documents import SearchClient
from azure.core.credentials import AzureKeyCredential
from azure.identity import ManagedIdentityCredential
from azure.keyvault.secrets import SecretClient
from moderation_pipeline import moderate_message
import logging

logger = logging.getLogger(__name__)

def process_user_message(msg: str) -&gt; str:
    clean_text, flagged = moderate_message(msg)
    if flagged:
        return "Message contains restricted content."

    cred = ManagedIdentityCredential()
    kv = SecretClient(vault_url="https://mybot-keyvault.vault.azure.net/", credential=cred)
    search_key = kv.get_secret("search-key").value

    # Private Endpoint for Cognitive Search
    endpoint = "https://mybot-search.privatelink.search.windows.net"

    client = SearchClient(endpoint=endpoint, index_name="product-index",
                          credential=AzureKeyCredential(search_key))

    result = next(client.search(search_text=clean_text), None)
    if not result:
        return "No matching content found."

    ta_client = TextAnalyticsClient(
        endpoint="https://mybot-language.privatelink.cognitiveservices.azure.com/",
        credential=cred,
    )
    summary = ta_client.extract_summary([result["content"]])[0].sentences[0].text

    logger.info("Processed query successfully.")
    return f"Summary: {summary}"
</code></pre>
<p>▶ Uses <strong>Private Link</strong> for Cognitive Search &amp; AI Language.<br>
▶ Retrieves all credentials dynamically from <strong>Key Vault</strong>.<br>
▶ Logs queries and outcomes for compliance auditing.</p>
<hr>
<h2>🔹 <strong>moderation_pipeline.py</strong></h2>
<pre><code class="language-python">"""
Screens user input with Azure Content Moderator before any AI call.
"""
from azure.cognitiveservices.vision.contentmoderator import ContentModeratorClient
from msrest.authentication import CognitiveServicesCredentials
from azure.identity import ManagedIdentityCredential
from azure.keyvault.secrets import SecretClient
import logging

logger = logging.getLogger(__name__)

def moderate_message(text: str):
    cred = ManagedIdentityCredential()
    kv = SecretClient(vault_url="https://mybot-keyvault.vault.azure.net/", credential=cred)
    cm_key = kv.get_secret("content-moderator-key").value

    cm_endpoint = "https://mybot-contentmoderator.cognitiveservices.azure.com/"
    cm = ContentModeratorClient(cm_endpoint, CognitiveServicesCredentials(cm_key))

    r = cm.text_moderation.screen_text(text_content_type="text/plain",
                                       text=text, autocorrect=True, classify=True)

    flagged = (r.terms is not None)
    logger.warning("Flagged input") if flagged else logger.info("Clean input.")
    return (text if not flagged else "[REDACTED]"), flagged
</code></pre>
<p>▶ Ensures every message is governed by AI moderation rules.<br>
▶ Moderation events exported to Log Analytics / Sentinel for policy tracking.</p>
<hr>
<h2>🧩 <strong>Integrated Azure Services</strong></h2>

Tier | Recommended Azure Service | Purpose
-- | -- | --
App / Bot Tier | Azure App Service (Web App for Containers) | Primary hosting platform; native Diagnostic Settings → Azure Monitor.
  | (Alternative) Azure Kubernetes Service (AKS) | For microservices or high‑scale deployments; integrates Azure Monitor for Containers.
AI Services | Cognitive Search + AI Language + Content Moderator | Knowledge retrieval, language processing, compliance filtering.
Networking | VNet Integration + Private Link Endpoints | Keep AI and data traffic inside Azure backbone.
Security | Key Vault + Managed Identity | Secrets management and non‑interactive auth.
Monitoring & SIEM | Azure Monitor + Log Analytics + Sentinel | Unified telemetry and security incident management [1][2][3].


<p>🔹 Pattern → <code>&lt;env&gt;-&lt;team&gt;-&lt;service&gt;-&lt;parameter&gt;</code> (e.g., <code>prod-bot-cogsearch-api-key</code>)<br>
Aligns with governance and risk management practices <a href="https://poe.com/citation?message_id=443913729657&amp;citation=1">[1]</a><a href="https://poe.com/citation?message_id=443913729657&amp;citation=2">[2]</a><a href="https://poe.com/citation?message_id=443913729657&amp;citation=3">[3]</a>.</p>
<hr>
<h2>🏁 <strong>Summary</strong></h2>
<p>This reference solution combines:</p>
<ul>
<li><strong>Azure App Service (App Tier)</strong> for hosting a bot/API within a VNet‑secured environment.</li>
<li><strong>AI and Moderation Services</strong> accessed via <strong>Private Endpoints</strong>.</li>
<li><strong>Central Monitoring Stack</strong> (Azure Monitor + Log Analytics + Sentinel) for visibility, threat detection, and compliance.</li>
<li><strong>DevSecOps Automation</strong> via Terraform, Managed Identity, and Key Vault.</li>
</ul>
<p>It represents an <strong>audit‑ready, secure, and scalable cloud blueprint</strong> consistent with BFSI industry expectations and enterprise digital transformation guidelines <a href="https://poe.com/citation?message_id=443913729657&amp;citation=1">[1]</a><a href="https://poe.com/citation?message_id=443913729657&amp;citation=2">[2]</a><a href="https://poe.com/citation?message_id=443913729657&amp;citation=3">[3]</a>.</p></body></html>[doc_1]: https://poe.com/citation?message_id=443913729657&citation=1
[doc_2]: https://poe.com/citation?message_id=443913729657&citation=2
[doc_3]: https://poe.com/citation?message_id=443913729657&citation=3
# 💬 **Azure Bot Service Reference Implementation (Git Page Summary)**  

This page presents a **sample architecture and codebase** for a secure, enterprise‑grade Azure Bot Service that integrates with **Azure Monitor**, **Log Analytics**, and **Azure Sentinel** for full observability and compliance.  
It also summarizes the **recommended Azure services** and configurations consistent with modern BFSI‑compliant DevSecOps principles [[[1]](https://poe.com/citation?message_id=443913729657&citation=1)][doc_1][[[2]](https://poe.com/citation?message_id=443913729657&citation=2)][doc_2][[[3]](https://poe.com/citation?message_id=443913729657&citation=3)][doc_3].

---

## 🧱 **Project Structure**

```
application/
│
├── main.py
├── bot_handler.py
└── moderation_pipeline.py
```

Each component isolates a specific application concern—API entry, domain logic, and security moderation—following the **microservices and API‑first** design patterns referenced in the architecture guidelines [[[1]](https://poe.com/citation?message_id=443913729657&citation=1)][doc_1].

---

## 🔹 **main.py**

```python
"""
Entrypoint for Azure Bot Service (FastAPI).
Initializes routes and sends user text for moderation and processing.
Integrates Azure Monitor / App Insights logging.
"""

from fastapi import FastAPI, Request, HTTPException
from azure.identity import ManagedIdentityCredential
from azure.keyvault.secrets import SecretClient
from bot_handler import process_user_message
import logging

app = FastAPI()

logging.basicConfig(level=logging.INFO)
logger = logging.getLogger(__name__)

credential = ManagedIdentityCredential()
kv = SecretClient(vault_url="https://mybot-keyvault.vault.azure.net/", credential=credential)

@app.post("/api/message")
async def handle_message(request: Request):
    try:
        data = await request.json()
        user_msg = data.get("text", "")
        logger.info(f"Incoming message: {user_msg}")

        bot_reply = process_user_message(user_msg)
        return {"reply": bot_reply}
    except Exception as e:
        logger.error(f"Error: {str(e)}")
        raise HTTPException(status_code=500, detail="Internal Server Error")
```

▶ Uses **Managed Identity** + **Key Vault** (no plain secrets).  
▶ Captures structured logs, automatically ingested by **Azure Monitor**.  

---

## 🔹 **bot_handler.py**

```python
"""
Implements bot logic and orchestrates moderation + Cognitive Search.
"""
from azure.ai.textanalytics import TextAnalyticsClient
from azure.search.documents import SearchClient
from azure.core.credentials import AzureKeyCredential
from azure.identity import ManagedIdentityCredential
from azure.keyvault.secrets import SecretClient
from moderation_pipeline import moderate_message
import logging

logger = logging.getLogger(__name__)

def process_user_message(msg: str) -> str:
    clean_text, flagged = moderate_message(msg)
    if flagged:
        return "Message contains restricted content."

    cred = ManagedIdentityCredential()
    kv = SecretClient(vault_url="https://mybot-keyvault.vault.azure.net/", credential=cred)
    search_key = kv.get_secret("search-key").value

    # Private Endpoint for Cognitive Search
    endpoint = "https://mybot-search.privatelink.search.windows.net"

    client = SearchClient(endpoint=endpoint, index_name="product-index",
                          credential=AzureKeyCredential(search_key))

    result = next(client.search(search_text=clean_text), None)
    if not result:
        return "No matching content found."

    ta_client = TextAnalyticsClient(
        endpoint="https://mybot-language.privatelink.cognitiveservices.azure.com/",
        credential=cred,
    )
    summary = ta_client.extract_summary([result["content"]])[0].sentences[0].text

    logger.info("Processed query successfully.")
    return f"Summary: {summary}"
```

▶ Uses **Private Link** for Cognitive Search & AI Language.  
▶ Retrieves all credentials dynamically from **Key Vault**.  
▶ Logs queries and outcomes for compliance auditing.  

---

## 🔹 **moderation_pipeline.py**

```python
"""
Screens user input with Azure Content Moderator before any AI call.
"""
from azure.cognitiveservices.vision.contentmoderator import ContentModeratorClient
from msrest.authentication import CognitiveServicesCredentials
from azure.identity import ManagedIdentityCredential
from azure.keyvault.secrets import SecretClient
import logging

logger = logging.getLogger(__name__)

def moderate_message(text: str):
    cred = ManagedIdentityCredential()
    kv = SecretClient(vault_url="https://mybot-keyvault.vault.azure.net/", credential=cred)
    cm_key = kv.get_secret("content-moderator-key").value

    cm_endpoint = "https://mybot-contentmoderator.cognitiveservices.azure.com/"
    cm = ContentModeratorClient(cm_endpoint, CognitiveServicesCredentials(cm_key))

    r = cm.text_moderation.screen_text(text_content_type="text/plain",
                                       text=text, autocorrect=True, classify=True)

    flagged = (r.terms is not None)
    logger.warning("Flagged input") if flagged else logger.info("Clean input.")
    return (text if not flagged else "[REDACTED]"), flagged
```

▶ Ensures every message is governed by AI moderation rules.  
▶ Moderation events exported to Log Analytics / Sentinel for policy tracking.  

---

## 🧩 **Integrated Azure Services**

| Tier | Recommended Azure Service | Purpose |
|------|---------------------------|----------|
| **App / Bot Tier** | **Azure App Service (Web App for Containers)** | Primary hosting platform; native Diagnostic Settings → Azure Monitor. |
| | (Alternative) **Azure Kubernetes Service (AKS)** | For microservices or high‑scale deployments; integrates Azure Monitor for Containers. |
| **AI Services** | **Cognitive Search + AI Language + Content Moderator** | Knowledge retrieval, language processing, compliance filtering. |
| **Networking** | **VNet Integration + Private Link Endpoints** | Keep AI and data traffic inside Azure backbone. |
| **Security** | **Key Vault + Managed Identity** | Secrets management and non‑interactive auth. |
| **Monitoring & SIEM** | **Azure Monitor + Log Analytics + Sentinel** | Unified telemetry and security incident management [[[1]](https://poe.com/citation?message_id=443913729657&citation=1)][doc_1][[[2]](https://poe.com/citation?message_id=443913729657&citation=2)][doc_2][[[3]](https://poe.com/citation?message_id=443913729657&citation=3)][doc_3]. |

---

## 📊 **Logging and SIEM Integration**

1. Enable Diagnostic Settings on App Service and Key Vault to stream logs to **Log Analytics**.  
2. Link workspace to **Azure Monitor** for live metrics and dashboards.  
3. On the same workspace, enable **Azure Sentinel** to analyze security events and moderation alerts.  
4. Configure **Terraform IaC** or **Azure Policy** to automate diagnostic settings creation.  
5. Route security alerts to Sentinel playbooks for incident management [[[1]](https://poe.com/citation?message_id=443913729657&citation=1)][doc_1][[[2]](https://poe.com/citation?message_id=443913729657&citation=2)][doc_2][[[3]](https://poe.com/citation?message_id=443913729657&citation=3)][doc_3].  

---

## 🔐 **Key Vault Items & Naming Standards**

| Key Name | Typical Value | Example |
|:----------|:--------------|:--------|
| `prod-bot-cogsearch-api-key` | Cognitive Search key | Search index access |
| `prod-bot-contentmoderator-api-key` | Content Moderator Key | For moderation pipeline auth |
| `prod-bot-language-endpoint` | Language Service Private Link URL | AI processing |
| `prod-bot-storage-conn-string` | Blob Storage connection | Persistent assets |
| `prod-bot-sql-conn-string` | SQL Database conn | Telemetry store |

🔹 Pattern → `<env>-<team>-<service>-<parameter>` (e.g., `prod-bot-cogsearch-api-key`)  
Aligns with governance and risk management practices [[[1]](https://poe.com/citation?message_id=443913729657&citation=1)][doc_1][[[2]](https://poe.com/citation?message_id=443913729657&citation=2)][doc_2][[[3]](https://poe.com/citation?message_id=443913729657&citation=3)][doc_3].  

---

## 🏁 **Summary**

This reference solution combines:  
- **Azure App Service (App Tier)** for hosting a bot/API within a VNet‑secured environment.  
- **AI and Moderation Services** accessed via **Private Endpoints**.  
- **Central Monitoring Stack** (Azure Monitor + Log Analytics + Sentinel) for visibility, threat detection, and compliance.  
- **DevSecOps Automation** via Terraform, Managed Identity, and Key Vault.  

It represents an **audit‑ready, secure, and scalable cloud blueprint** consistent with BFSI industry expectations and enterprise digital transformation guidelines [[[1]](https://poe.com/citation?message_id=443913729657&citation=1)][doc_1][[[2]](https://poe.com/citation?message_id=443913729657&citation=2)][doc_2][[[3]](https://poe.com/citation?message_id=443913729657&citation=3)][doc_3].