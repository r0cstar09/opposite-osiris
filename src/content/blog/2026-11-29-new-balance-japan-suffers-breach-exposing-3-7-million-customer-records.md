---
title: "New Balance Japan suffers breach exposing 3.7 million customer records"
description: "Third-party breaches carry significant regulatory compliance and financial risks."
publishDate: "2026-11-29"
tags: ["cyber", "threat-intelligence", "defense"]
img: "/assets/blog/hermes-relay/2026-11-29-new-balance-japan-suffers-breach-exposing-3-7-million-customer-records.png"
img_alt: "Editorial hero image for New Balance Japan suffers breach exposing 3.7 million customer records"
---
When a marketing analytics platform gets breached, the blast radius can be enormous. A recent incident at New Balance Japan is a case in point, but the story isn't about a single retailer. It's about the data aggregation risks we accept when we plug in third-party marketing tools.

According to a report from *BleepingComputer*, New Balance Japan disclosed a breach affecting 3.74 million customer records from its online store. The source wasn't an attack on New Balance's own infrastructure, but a compromise at KARTE, a customer analytics and marketing platform from the Japanese software company PLAID.

This wasn't an isolated event. The KARTE breach impacted a total of 570 companies, making the New Balance incident one piece of a much larger supply chain failure. Other victims reported by PLAID include ZOZO, with over 29 million user records exposed, and DHC, with 19 million.

### What data does a marketing tool really need?

The key detail for any builder or defender is the type of data involved. The breach at New Balance Japan did *not* expose full names, phone numbers, or credit card information. It did, however, expose customer numbers, gender, dates of birth, and purchased product names.

This is the kind of data that fuels personalization engines and marketing campaigns. It's also a valuable dataset for attackers. This incident forces a practical question: why are we sending raw PII to third-party marketing platforms in the first place? The convenience of shipping the whole customer record to an analytics service comes with the risk of creating a centralized target. A more resilient architecture might involve sending tokenized identifiers or only the specific, non-sensitive data points a tool needs to function.

### A note on "undecryptable" hashes

The report also mentions that 120,000 hashed email addresses were exposed. New Balance stated that these hashes "cannot be decrypted." This is a vendor assurance that should always be met with skepticism.

Without knowing the specific hashing algorithm and whether salts were used, a claim of being "undecryptable" is just marketing language. A fast, unsalted hash like MD5 is trivial to crack for a large portion of the dataset. A modern, slow algorithm like bcrypt is a different story. As practitioners, we can't assess the actual risk to those email addresses without knowing the implementation details.

The lesson here isn't to stop using third-party analytics. It's to treat the data you send them with the same scrutiny you apply to your own production database. Before you integrate the next marketing SDK, what's the absolute minimum dataset it needs to function? Answering that question might prevent your company from becoming the next name on a list of 570 others.

---

Source: [New Balance Japan suffers breach exposing 3.7 million customer records](https://www.bleepingcomputer.com/news/security/new-balance-japan-suffers-breach-exposing-37-million-customer-records/)
