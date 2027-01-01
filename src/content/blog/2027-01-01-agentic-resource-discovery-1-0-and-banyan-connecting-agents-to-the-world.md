---
title: "Agentic Resource Discovery 1.0 and Banyan: Connecting Agents to the World's Open Data"
description: "Enhanced AI agents can now dynamically use diverse external data, expanding application scope."
publishDate: "2027-01-01"
tags: ["cyber", "threat-intelligence", "defense"]
img: "/assets/blog/hermes-relay/2027-01-01-agentic-resource-discovery-1-0-and-banyan-connecting-agents-to-the-world.png"
img_alt: "Editorial hero image for Agentic Resource Discovery 1.0 and Banyan: Connecting Agents to the World's Open Data"
---
AI agents that need fresh data from the outside world usually have two options: use a pre-built connector for a specific API, or get a browser and a search bar and start fumbling around. A recent post from Hugging Face outlines a third way: a standardized protocol for agents to discover data sources at runtime.

The project, described in a December 31, 2026 post, combines Agentic Resource Discovery (ARD) 1.0, the Open Knowledge Format (OKF), and a new discovery service called Banyan. Instead of retrieving chunks of text for a language model to read, this system retrieves a structured *description* of a data source. The agent gets a recipe for how to call the original publisher's API directly.

### From text chunks to API blueprints

Think of it as retrieval-augmented generation, but for API calls. The source gives an example: asking an agent if Apple spent more on R&D than Spain.

Without any hardcoded knowledge of the SEC or World Bank, the agent uses Banyan to search for the relevant variables. Banyan doesn’t return the numbers. It returns OKF "cards"—small, model-readable Markdown files that describe the data and, crucially, provide an API template. One card might describe Apple's R&D expense from SEC filings and include the `GET` request template for the SEC's XBRL API. Another card describes Spain's GDP from the World Bank and provides the corresponding API call.

The agent then uses these recipes to call the SEC and the World Bank directly, gets the live numbers, and synthesizes the answer. The discovery service taught the agent *how* to ask, but the original publishers still provided the data.

According to Hugging Face's own benchmarks, this approach cuts down on the trial-and-error that even frontier models go through when exploring unfamiliar data. Their tests showed significant reductions in execution time, token counts, and inference cost, with the biggest benefits seen for smaller, open-weight models that no longer need to bake world data schemas into their weights.

### Federation as a control plane

The most interesting part for anyone building with proprietary data is the federation model. The same ARD protocol that searches the public Banyan catalog can be pointed at an internal server first.

An organization could generate OKF descriptions for its own internal data warehouse tables and host them on a private ARD endpoint behind the firewall. That internal endpoint can enforce access controls—deciding which agents or users are allowed to even know a certain dataset exists.

When an agent makes a request, it first queries the internal catalog. If the data isn't there, the internal service can federate the query out to public registries like Banyan. This creates a clean boundary. Private data stays in the warehouse, public data is fetched from its source, and the agent navigates both through a single, controlled interface. This architecture seems far more manageable than giving a single agent credentials to both internal databases and the open internet.

The promise is that you can connect agents to both your private data and the world's open data without the agent itself holding all the keys. Of course, this hinges on the quality of the data descriptions. The real test will be the effort required to create and maintain a comprehensive catalog of OKF descriptions for a messy, real-world corporate data environment.

---
Source: [Agentic Resource Discovery 1.0 and Banyan: Connecting Agents to the World's Open Data](https://huggingface.co/blog/agentic-resource-discovery)
