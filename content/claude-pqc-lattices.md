---
title: "Anthropic's Claude Post-Quantum Lattice Findings and Why Encryption Isn't Broken"
date: 2026-12-01
tags: [cryptography, pqc, ai-security, quantum, cybersecurity]
---

After a weekend of wild rumors that AI had broken internet encryption, Anthropic published its actual post-quantum cryptography research on November 30, 2026. Using unreleased Claude models, researchers found a theoretical quantum algorithm that solves structured lattice math problems asymptotically faster than previous methods, alongside four papers and machine-checked Lean 4 proofs. Those lattice problems sit underneath NIST's **ML-KEM** and **ML-DSA** post-quantum standards.

The big catch is in the paper's own title, which calls the result a "galactic" algorithm. In computer science, a galactic algorithm beats older methods only once the input sizes get absurdly huge. Independent reviewers from the Cryptography Incident Review Group, along with Cloudflare and IBM, all pointed out that on real-world key sizes the attack is still way slower than existing methods and would require a massive fault-tolerant quantum computer that doesn't exist yet. Weekend rumors about RSA-2048 or online banking breaking were completely false.

Even without any immediate threat to deployed encryption, the news is still interesting for two reasons. First, an AI model helped push theoretical cryptanalysis forward and formally verified the theorems in Lean 4. Second, Anthropic noted that the result lowers long-term confidence in structured lattices, which is a good reminder to keep building crypto-agility into systems so algorithms can be swapped out if future breakthroughs actually shrink the overhead.

**References:**
* [Anthropic formal-math lattices repository (papers and Lean 4 proofs)](https://github.com/anthropics/formal-math/tree/main/lattices)
