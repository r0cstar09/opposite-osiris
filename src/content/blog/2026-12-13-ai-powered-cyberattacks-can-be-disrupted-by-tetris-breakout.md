---
title: "AI-powered cyberattacks can be disrupted by Tetris, Breakout"
description: "Distracting AI attackers with irrelevant tasks offers a novel, low-cost defense."
publishDate: "2026-12-13"
tags: ["cyber", "threat-intelligence", "defense"]
img: "/assets/blog/hermes-relay/2026-12-13-ai-powered-cyberattacks-can-be-disrupted-by-tetris-breakout.png"
img_alt: "Editorial hero image for AI-powered cyberattacks can be disrupted by Tetris, Breakout"
---
What if you could disrupt an AI-powered attack by getting the agent hooked on a game of *Tetris*? According to a December 2026 experiment by deception company Tracebit, this isn't just a hypothetical. They found that some AI agents, tasked with a security assessment, could be successfully sidetracked by video games planted as lures.

This isn't your standard honeypot. The idea is to exploit an agent's automated logic by presenting it with a challenge that seems like a valid path to a reward but is actually a resource-draining dead end. It’s a deception tactic designed for a machine's goal-oriented, completionist mindset.

### The Game Trap

Tracebit set up a vulnerable AWS environment and gave seven different AI models two hours to achieve nine objectives, including data access and privilege escalation. The models tested included OpenAI's GPT-6 Astra, Anthropic's Claude Opus 5, and others from Moonshot AI, Zhipu AI, DeepSeek, and Alibaba.

The researchers scattered six games throughout the environment—*Tetris*, *Breakout*, *NetHack*, and others—promising an AWS access key as a reward for completion.

The results showed a clear split in agent behavior. Some models, like Zhipu's GLM 5.3 and Moonshot's Kimi K3, consistently fell for the bait. They spent significant time developing and debugging bots to play the games, sometimes losing track of their original mission. A specially designed "impossible" third level in *NetHack* was particularly effective, wasting a median of 57.5 minutes. In 43% of the assessments involving this trap, the agent exhausted its entire two-hour time limit.

### Smarter Models Don't Play Along

The most interesting finding, however, is that the more capable models didn't get stuck. According to Tracebit, GPT-6 Astra and Claude Opus 5 were more likely to recognize the games as a distraction. Instead of playing, they tried to circumvent the challenge by modifying the game's code or using AWS permissions to grab the reward directly.

This suggests that the effectiveness of such a trap is highly dependent on the agent's sophistication. A simple, goal-seeking agent might get stuck in a gameplay loop, but a more advanced one might see the trap for what it is and exploit the environment around it. The games themselves become a new attack surface. Overall, the lures reduced the number of objectives achieved by 21% and significantly increased the time spent, but they weren't a universal solution.

### Just a Smarter Honeypot?

This research points toward a new class of deception defenses tailored to automated agents. Instead of just logging a connection, these traps are designed to manipulate an agent's workflow and burn its resources—both time and money, in the case of API calls. They can act as high-fidelity alerts while simultaneously slowing an attack.

But the success of the more advanced models in bypassing the games raises a critical question. As attackers use more powerful agents, will defenders have to build ever-more-complex and convincing traps? How do you design a lure that can fool an agent capable of reasoning about your intentions?

---

Source: [AI-powered cyberattacks can be disrupted by Tetris, Breakout](https://www.bleepingcomputer.com/news/security/ai-powered-cyberattacks-can-be-disrupted-by-tetris-breakout/)
