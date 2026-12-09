---
description: >-
  North Korean state-sponsored RGB group active since 2015 that specializes in
  global financial, banking, and cryptocurrency heists across dozens of
  countries.
---

# APT38

***

## Table of Contents

* [Intelligence Summary](apt38-intelligence-summary.md)
* [Operations Flow](operations-flow.md)
* [Emulation Plan](emulation-plan/)
  * [Scenario A Infrastructure](emulation-plan/scenario-a-infrastructure.md)
  * [Scenario A](emulation-plan/scenario-a.md)
  * [Scenario B Infrastructure](emulation-plan/scenario-b-infrastructure.md)
  * [Scenario B](emulation-plan/scenario-b.md)
  * [Plan as YAML](plan-as-yaml.md)
* [Detection & Mitigation](detection-and-mitigation/)
  * [Telemetry & Baseline Gaps](detection-and-mitigation/telemetry-and-baseline-gaps.md)
  * [Detection Logic (Sentinel KQL & Sigma)](detection-and-mitigation/detection-logic-sentinel-kql-and-sigma.md)
  * [Active Mitigation (eBPF, D3FEND, CoA Matrix)](detection-and-mitigation/active-mitigation-ebpf-d3fend-coa-matrix.md)
  * [False-Positive Tuning, Edge Cases & Fleet Notes](detection-and-mitigation/false-positive-tuning-edge-cases-and-fleet-notes.md)
* [Changelog](changelog.md)

***

## Adversary Overview

APT38 (aka. _Stardust Chollima_, _Sapphire Sleet, Bluenoroff_) is a Democratic People’s Republic of Korea (DPRK)-nexus adversary that has been active operationally since at least 2014. APT38 is known for conducting operations to generate currency to fund the regime, rather that conducting espionage operations like other Lazarus sub-groups.

{% hint style="info" %}
Note that **APT38** (`G0082`) is used here as the canonical analytical anchor for DPRK state-sponsored financial operations, while acknowledging vendor clustering overlaps with BlueNoroff / Sapphire Sleet / Stardust Chollima and related campaigns such as TraderTraitor and IT Workers.



While MITRE ATT\&CK tracks APT38 as a standalone group, frontline incident response across the Web3 ecosystem demonstrates that it functions operationally as a broader umbrella encompassing multiple specialized sub-clusters or task forces. Accordingly, the scenarios in this library model concrete, consistent behaviors observed across this financial-nexus ecosystem rather than asserting rigid attribution to a single isolated unit.
{% endhint %}

The **Intelligence Summary** overviews the threat actor and details the most reputable and up to date intelligence sources that describe APT38, their motivations, objectives, and observed target industries. It further describes a representative APT38 Operational Flow along with their publicly attributed Tactics, Techniques, and Procedures (TTPs) mapped to MITRE.

The **Operations Flow** chain together the techniques into a logical order as they commonly occur in documented intrusions attributed to APT38. Those chains in turn are broken up into separate scenarios for the purpose of diversity and to showcase a broader range of TTPs:

* **Scenario A** is a work in progress.



* **Scenario B** is a work in progress ([Inspired by this](https://ctrlaltintel.com/research/DPRK-Crypto-Heist/))



The APT38 **Emulation Plan** provides a human-readable, step-by-step and command-by-command implementation of APT38 TTPs. Structurally, the plan is organized into an infrastructure setup guide followed by two distinct operational scenarios, as defined in the Operations Flow. The infrastructure section details how to provision and configure the environment required to execute both scenarios.

Alongside the human-readable documentation is a machine-readable plan implemented in YAML. This YAML file encapsulates all steps, commands, and syntax for both Scenario A and Scenario B, with a schema structured so that every automated step maps directly to its corresponding entry in the human-readable guide.

The **Detection & Mitigation** section provides an end-to-end defensive blueprint for every stage of the kill chain. It maps the specific telemetry required to close visibility gaps, pairs asynchronous detection logic (Sentinel KQL and Sigma) for alert triage with synchronous kernel-level enforcement (eBPF `Sigkill`) mapped to MITRE D3FEND, and documents false-positive tuning opportunities where required.

## Acknowledgements and References

Below is a list of reputable threat intelligence sources, community and vendor research, and sources used to inform the build of this adversary emulation:

* [https://attack.mitre.org/groups/G0082/](https://attack.mitre.org/groups/G0082/)
* [https://github.com/tayvano/lazarus-bluenoroff-research](https://github.com/tayvano/lazarus-bluenoroff-research)

## Responsible Use Statement

This library contains live malware artifacts, payloads, and emulation procedures intended solely for legitimate security research, detection validation, and educational testing within a properly architected, isolated lab environment.

* **Guide:** [AWS Malware Architecture Design and Acceptable Use Policy](https://aws.amazon.com/blogs/security/malware-analysis-on-aws-setting-up-a-secure-environment/)
* **Guide:** [Azure Getting Started with Security Architecture Design](https://learn.microsoft.com/en-us/azure/architecture/security/security-get-started)
