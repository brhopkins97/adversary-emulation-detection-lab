# APT38 Intelligence Summary

### Adver

***

## Adversary Metadata

**Name:** <mark style="color:$secondary;">APT38</mark>

**MITRE Group ID:** <mark style="color:$secondary;">G0082</mark>

**Associated Naming (AKA):** <mark style="color:$secondary;">NICKEL GLADSTONE</mark>, <mark style="color:$secondary;">BeagleBoyz</mark>, <mark style="color:$secondary;">Bluenoroff</mark>, <mark style="color:$secondary;">Stardust Chollima</mark>, <mark style="color:$secondary;">Sapphire Sleet</mark>, <mark style="color:$secondary;">COPERNICIUM</mark>

**Active Since:** <mark style="color:$secondary;">2014</mark>

**MITRE Link:** [https://attack.mitre.org/groups/G0082/](https://attack.mitre.org/groups/G0082/)

***

## Adversary Details

APT38 (aka. _Stardust Chollima_, _Sapphire Sleet, Bluenoroff_) is a Democratic People’s Republic of Korea (DPRK)-nexus adversary that has been active operationally since at least 2014. APT38 is known for conducting operations to generate currency to fund the regime, rather that conducting espionage operations like other Lazarus sub-groups.

{% hint style="info" %}
Note that **APT38** (`G0082`) is used here as the canonical analytical anchor for DPRK state-sponsored financial operations, while acknowledging vendor clustering overlaps with BlueNoroff / Sapphire Sleet / Stardust Chollima and related campaigns such as TraderTraitor and IT Workers.



While MITRE ATT\&CK tracks APT38 as a standalone group, frontline incident response across the Web3 ecosystem demonstrates that it functions operationally as a broader umbrella encompassing multiple specialized sub-clusters or task forces. Accordingly, the scenarios in this library model concrete, consistent behaviors observed across this financial-nexus ecosystem rather than asserting rigid attribution to a single isolated unit.
{% endhint %}

**Objectives:** APT38 is thought to be a highly organised and well resourced cyber threat group working under the North Korean state (specifically linked to the Reconnaissance General Bureau) with a penchant for financial theft rather than political or espionage led objectives. Active since at least 2014, the group conducts large-scale monetary heists to generate illicit revenue and bypass international sanctions, targeting high-value transaction infrastructure to siphon hundreds of millions of dollars per operation.

**Target Industries:** APT38 operations have been directed primarily against financial institutions, payment processors, and digital asset infrastructure globally. Historically focused on commercial banks and interbank messaging environments (such as SWIFT endpoints), the broader DPRK financial-nexus ecosystem (overlapping with BlueNoroff and [TraderTraitor](https://www.cisa.gov/news-events/cybersecurity-advisories/aa22-108a)) has expanded aggressively into cryptocurrency exchanges, Web3 infrastructure providers, decentralized finance (DeFi) protocols, and institutional digital-asset custodians.

**Operations:** In terms of operational tradecraft, APT38 is distinguished by patient, financially motivated intrusions that combine custom malware use with living off the land binaries (LOLBins) to compromise transaction infrastructure.

Rather than prioritising traditional espionage, APT38 executes methodical, multi-stage campaigns characterised by extended dwell times, averaging roughly 155 days and occasionally spanning up to two years, prior to initiating fraudulent transfers (documented in <a href="https://services.google.com/fh/files/misc/apt38-un-usual-suspects.pdf" target="_blank">Mandiant's APT38 analysis</a>). Across its operations, the group pairs custom implants, command-line tunnelers, and application-layer transaction manipulators with scorched-earth anti-forensics techniques designed to destroy evidence immediately after the funds are extracted.

APT38 is reported to have attained initial access primarily through strategic web compromises (watering holes) on targeted financial portals (`T1189`) and spearphishing campaigns (`T1566.001`, `T1566.002`) aimed at developers, system administrators, and payment operators. In modern Web3 and digital-asset intrusions tracked across overlapping DPRK clusters, initial footholds have also relied heavily on social engineering via social media platforms and trojanised software packages (`T1204.002`, `T1195.002`). Following initial execution (`T1059.001`, `T1059.003`), operators perform host-based enumeration and network discovery using native administrative utilities (`T1082`, `T1049`, `T1016`, `T1518`) to map internal topology and identify segmented payment or signing environments.

Once a target environment is better understood, APT38 shifts from initial foothold and internal reconnaissance to lateral movement. Operators harvest local credentials and stored secrets (`T1003`, `T1552.001`) and move laterally across corporate segments using Windows Admin Shares, `PsExec`, and remote service creation (`T1021.002`, `T1569.002`). To bridge segmented networks and reach isolated SWIFT endpoints or cryptocurrency custody nodes, the group deploys custom encrypted command-line tunnelers and port-forwarding utilities alongside legitimate tools such as `PuTTY`/`Plink` (`T1572`, `T1090`).

Unlike espionage-focused groups that seek to preserve long-term covert access post-exfiltration, APT38's actions on objective centres on covert transaction execution followed by aggressive anti-forensic destruction (that produces loud logs). Prior to or during fund extraction, operators have deployed custom application-layer tools to intercept and alter financial messages or local logs in transit (`T1565`). Immediately following successful transfers, APT38 routinely clears Windows Event Logs (`T1070.001`), wipes staged binaries (`T1070.004`) from disk, and executes destructive MBR or disk-overwriting malware (`T1561.001`, `T1561.002`) to render compromised hosts unbootable and impede incident response.

<figure><img src="../../.gitbook/assets/APT38_G0082.svg" alt=""><figcaption><p><a href="https://mitre-attack.github.io/attack-navigator/#layerURL=https%3A%2F%2Fattack.mitre.org%2Fgroups%2FG0082%2FG0082-enterprise-layer.json">MITRE ATT&#x26;CK Navigator</a></p></figcaption></figure>

## Diamond Model

WIP

## Software

| Name                                                               | Associated Software                   | Software Type              | Availability                                                 | Emulation Note(s)                                                                                                                              |
| ------------------------------------------------------------------ | ------------------------------------- | -------------------------- | ------------------------------------------------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------- |
| DarkComet   ([S0034](https://attack.mitre.org/software/S0334/))    | DarkKomet, Fynloski, Krademok, FYNLOS | Malware, Backdoor, Windows | Free / Publicly Available _(Discontinued commodity builder)_ | APT38 used DarkComet for remote access and data collection; emulated behaviourally via Python C2, discovery, and registry persistence scripts. |



















