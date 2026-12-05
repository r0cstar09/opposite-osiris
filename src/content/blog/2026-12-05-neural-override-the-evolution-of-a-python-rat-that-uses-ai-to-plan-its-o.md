---
title: "Neural Override: The Evolution of a Python RAT That Uses AI to Plan Its Own Attacks and Target SCADA Systems"
description: "AI-powered malware now targets critical systems, signaling urgent defense evolution."
publishDate: "2026-12-05"
tags: ["cyber", "threat-intelligence", "defense"]
img: "/assets/blog/hermes-relay/2026-12-05-neural-override-the-evolution-of-a-python-rat-that-uses-ai-to-plan-its-o.png"
img_alt: "Editorial hero image for Neural Override: The Evolution of a Python RAT That Uses AI to Plan Its Own Attacks and Target SCADA Systems"
---
A recent report from Palo Alto Networks' Unit 42 details a Python RAT that uses an LLM to plan its own attacks. The malware, dubbed "Neural Override," is a fascinating mix of functional tooling and AI-generated bloat. While the idea of an AI-driven RAT targeting industrial systems is serious, the more immediate story here is about how the malware was built and where it falls short.

### An Autopilot Loop Driven by an LLM

According to Unit 42's analysis of the source code, the core of Neural Override's "intelligence" is a function called `autopilot_loop()`. Every five minutes, this loop gathers system information—hostname, OS, running processes—and sends it to the OpenRouter API, which provides access to a wide range of LLMs.

The prompt, written in Ukrainian, asks the model to choose from a list of available commands and "propose an optimal action plan for maximum damage/control." The malware then parses the model's JSON response and executes the plan. The command-and-control (C2) channel is a simple Telegram bot. This isn't a sentient Skynet; it's a script outsourcing its `if/then` logic to a public API.

### AI as a Clumsy Co-Developer

The development history is where things get interesting. Unit 42 tracked five builds over a month. After starting as a basic 8-command Telegram bot, it jumped from 19 to 61 capabilities in less than 24 hours. The researchers suggest this leap was likely the result of using an LLM to generate code.

The evidence is in the source. The code contains duplicate `import` statements, a common artifact of generated Python. More tellingly, it includes a function named `evolve_bot()` that sends the RAT's own source code to an LLM with a prompt to "improve this code, add new functions, fix bugs."

This approach seems to have created more noise than capability. Roughly two-thirds of the v9 codebase consists of stub functions with aspirational names like `quantum_c2()` and `drone_hack()` that do nothing but send a status message. Others, like `polymorph_virus()`, simply ask the LLM to write a polymorphic virus on the fly. Four days after the big jump in features, the operator rolled the malware back to an earlier, simpler version, suggesting the AI-expanded build was too unstable.

### Separating Functional Code from Generated Hype

Despite the bloat, some parts of Neural Override are perfectly functional. Unit 42 reports that its ransomware, persistence, credential theft, and Windows Defender evasion routines would all work as intended on a target machine.

The most alarming feature—the ability to attack SCADA systems—is still just an intention. The code includes a function to call an external module named `scada_commander.py`, but that module has not been found. The framework is there, but the actual protocol-level code to interact with industrial controls is missing.

For defenders, the key takeaway is a new and specific detection pattern. Outbound connections from a single host to both `api.telegram[.]org` and `openrouter[.]ai`, especially from a Python process, are a strong signal of this type of threat. This is a far more concrete indicator than trying to hunt for "malicious AI." The question isn't whether malware authors will use AI, but whether it will make their tools more effective or just faster to build and easier to break.

---
Source: [Neural Override: The Evolution of a Python RAT That Uses AI to Plan Its Own Attacks and Target SCADA Systems](https://unit42.paloaltonetworks.com/neural-override-ai-telegram-rat/)
