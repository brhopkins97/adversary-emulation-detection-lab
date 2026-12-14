# Adversary Emulation & Detection Library

## Overview

An open-source, [MITRE ATT\&CK Evaluations](https://attackevals.github.io/ael/) inspired purple team library pairing automated lab infrastructure (provisioned with IaC) with binary instrumentation, telemetry analysis, and validated detections (Sigma, Yara, eBPF).

Emulation plans provide a reproducible approach to replicating a specific adversary from initial access through collection and exfiltration. Each scenario is structured around real-world threat intelligence and pairs offensive execution mechanics with host, kernel, and cloud telemetry analysis.

## Emulation Plans

> The below emulation plans are not completed and represent a work in progress

| Emulation Plan                                                     | Intelligence Summary                                                                                                                                                                                                              | Scope & Focus                                               |
| ------------------------------------------------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------- |
| [**APT38**](https://attack.mitre.org/groups/G0082/?googsrc=ai-uk)  | North Korean state-sponsored cyber threat group linked to the Reconnaissance General Bureau that focuses on large-scale financial theft, more recently including cryptocurrency.                                                  | Financial, Banking, Crypto, Windows                         |
| [**Contagious Interview**](https://attack.mitre.org/groups/G1052/) | North Korean state-sponsored campaign targeting software and Web3 developers through fraudulent technical interviews, malicious repositories, and ClickFix lures to deploy cross-platform credential and cryptocurrency stealers. | Web3, Software Development, Crypto, Linux / macOS / Windows |

## Directory Structure

Every emulation plan targets a specific threat actor, campaign, or intrusion set. The root `README` for each adversary details information around the threat actors tactics, techniques, and procedures (TTPs), tooling, and high profile indicators of compromise. All of this information is cross referenced against reputable threat intelligence sources and mapped to the MITRE [ATT\&CK](https://attack.mitre.org/), [D3FEND](https://d3fend.mitre.org/), and [AADAPT](https://aadapt.mitre.org/) frameworks, alongside being structured and storyboarded from the [Cyber Kill Chain](https://www.lockheedmartin.com/en-us/capabilities/cyber/cyber-kill-chain.html) .

The operational flow outlines the full, end-to-end kill chain. Rather than using generic attack trees, these scenarios map realistic tradecraft progression, from initial staging and execution through lateral movement and objective achievement.

Execution procedures are broken down into granular, repeatable steps designed for both manual execution and automated ingestion. Each plan provides the prerequisite environment setups and expected host or kernel artifacts (such as Tetragon and ETW event logs or sandbox telemetry), with machine-readable formats ready for integration into automated validation tooling.

