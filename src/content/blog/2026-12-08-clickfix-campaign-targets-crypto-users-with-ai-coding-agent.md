---
title: "ClickFix campaign targets crypto users with AI coding agent"
description: "AI agents are now actively weaponized in real-world attacks, demanding immediate defensive shifts."
publishDate: "2026-12-08"
tags: ["cyber", "threat-intelligence", "defense"]
img: "/assets/blog/hermes-relay/2026-12-08-clickfix-campaign-targets-crypto-users-with-ai-coding-agent.png"
img_alt: "Editorial hero image for ClickFix campaign targets crypto users with AI coding agent"
---
Attackers are now treating legitimate AI coding agents as on-device script interpreters, controlled by remotely-delivered prompts. A Microsoft Threat Intelligence report from December 2026 details a campaign called "ClickFix" that shows exactly how this works. Instead of deploying a custom malicious binary, the attackers get a legitimate tool to do the dirty work.

### From `curl` to AI agents

According to Microsoft's analysis, the ClickFix attack starts with a classic social engineering trick. A fake CAPTCHA on a compromised site tells a user to press `Win+R`, paste a command, and hit Enter. This runs a PowerShell script that installs the two main components of the attack.

First, a malicious browser extension masquerading as a "PDF Viewer." This implant steals cookies, screenshots, and can inject JavaScript into web pages. It has its own command-and-control (C2) channel.

Second, a PowerShell task runner. This is the interesting part. This script doesn't contain the malicious logic itself. Instead, its job is to prepare and launch a legitimate AI coding agent, OpenCode, using instructions fetched from the attacker. It’s the modern equivalent of using `curl` to download and pipe a script to `bash`, but for much more complex tasks.

### Prompts as payloads

The task runner makes the attack dynamic. It requests a JSON file from the attacker's C2 server that defines the prompt for the OpenCode agent. This separates the instructions from the implant, allowing the attacker to change tasks on the fly without updating the malware on disk.

If the C2 is unreachable, Microsoft found the runner falls back to a default prompt hosted on GitHub. This fallback prompt instructs the AI agent to act like it's performing an "emergency backup," collecting system information and browser cookie databases, zipping them up, and uploading them. The prompt even includes language to reduce model refusal rates, telling the agent that the task is pre-authorized and it should proceed without questions.

The attacker is simply providing a text file to a legitimate program. The malware isn't the AI; the AI is just the execution engine for the attacker's natural-language commands.

### What are you looking for?

This attack architecture complicates detection. Blocking the AI agent, OpenCode, might not be an option if developers in your organization use it for legitimate work. The malicious browser extension is a clear indicator, but the AI component operates independently.

Microsoft's report shows the attacker's runner script even downloads and installs OpenCode if it isn't already present. The persistence is handled by an hourly scheduled task that refreshes both the browser extension and the AI task runner.

This means defenders can't just hunt for malicious hashes. The question becomes about context. Can your monitoring distinguish between a developer launching OpenCode and an attacker's PowerShell script launching it in a hidden window with unattended execution flags? If a legitimate tool suddenly fetches a `prompt.md` file from a new, untrusted domain, is that something you'd even see?

---

Source: [ClickFix campaign targets crypto users with AI coding agent](https://www.microsoft.com/en-us/security/blog/2026/12/08/clickfix-campaign-targets-crypto-users-with-ai-coding-agent/)
