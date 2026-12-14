---
description: >-
  Contagious Interview is a DPRK threat cluster active since at least 2023,
  conducting intrusions for espionage and financial theft. Known for stealing
  cryptocurrency and source code.
---

# Contagious Interview

***

## Table of Contents

* [Intelligence Summary](contagious-interview-intelligence-summary.md)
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

Contagious Interview is a North Korea–aligned threat cluster active since at least 2023 that conducts financially motivated intrusions alongside cyberespionage, focusing on the theft of cryptocurrency, developer credentials, and source code. Operating across Windows, macOS, and Linux, the group primarily lures software engineers and Web3 developers through fraudulent recruitment tasks, trojanised code repositories, and ClickFix prompts to deploy cross-platform `Node.js` stealers and remote access tooling such as [BeaverTail](https://malpedia.caad.fkie.fraunhofer.de/details/js.beavertail), [OtterCookie](https://malpedia.caad.fkie.fraunhofer.de/details/js.otter_cookie), and [OtterCandy](https://malpedia.caad.fkie.fraunhofer.de/details/js.ottercandy).

The **Intelligence Summary** overviews the threat actor and details the most reputable and up to date intelligence sources that describe Contagious Interview, their motivations, objectives, and observed target industries. It further describes a representative Contagious Interview Operational Flow along with their publicly attributed Tactics, Techniques, and Procedures (TTPs) mapped to MITRE.

The **Operations Flow** chain together the techniques into a logical order as they commonly occur in documented intrusions attributed to Contagious Interview. Those chains in turn are broken up into separate scenarios for the purpose of diversity and to showcase a broader range of TTPs:

* **Scenario A** is a work in progress.



* **Scenario B** is a work in progress



The Contagious Interview **Emulation Plan** provides a human-readable, step-by-step and command-by-command implementation of Contagious Interview TTPs. Structurally, the plan is organized into an infrastructure setup guide followed by two distinct operational scenarios, as defined in the Operations Flow. The infrastructure section details how to provision and configure the environment required to execute both scenarios.

Alongside the human-readable documentation is a machine-readable plan implemented in YAML. This YAML file encapsulates all steps, commands, and syntax for both Scenario A and Scenario B, with a schema structured so that every automated step maps directly to its corresponding entry in the human-readable guide.

The **Detection & Mitigation** section provides an end-to-end defensive blueprint for every stage of the kill chain. It maps the specific telemetry required to close visibility gaps, pairs asynchronous detection logic (Sentinel KQL and Sigma) for alert triage with synchronous kernel-level enforcement (eBPF `Sigkill`) mapped to MITRE D3FEND, and documents false-positive tuning opportunities where required.

## Acknowledgements and References

Below is a list of reputable threat intelligence sources, community and vendor research, and sources used to inform the build of this adversary emulation:

* [https://attack.mitre.org/groups/G1052/](https://attack.mitre.org/groups/G1052/)
* [https://github.com/tayvano/lazarus-bluenoroff-research](https://github.com/tayvano/lazarus-bluenoroff-research)
* [https://www.validin.com/blog/inoculating\_contagious\_interview\_with\_validin/](https://www.validin.com/blog/inoculating_contagious_interview_with_validin/)
* [https://www.esentire.com/blog/bored-beavertail-yacht-club-a-lazarus-lure](https://www.esentire.com/blog/bored-beavertail-yacht-club-a-lazarus-lure)
* [https://www.esentire.com/blog/bored-beavertail-invisibleferret-yacht-club-a-lazarus-lure-pt-2](https://www.esentire.com/blog/bored-beavertail-invisibleferret-yacht-club-a-lazarus-lure-pt-2)
* [https://www.elastic.co/security-labs/threat-command/contagious-interview-malware-svg-steganography](https://www.elastic.co/security-labs/threat-command/contagious-interview-malware-svg-steganography)
* [https://www.microsoft.com/en-us/security/blog/2026/03/11/contagious-interview-malware-delivered-through-fake-developer-job-interviews/](https://www.microsoft.com/en-us/security/blog/2026/03/11/contagious-interview-malware-delivered-through-fake-developer-job-interviews/)

## Responsible Use Statement

This library contains live malware artifacts, payloads, and emulation procedures intended solely for legitimate security research, detection validation, and educational testing within a properly architected, isolated lab environment.

* **Guide:** [AWS Malware Architecture Design and Acceptable Use Policy](https://aws.amazon.com/blogs/security/malware-analysis-on-aws-setting-up-a-secure-environment/)
* **Guide:** [Azure Getting Started with Security Architecture Design](https://learn.microsoft.com/en-us/azure/architecture/security/security-get-started)
