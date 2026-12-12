---
title: "Beyond patching: Protecting your business against AI-enabled attacks like ARTEX"
description: "AI-driven attacks are here, demanding proactive, adaptive defenses beyond traditional patching."
publishDate: "2026-12-12"
tags: ["cyber", "threat-intelligence", "defense"]
img: "/assets/blog/hermes-relay/2026-12-12-beyond-patching-protecting-your-business-against-ai-enabled-attacks-like.png"
img_alt: "Editorial hero image for Beyond patching: Protecting your business against AI-enabled attacks like ARTEX"
---
Microsoft is tracking active exploitation of critical vulnerabilities in ASP.NET and IIS, but the real story is how attackers are doing it. According to a December 2026 post on their security blog, attackers are using an open-source "agentic offensive framework" called ARTEX to automate attacks from initial compromise to privileged access.

This isn't just about faster scanning. It's about collapsing the timeline for a defender to respond.

### From Exploit to Persistence in Hours

The techniques ARTEX uses are familiar. The speed is not. In one campaign Microsoft observed, attackers went from initial targeting to highly privileged cloud access in less than three hours.

An agentic framework like ARTEX automates the attack chain, letting an AI agent plan, adapt, and act with limited human intervention. It can probe thousands of systems, retry failed steps, and pivot to the next objective before a human analyst has even triaged the first alert.

This speed changes the defender's calculus. When the time between an exploit and credential theft is measured in hours, not days, the window to simply detect and block an initial intrusion closes fast. The primary goal of these automated attacks appears to be grabbing credentials, application secrets, and machine keys for persistent access.

### Patching Is Just the First Step

Because the attackers’ goal is persistence, simply applying the security updates for the ASP.NET and IIS vulnerabilities isn't enough. Microsoft’s post warns that if attackers obtain security keys, they can retain access even after the underlying vulnerability is fixed.

This means response can't stop at the patch. Teams have to assume compromise, investigate affected servers for signs of persistence, and rotate any potentially stolen machine keys and application secrets. An incident that starts with a web server vulnerability quickly becomes an identity and secrets management problem.

### Microsoft's Pitch: Fight Agents with Agents

Naturally, Microsoft positions its own tools as the solution. The blog post introduces Microsoft Perception, which it describes as an "agentic security" platform that uses its own specialized AI agents to help defenders. The pitch is that you can use their agents to run playbooks that assess exposure to threats like ARTEX, prioritize remediation, and accelerate investigations.

It's a compelling narrative: use your agents to fight their agents. This is, of course, a product pitch. But it points to a future where the speed and scale of automated defense will be necessary to keep pace with automated attacks.

The immediate takeaway isn't that you need to buy an AI security product today. It's that the speed of these attacks forces a hard look at your own response automation. If an offensive agent can find a vulnerability and steal keys in three hours, how long does your process take to not only patch the hole but also rotate every related secret?

---

Source: [Beyond patching: Protecting your business against AI-enabled attacks like ARTEX](https://www.microsoft.com/en-us/security/blog/2026/12/11/beyond-patching-protecting-your-business-against-ai-enabled-attacks-like-artex/)
