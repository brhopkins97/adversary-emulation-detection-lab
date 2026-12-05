# Adversary Emulation & Detection Library

An open-source, [MITRE ATT&CK Evaluations](https://attackevals.github.io/ael/) inspired purple team library pairing automated lab infrastructure (OpenTofu & Ansible) with binary instrumentation, telemetry analysis, and validated detections (Sigma, YARA, eBPF/Tetragon).

## Evaluation Methodology

Each emulation step is evaluated against host, network, and cloud telemetry using four classification tiers:

| Outcome | Definition |
| :--- | :--- |
| **Prevented** | Endpoint, kernel, or cloud control blocked malicious process execution before completion. |
| **Alerted** | High-confidence detection rule fired on events with actionable context. |
| **Logged Only** | Raw telemetry captured (Sysmon, Tetragon, CloudTrail), but no analytic rule triggered. |
| **Telemetry Gap** | Blind spot in current visibility stack requiring sensor or logging changes. |

## Active Focus Areas

* **DPRK / Web3 Operations:** TraderTraitor, BeaverTail, and cross-platform developer supply-chain tradecraft.
* **Hybrid Telemetry Engineering:** Sysmon, Windows ETW, Cilium/Tetragon eBPF, and AWS CloudTrail & MS Sentinel correlation.
