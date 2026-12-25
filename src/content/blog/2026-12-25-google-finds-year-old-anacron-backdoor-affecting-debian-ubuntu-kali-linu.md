---
title: "Google finds year-old Anacron backdoor affecting Debian, Ubuntu, Kali Linux"
description: "Critical Linux privilege escalation demands immediate patching and system audits."
publishDate: "2026-12-25"
tags: ["cyber", "threat-intelligence", "defense"]
img: "/assets/blog/hermes-relay/2026-12-25-google-finds-year-old-anacron-backdoor-affecting-debian-ubuntu-kali-linu.png"
img_alt: "Editorial hero image for Google finds year-old Anacron backdoor affecting Debian, Ubuntu, Kali Linux"
---
The discovery of a year-old backdoor in Debian's `anacron` package is another reminder that the most effective supply chain attacks often masquerade as helpful contributions. According to a report from a Google security researcher, a backdoor allowing root privilege escalation was hiding in plain sight, added under the guise of a feature improvement.

### A Backdoor Disguised as a Feature

The malicious code wasn't a clumsy injection. It was introduced in a December 2025 commit by a contributor, "Henri P," who had conveniently filed the bug report the commit claimed to fix. The commit message sounds perfectly reasonable: "Adds option to generate hash of job scripts for anacron to check before running jobs. Updates logging options for more helpful error messages and easier debugging."

This is the core of the deception. The commit added a legitimate-sounding security feature—hash verification for jobs—while simultaneously weaving in the backdoor's components. The malicious logic was spread across functions for parsing configuration, verifying hashes, and even sending email notifications, making a casual code review unlikely to spot the full picture.

The trigger mechanism is equally subtle. According to the analysis, the backdoor looks for a specific 4KB file in the `/tmp` directory. If found, it decodes a Base64 string hidden inside a static error message to get a SHA256 hash. If the trigger file's hash matches, the code uses `anacron`'s email notification function to execute the file's contents with root privileges. An attacker with low-level access could simply drop the right file in `/tmp` to gain full control.

### The Downstream Ripple Effect

While Debian's current stable release (Trixie) was not affected, the backdoored code did make it into the unstable, testing, and experimental branches. More importantly, it was incorporated into the stable release of Ubuntu 26.10 and also shipped with Kali Linux before a patch was issued.

Google's team privately disclosed the findings to Debian on December 23, 2026, and a fix was released the next day, reverting the malicious commit. The report notes that it's unclear if the backdoor was ever exploited in the wild.

This incident is less about a widespread, immediate fire and more about the nature of sophisticated, patient supply chain compromises. The attacker didn't just find a bug; they created a plausible reason to submit new, complex code that would be difficult to fully vet. The code wasn't just "buggy"—it was intentionally malicious but disguised as a feature.

This leaves a difficult question for any team that relies on open-source packages: your code scanners can find known vulnerabilities, but can your review process detect malicious intent when it's wrapped in the language of a helpful feature request?

---

Source: [Google finds year-old Anacron backdoor affecting Debian, Ubuntu, Kali Linux](https://www.bleepingcomputer.com/news/security/google-finds-year-old-anacron-backdoor-affecting-debian-ubuntu-kali-linux/)
