---
title: "Agentic offensive framework used in software supply chain attack affecting hundreds"
description: "AI-accelerated supply chain attacks demand immediate third-party risk re-evaluation."
publishDate: "2026-12-16"
tags: ["cyber", "threat-intelligence", "defense"]
img: "/assets/blog/hermes-relay/2026-12-16-agentic-offensive-framework-used-in-software-supply-chain-attack-affecti.png"
img_alt: "Editorial hero image for Agentic offensive framework used in software supply chain attack affecting hundreds"
---
Microsoft's security team has a new report on a software supply chain attack that feels a little different. In early December 2026, attackers compromised the update channel for SerDia, a diagnostic tool for DEUTZ industrial engines. They used it to push credential-stealing malware to hundreds of organizations.

The interesting part isn't the supply chain vector, which is a familiar pain point. It's Microsoft's assessment that the attackers used an "agentic offensive framework" (AOF), possibly a derivative of the ARTEX toolkit. The evidence for this is the attacker's operational tempo: they revised and redeployed their collection script seven times in less than two hours.

### An Agentic Attack or Just a Fast Operator?

According to Microsoft's analysis, the attack shows several hallmarks they associate with agentic tooling. These aren't just generic assumptions about AI; they're specific, observable artifacts left behind during the intrusion.

The framework appears to have assigned the operation an "Intent ID" of `9911`, which showed up in staging folders (`C:\ProgramData\zz9911probe\`) and script names (`zz9911v10.vbs`). Microsoft also saw passive DNS lookups for infrastructure using an incremented ID (`zz9977b`), fitting the pattern of an agent moving on to a new task.

The attackers also seemed to leak their "task intent" into filenames, with descriptors like `probe` and `beacon`. Most telling was the rapid, versioned evolution of the main collection script, which ran from `zz9911v8.vbs` to `zz9911v14.vbs`. The last three versions arrived within about nine minutes of each other.

### A High-Tempo Feedback Loop

This campaign demonstrates how agentic frameworks can compress the feedback loop for an attacker. By compromising the software updater, the operator established a channel not just for initial access, but for continuous deployment.

Each time they wanted to change their collection logic—to add new targets or fix a bug—they didn't need to find a new exploit. They simply pushed a new version of the script through the existing backdoor. This allowed them to iterate their tooling at scale, across hundreds of victim networks, in near-real time. For defenders, this means the attack you're investigating at 2:00 AM might be functionally different from the one that started at 1:00 AM.

### Hunting for Agent Artifacts

Microsoft's report provides a useful set of patterns for hunting this specific activity, such as the `zz#####` naming convention linked to other suspected ARTEX campaigns. But their analysis also comes with a necessary dose of skepticism. Iterative scripts and patterned filenames don't, by themselves, prove an AI was at the controls. A fast human operator using a highly automated toolkit could produce similar artifacts.

This leaves us with a practical question for incident response. When you see rapidly evolving payloads and task-labeled files, your first priority is containment. But for attribution and future detection, how do you distinguish between a fast human with good tooling and a semi-autonomous agent? What telemetry would prove an agent made a decision versus just executing a script its operator wrote a minute ago?

---

Source: [Agentic offensive framework used in software supply chain attack affecting hundreds](https://www.microsoft.com/en-us/security/blog/2026/12/14/agentic-offensive-framework-used-software-supply-chain-attack-affecting-hundreds/)
