# Operations Flow

See the formal [Contagious Interview Intelligence Summary](contagious-interview-intelligence-summary.md) which includes a break-down of the intelligence used to inform these emulations.

***

{% hint style="info" %}
Not Final....
{% endhint %}

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'darkMode': true, 'background': '#0D1117', 'primaryColor': '#161B22', 'primaryBorderColor': '#334155', 'primaryTextColor': '#E2E8F0', 'lineColor': '#64748B', 'clusterBkg': '#11161D', 'clusterBorder': '#334155' }}}%%
flowchart TD
    subgraph P1 [Phase 1: Initial Access & Lure]
        A1[Poisoned Git Repo<br/>.git/config Clean Filter]
        A2[ClickFix Clipboard Lure<br/>User-Assisted Execution]
    end

    subgraph P2 [Phase 2: Execution & Staging]
        B1[HexEval / XORIndex Loader<br/>Hidden Cache & Node.js Runtime]
    end

    subgraph P3 [Phase 3: Persistence & C2]
        C1[EtherHiding Resolution<br/>Polygon eth_call RPC]
        C2[Host Persistence & Socket.IO<br/>XDG Autostart / Run Key]
        C3[Native Key-Agent<br/>--linux-key-agent]
    end

    subgraph P4 [Phase 4: Actions on Objective]
        D1[BeaverTail / OtterCookie<br/>Browser, Wallet & Key Harvest]
        D2[HTTP/S C2 Exfiltration]
    end

    %% Scenario 1 Path (Crimson)
    A1 -->|Scenario 1| B1
    B1 -->|Scenario 1| D1
    D1 -->|Scenario 1| D2

    %% Scenario 2 Path (Blue)
    A2 -->|Scenario 2| B1
    B1 -->|Scenario 2| C1
    C1 -->|Scenario 2| C2

    %% Out of Scope / Not Emulated (Dashed)
    C2 -.->|Out of Scope v1| C3

    %% Path Styling
    linkStyle 0,1,2 stroke:#EF4444,stroke-width:2px;
    linkStyle 3,4,5 stroke:#38BDF8,stroke-width:2px;
    linkStyle 6 stroke:#64748B,stroke-width:2px,stroke-dasharray: 5 5;
```



































***

## Placeholder examples from how mitre does it (APT29 example)... <a href="#scenario-1" id="scenario-1"></a>

### Scenario 1 <a href="#scenario-1" id="scenario-1"></a>

Based on <a href="https://attack.mitre.org/software/S0050/" target="_blank">CosmicDuke</a>, <a href="https://attack.mitre.org/software/S0051/" target="_blank">MiniDuke</a>, <a href="https://attack.mitre.org/software/S0053/" target="_blank">SeaDuke/SeaDaddy</a>, <a href="https://attack.mitre.org/software/S0046/" target="_blank">CozyDuke/CozyCar</a>, and <a href="https://attack.mitre.org/software/S0037/" target="_blank">HAMMERTOSS</a>

This scenario begins with a legitimate user clicking on a malicious payload delivered via a "spray and pray" spearphishing campaign. The attacker immediately kicks off a "smash-and-grab", rapid espionage mission, gathering and exfiltrating data. After initial exfiltration, the attacker realizes the value of the victim and subsequently deploys a stealthier toolkit, changing TTPs and eventually moving laterally through the rest of the environment. The scenario ends with the execution of previously established persistence mechanisms.

The content to execute this scenario was tested and developed using Pupy, Meterpreter, and other custom/modified scripts and payloads. Pupy and Meterpreter were chosen based on their available functionality and similarities to the adversary's malware within the context of this scenario, but alternative red team tooling could be used to accurately execute these and other APT29 behaviors.

***

### Scenario 2 <a href="#scenario-2" id="scenario-2"></a>

Based on <a href="https://attack.mitre.org/software/S0139/" target="_blank">PowerDuke</a>, <a href="https://attack.mitre.org/software/S0150/" target="_blank">POSHSPY</a>, <a href="https://attack.mitre.org/software/S0054/" target="_blank">CloudDuke</a>, and more recent (2016-2018) TTPs

This scenario begins with a legitimate user clicking on a malicious payload delivered via a targeted spearphishing campaign. The attacker employs a methodical approach to compromising the initial target, establishing persistence, gathering credential material, then finally enumerating and compromising the entire domain. Data is exfiltrated to attacker controlled cloud storage. The scenario ends with a simulated time-lapse where previously established persistence mechanisms are executed.

The content to execute this scenario was tested and developed using PoshC2 and other custom/modified scripts and payloads. PoshC2 was chosen based on its available functionality and similarities to the adversary's malware within the context of this scenario, but alternative red team tooling could be used to accurately execute these and other APT29 behaviors.
