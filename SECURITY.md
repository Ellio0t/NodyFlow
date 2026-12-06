# Security Policy — NodyFlow

NodyFlow is engineered around a **Zero-Knowledge Architecture**. Developer infrastructure and automation credentials belong exclusively to the operator.

---

## Core Security Principles

### 1. Zero-Knowledge Client Architecture
- **Direct Device-to-Server Communication:** The NodyFlow mobile and web clients communicate **directly** with your automation platform (n8n, Make, or custom webhook endpoints) over HTTPS/TLS.
- **No Intermediary Proxies:** NodyFlow does **not** route your n8n API keys, database queries, execution payloads, or workflow definitions through any intermediate proprietary servers.
- **Local-First & Guest Mode:** The application can be used without a centralized account. Instance URLs and credentials remain strictly on your device.

### 2. Encryption at Rest & In Transit
- **In Transit:** All communication between the client and your automation server is enforced over HTTPS/TLS.
- **At Rest:** On-device credentials (such as n8n API keys) are stored using platform-native hardware-backed sandboxing:
  - **Android:** Encrypted storage backed by Android KeyStore.
  - **iOS:** Apple Keychain Services with Secure Enclave protection.

### 3. Open-Source Integration Transparency
- All workflow templates and notification bridges published in the public [NodiFlow companion repository](https://github.com/Ellio0t/NodyFlow) (`nodyflow-bridge.json`) are plain, human-readable JSON so teams can audit every node running on their instance.

---

## Supported Versions

Active security patches and updates are provided for the following releases:

| Version | Supported |
| ------- | --------- |
| 1.2.x   | Yes       |
| 1.1.x   | Yes       |
| < 1.0.0 | No        |

---

## Reporting a Vulnerability

If you discover a vulnerability or security flaw, please do **not** open a public GitHub issue.

Report it responsibly through our private disclosure channel:

1. **Email:** Send full technical details to `security@nodyflow.com` (see also [nodyflow.com/security](https://nodyflow.com/security) and `/.well-known/security.txt`).
2. **Details to Include:**
   - Vulnerability category (e.g., credential handling, authentication bypass, injection).
   - Step-by-step reproduction instructions or proof-of-concept.
   - Target platform and app version tested.
3. **Response Time:** We acknowledge receipt within **24–48 hours** and provide a remediation timeline.
4. **Coordinated Disclosure:** Please withhold public disclosure until a patch has been released to protect active users.
