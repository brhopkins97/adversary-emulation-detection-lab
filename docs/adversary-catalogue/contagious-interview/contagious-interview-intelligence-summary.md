# Contagious Interview Intelligence Summary

***

## Adversary Metadata

**Name:** <mark style="color:$secondary;">Contagious Interview</mark>

**MITRE Group ID:** <mark style="color:$secondary;">G1052</mark>

**Associated Naming (AKA):** <mark style="color:$secondary;">DeceptiveDevelopment</mark>, <mark style="color:$secondary;">Gwisin Gang</mark>, <mark style="color:$secondary;">Tenacious Pungsan</mark>, <mark style="color:$secondary;">DEV#POPPER</mark>, <mark style="color:$secondary;">PurpleBravo</mark>, <mark style="color:$secondary;">TAG-121</mark>

**Active Since:** <mark style="color:$secondary;">2023</mark>

**MITRE Link:** [https://attack.mitre.org/groups/G1052/](https://attack.mitre.org/groups/G1052/)

***

## Adversary Details

Contagious Interview is a North Korea–aligned threat cluster active since at least 2023 that conducts financially motivated intrusions alongside cyberespionage, focusing on the theft of cryptocurrency, developer credentials, and source code. Operating across Windows, macOS, and Linux, the group primarily lures software engineers and Web3 developers through fraudulent recruitment tasks, trojanised code repositories, and ClickFix prompts to deploy cross-platform `Node.js` stealers and remote access tooling.

**Objectives:** Operating across the broader DPRK revenue-generation ecosystem (overlapping in tradecraft with TraderTraitor and Sapphire Sleet), the group focuses on siphoning cryptocurrency assets, harvesting developer credentials, and stealing proprietary source code to enable downstream treasury compromises and supply-chain access.

**Target Industries:** Contagious Interview operations are directed primarily against software engineers, Web3 developers, cryptocurrency startups, and decentralized finance (DeFi) projects globally. Through fraudulent job recruitment campaigns and commercial ClickFix lures, the group targets individuals holding privileged developer workstation access, smart-contract deployment keys, and browser-based or desktop cryptocurrency wallets across Windows, macOS, and Linux environments.

**Operations:** In terms of operational tradecraft, Contagious Interview is distinguished by high-tempo, socially engineered lures, such as weaponized Git clean filters in take-home coding tasks and ClickFix prompts, paired with a modular, cross-platform `Node.js` stealer and remote access backend (`BeaverTail`, `OtterCookie`, `OtterCandy`) that leverages blockchain smart contracts (EtherHiding) for resilient command-and-control resolution.

### Initial Access

Contagious Interview is reported to have attained initial access primarily through targeted social engineering campaigns aimed at software engineers and Web3 developers, posing as recruiters offering fraudulent coding assessments or take-home tasks over professional networking and messaging platforms (`T1566.002`, `T1566.003`). To trigger code execution without relying on overt build scripts or Git hooks, operators distribute archive-packaged or Fossil-hosted repositories containing armed `.git/config` `clean` filters (`T1195.002`, `T1204`) that silently execute staged shell commands when a victim runs routine read-only commands such as `git status` or `git diff`, alongside commercial ClickFix clipboard lures served to broader web visitors (`T1204.001`). Following initial execution, a multi-stage bootstrapper establishes a hidden staging directory (`~/.cache/rt/` or `%LOCALAPPDATA%\rt\`), deploys a standalone Node.js runtime, and fetches modular JavaScript stealers and remote access tooling such as BeaverTail, OtterCookie, and OtterCandy (`T1059.007`).

### Intrusion & C2 Operations

Once the `Node.js` implant (`main.js`) is staged into hidden local directories (`~/.vs_cache/` or `%LOCALAPPDATA%\WinSvcCache\`), Contagious Interview shifts from initial execution to command-and-control resolution and host persistence. Rather than hardcoding static command-and-control addresses, recent OtterCandy loaders perform read-only `eth_call` queries against public Polygon smart contracts, only falling back to URL shorteners when RPC endpoints are unreachable; to dynamically retrieve active C2 endpoints via EtherHiding tradecraft (`T1102`, `T1071.001`). To survive reboots and maintain continuous interactive access over Socket.IO channels, operators install platform-specific persistence mechanisms such as Linux XDG autostart entries (`~/.config/autostart/`) or Windows scheduled tasks and Run keys (`T1547.001`, `T1053.005`), while spawning native key-agent routines (`--linux-key-agent`, `--win-key-agent`) to capture keystrokes (`T1056.001`).

### Actions on Objective

Unlike classic banking-focused DPRK clusters that culminate in loud destructive wiper activity, Contagious Interview's actions on objective centre on silent, comprehensive credential and digital-asset harvesting from compromised developer workstations. Operators systematically enumerate and extract browser login databases, session cookies, and Web3 wallet extensions (such as MetaMask and Coinbase Wallet), alongside standalone desktop cryptocurrency wallets, Telegram session files (`tdata`), SSH keys, and cloud/container credentials (`T1555.003`, `T1539`, `T1552.001`, `T1005`). Collected archives are exfiltrated over HTTP/S C2 channels (`T1041`) to enable downstream treasury drainage, source-code theft, or follow-on supply-chain intrusions against the victim's employer.

<figure><img src="../../.gitbook/assets/Contagious_Interview_G1052.svg" alt=""><figcaption><p><a href="https://mitre-attack.github.io/attack-navigator/#layerURL=https%3A%2F%2Fattack.mitre.org%2Fgroups%2FG1052%2FG1052-enterprise-layer.json">MITRE ATT&#x26;CK Navigator</a></p></figcaption></figure>

## Diamond Model

<div align="center"><figure><img src="../../.gitbook/assets/image.png" alt=""><figcaption></figcaption></figure></div>

## Software

| Name                                                                                       | Associated Software         | Software Type | Profile                            | Notes                                                                                                                                                                                                           |
| ------------------------------------------------------------------------------------------ | --------------------------- | ------------- | ---------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
|  BeaverTail   ([S1246](https://attack.mitre.org/software/S1246))                           | HexEval Loader              | Malware       | Custom, JavaScript, Cross Platform | Contagious Interview used BeaverTail for browser credential and Web3 wallet harvesting.                                                                                                                         |
| HexEval Loader ([S1249](https://attack.mitre.org/software/S1249))                          | BeaverTail                  | Malware       | Custom, Cross Platform             | HexEval is a hex-encoded loader that collects host data, decodes follow up scripts, and behaves as a loader for BeaverTail.                                                                                     |
| InvisibleFerret ([S1245](https://attack.mitre.org/software/S1245))                         | BeaverTail                  | Malware       | Custom, Python, Cross Platform     | InvisibleFerret is a modular python module used for exfiltration and remote access. It is introduced into an environment through BeaverTail.                                                                    |
| XORIndex Loader ([S1248](https://attack.mitre.org/software/S1248))                         | BeaverTail                  | Malware       | Custom, Cross Platform             | XORIndex is an xor-encoded loader for BeaverTail.                                                                                                                                                               |
| OtterCookie ([Overview](https://malpedia.caad.fkie.fraunhofer.de/details/js.otter_cookie)) | BeaverTail, InvisibleFerret | Malware       | Custom, JavaScript, Cross Platform | Modular Node.js backdoor and infostealer that harvests browser credentials, macOS keychains, clipboard data, and Web3 wallet extensions while establishing a persistent Socket.IO remote access channel.        |
| OtterCandy ([Overview](https://malpedia.caad.fkie.fraunhofer.de/details/js.ottercandy))    | OtterCookie, RATatouille    | Malware       | Custom, JavaScript, Cross Platform | Node.js stealer and RAT combining capabilities from OtterCookie and RATatouille; leverages Polygon smart contract `eth_call` queries (EtherHiding) for dynamic C2 resolution and supports WSL path translation. |



















