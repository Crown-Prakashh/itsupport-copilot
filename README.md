# 🤖 IT Support Copilot — Azure AI Foundry

An AI-powered IT Support agent built on **Azure AI Foundry** using **grok-4.3**, designed to help IT teams troubleshoot Microsoft 365, Windows, Entra ID, SCCM, networking, and endpoint management issues — fast.

---

## 📸 Screenshots

| Playground | Deployments | Live Response |
|---|---|---|
| ![Playground](screenshots/playground.png) | ![Deployments](screenshots/deployments.png) | ![Response](screenshots/response-example.png) |

---

## 🧠 What It Does

For every IT issue submitted, the agent responds with a structured format:

1. **Summarise the problem** — clear restatement of the issue
2. **Likely causes** — bulleted list of root cause candidates
3. **Step-by-step troubleshooting** — numbered steps with PowerShell commands where applicable
4. **Verify resolution** — how to confirm the fix worked
5. **Escalation path** — when and how to escalate

---

## 🛠️ Tech Stack

| Component | Detail |
|---|---|
| Platform | Azure AI Foundry |
| Model | grok-4.3 (Global Standard deployment) |
| Tools | Web Search (Bing Grounding) |
| Protocol | Responses API |
| Identity | Entra Agent Identity (managed) |

---

## 📋 Agent Coverage

- Microsoft 365 (Exchange, SharePoint, OneDrive)
- Outlook (classic & new)
- Microsoft Teams
- Windows 10 & Windows 11
- Entra ID (Azure AD)
- SCCM / Configuration Manager
- Active Directory
- Networking fundamentals (OSI-layer aware)
- Endpoint management

---

## 🚀 Getting Started

### 1. Clone the repo

```bash
git clone https://github.com/crown-prakashh/itsupport-copilot.git
cd itsupport-copilot
```

### 2. Deploy to Azure AI Foundry

1. Go to [Azure AI Foundry](https://ai.azure.com) and create a new project
2. Navigate to **Agents → Create Agent**
3. Switch to the **YAML** tab and paste the contents of `agent_config.yaml`
4. Deploy **grok-4.3** under **Deployments → Deploy a base model**
5. Save and **Publish** the agent

### 3. Call the agent via API

```python
import requests

endpoint = "https://<your-resource>.services.ai.azure.com/..."
headers = {
    "Authorization": "Bearer <your-token>",
    "Content-Type": "application/json"
}

payload = {
    "messages": [
        {"role": "user", "content": "A user cannot access a shared mailbox in Outlook."}
    ]
}

response = requests.post(endpoint, headers=headers, json=payload)
print(response.json())
```

> Replace `<your-resource>` and `<your-token>` with your Azure AI Foundry endpoint and auth token.

---

## 📄 Agent Configuration

See [`agent_config.yaml`](./agent_config.yaml) for the full agent definition including:
- System instructions
- Tool configuration (web search)
- Model settings
- Identity & blueprint IDs

---

## 💡 Example Queries

```
A user cannot access a shared mailbox in Outlook.
A laptop is connected to Wi-Fi but cannot access the internet.
A user's MFA prompt keeps failing on sign-in.
SCCM client is not reporting to the management point.
Teams calls dropping every 5 minutes on corporate network.
```

---

## 🗺️ Roadmap

- [ ] Connect to Microsoft Teams channel for helpdesk use
- [ ] Add Knowledge Base grounding with internal IT runbooks
- [ ] Enable Memory for persistent session context
- [ ] Set up Evaluation dataset for automated quality testing
- [ ] A2A protocol integration for multi-agent orchestration

---

## 📜 License

MIT

---

## 🙋 Author

Built by [Prakash] (www.linkedin.com/in/bhandariprakash2004) — feel free to connect!
