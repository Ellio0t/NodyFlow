# NodyFlow — Mobile Operations & Incident Guardian for n8n

[![Platform](https://img.shields.io/badge/Platform-Android%20%7C%20iOS%20%7C%20Web-0F172A.svg)](https://nodyflow.com)
[![Security: Zero-Knowledge](https://img.shields.io/badge/Security-Zero--Knowledge-059669.svg)](https://nodyflow.com/security)
[![Website](https://img.shields.io/badge/Website-nodyflow.com-FF7A45.svg)](https://nodyflow.com)

**NodyFlow** is a mobile command center for **n8n** and modern automation teams. Monitor workflow executions, inspect node-level failures, retry runs in one tap, and receive AI-diagnosed push alerts without exposing your server credentials to third-party proxies.

> **Repository Scope:** This public repository (`github.com/Ellio0t/NodyFlow`) hosts the official **open-source n8n integration bridge** (`nodyflow-bridge.json`), setup documentation, and security policy so engineering teams can audit what runs inside their n8n instances. The NodyFlow mobile and web client source code is proprietary.

---

## Architecture & Zero-Knowledge Security

NodyFlow is built around direct device-to-server communication:

```text
+-----------------------------------+       Direct HTTPS / TLS       +-----------------------------------+
|          NodyFlow Client          | -----------------------------> |         Your n8n Instance         |
|  (Android Keystore / iOS Keychain)| <----------------------------- |     (Self-Hosted / Cloud / VPS)   |
+-----------------------------------+                                +-----------------------------------+
                  |                                                                    ^
                  | Push Token (FCM / APNs)                                            |
                  v                                                                    |
+-----------------------------------+     Webhook Incident Trigger   +-----------------+
|   Firebase Cloud Messaging / APNs | <----------------------------- | nodyflow-bridge.json
|     (Zero-Battery Push Wakeup)    |                                +-----------------------------------+
+-----------------------------------+
```

- **Direct Device-to-Server TLS:** Execution queries, workflow toggles, and retries travel directly between your device and your n8n server.
- **No Credential Proxy:** Your n8n API keys are encrypted locally via Android KeyStore / Apple Keychain and are never stored in centralized NodyFlow databases.
- **Auditable Bridge:** The n8n notification bridge (`nodyflow-bridge.json`) is plain, inspectable JSON with no obfuscated code.

---

## Quick Start

### 1. Connect Your n8n Instance

1. In n8n, go to **Settings -> n8n API -> Create an API key**.
2. Open **NodyFlow**, tap **Connect Instance** (or scan a QR code), and enter your server URL and API key.

**Supported QR / Deep Link Formats:**

- **JSON Payload (Recommended):**
  ```json
  {
    "url": "https://your-n8n-instance.com",
    "apiKey": "your-n8n-api-key"
  }
  ```
- **Deep Link URI:**
  ```text
  nodyflow://connect?url=https://your-n8n-instance.com&key=your-n8n-api-key
  ```

### 2. Enable Instant Push Alerts (`nodyflow-bridge.json`)

Receive instant incident alerts without background polling or battery drain:

1. Copy the contents of [`nodyflow-bridge.json`](nodyflow-bridge.json).
2. Open your n8n canvas and paste (`Ctrl + V` / `Cmd + V`).
3. In the **Send Alert to NodyFlow** HTTP Request node, set the `X-NodyFlow-Token` header to your personal token (found in the app under **Profile -> Reliability -> Webhook Setup**).
4. Set the workflow to **Active**.

---

## Key Capabilities

| Capability | Description |
| :--- | :--- |
| **Execution Monitoring** | Real-time status of succeeded, failed, and waiting runs across instances. |
| **Node-Level Diagnostics** | Inspect failing nodes and error payloads without parsing raw JSON logs. |
| **One-Tap Retry** | Re-run failed executions directly from the mobile inbox or push alert. |
| **Flowy Guardian AI** | Contextual root-cause analysis and remediation suggestions for workflow errors. |
| **Multi-Instance** | Switch cleanly between development, staging, and production environments. |
| **Zero-Battery Wakeup** | Event-driven notifications via native FCM / APNs instead of mobile background polling. |

---

## Security, Privacy & Support

- **Security Policy & Disclosure:** [nodyflow.com/security](https://nodyflow.com/security) | `security@nodyflow.com`
- **Privacy Policy:** [nodyflow.com/privacy](https://nodyflow.com/privacy) | `privacy@nodyflow.com`
- **Terms & Conditions:** [nodyflow.com/terms](https://nodyflow.com/terms)
- **Technical Support:** `support@nodyflow.com`

---

## License

The integration templates and documentation in this repository (such as `nodyflow-bridge.json`) are provided under the [MIT License](LICENSE) for inspection and self-hosted deployment. The NodyFlow mobile and web applications remain proprietary software.
