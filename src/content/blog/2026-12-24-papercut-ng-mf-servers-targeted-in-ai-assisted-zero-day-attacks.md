---
title: "PaperCut NG, MF servers targeted in AI-assisted zero-day attacks"
description: "Immediately harden internet-facing services against AI-driven zero-day attacks."
publishDate: "2026-12-24"
tags: ["cyber", "threat-intelligence", "defense"]
img: "/assets/blog/hermes-relay/2026-12-24-papercut-ng-mf-servers-targeted-in-ai-assisted-zero-day-attacks.png"
img_alt: "Editorial hero image for PaperCut NG, MF servers targeted in AI-assisted zero-day attacks"
---
PaperCut is blaming "AI-assisted" attacks for new zero-days targeting its print management software. According to a [report from BleepingComputer](https://www.bleepingcomputer.com/news/security/papercut-ng-mf-servers-targeted-in-ai-assisted-zero-day-attacks/), the company is warning customers about active exploitation of its internet-facing NG and MF servers ahead of a planned patch.

This isn't the usual security advisory. The vendor is making a specific claim about attacker methodology, stating that "complex AI generated multi-step attacks are currently being developed and used."

### From Patch Gap to Patch Sprint

The most concrete detail in PaperCut's warning is about the speed of weaponization. The company claims that "within 24 to 48 hours automated bots are reverse engineering and weaponizing fixes."

If this is true, it changes the math for defenders. A one-to-two-day turnaround from patch release to active exploitation collapses the window for testing and deployment. The advisory itself, published on December 24 for a patch scheduled on December 28, highlights the operational nightmare. The recommendation to take servers completely offline over a holiday weekend shows how seriously PaperCut is taking the threat.

This moves the conversation from a manageable "patch gap" to a frantic, all-hands sprint. The standard advice to "apply updates in a timely manner" seems inadequate if the exploit arrives before your team has had its first coffee on Monday morning.

### Is "AI-Assisted" a New TTP or a New Buzzword?

PaperCut’s advisory, which it says is based on reports from security intelligence groups and AI lab Anthropic, forces a question we've been asking for a while: when will AI-driven offense become a practical reality?

It's easy to be skeptical. "AI-powered" is a label that can mean anything from a genuine leap in capability to a new marketing skin on existing automation and fuzzing techniques. The advisory lacks technical details on how, exactly, AI is being used to chain vulnerabilities or reverse engineer code. We don't know if this is an LLM writing novel exploits or just faster patch-diffing scripts.

Interestingly, PaperCut also notes it's using AI to simulate attacks against its own products. This could be a genuine effort to fight fire with fire, or it could be an attempt to align its own marketing with the threat narrative.

For now, this is a vendor's description of an attack. We don't have independent confirmation or a detailed breakdown of the exploit chain. The immediate problem is an actively exploited zero-day in PaperCut. The long-term question is what evidence would actually prove that an attack was "AI-generated" in a way that meaningfully changes how we build and defend systems.
