# 🛡️ SecurityOne AI Guard

**SecurityOne AI Guard** is an enterprise-grade, offline-first, Artificial Intelligence security suite designed to protect your Windows endpoint against zero-day malware, unauthorized access, and data leaks without ever sending your sensitive information to the cloud.

Built with **Electron**, **Node.js**, and on-device **Machine Learning (ONNX)**, SecurityOne brings powerful heuristics right to your desktop.

## ✨ Features

- **🧠 Neural Engine Analysis:** On-device AI models analyze file signatures, behavioral heuristics, and structural anomalies to detect zero-day threats instantly.
- **🔌 USB Autorun Shield:** Monitors all external drives upon connection, blocking malicious autorun scripts, hidden executables, and manipulated `.lnk` files before they execute.
- **👁️ Privacy & RAT Monitor:** Continuously scans for unauthorized telemetry, hidden registry modifications, and active Remote Access Trojans (RATs) trying to exfiltrate your data.
- **📂 Deep File & Memory Scanning:** Analyzes active memory processes and deep filesystem structures without consuming massive CPU overhead.
- **🌐 Network & Traffic Reputation:** Maps active network connections against known malicious IP protocols and flags suspicious outbound data streams.
- **🔒 Data Leak Prevention (DLP):** Monitors clipboard activity to prevent the accidental or malicious extraction of PII (Personally Identifiable Information), credit cards, and credentials.
- **🖥️ Browser Extension Sandbox:** Audits Chromium-based localized extension manifests to detect and proactively remove malicious or invasive browser add-ons.

## 🚀 Installation & Build Instructions

### Prerequisites
- Node.js (v18+)
- Python 3.x (Required for `node-gyp` native modules)
- A Windows 10/11 environment.



### 4. Build for Production / Microsoft Store
This project uses `electron-builder` to generate a Windows NSIS Installer (`.exe`) and a Microsoft Store Package (`.appx`).
```bash
npm run build
```
Once the build is complete, you will find `SecurityOne AI Guard 1.0.0.appx` in the `/dist` directory.

## 📁 Core Architecture

- **`main.js`**: The Electron main process. Initializes secure IPC bridges and orchestrates background monitoring threads (USB, Network, Processes).
- **`renderer.js`**: The frontend UI engine handling asynchronous DOM updates and user interactions.
- **`src/modules/`**: Contains the logic for the various defense shields (`USBMonitor.js`, `ProcessMonitor.js`, `PrivacyMonitor.js`, etc.).
- **`src/ai/ThreatEngine.js`**: The core heuristic engine that bridges Node.js with the local ONNX machine learning models.
- **`resources/models/`**: Stores the offline `.onnx` models used for threat classification.

## 🔐 Security & Privacy First

SecurityOne AI Guard was built on the philosophy of **Zero Trust** and **Total Privacy**:
- **No Cloud Dependency:** We do not upload your files, clipboard data, or scan results to any server. 
- **Isolated Contexts:** The renderer operates strictly with `contextIsolation: true` and `nodeIntegration: false` to prevent cross-site scripting (XSS) or remote code execution (RCE) vulnerabilities.

## 📄 License

This project is licensed under the [ISC License](LICENSE). 
