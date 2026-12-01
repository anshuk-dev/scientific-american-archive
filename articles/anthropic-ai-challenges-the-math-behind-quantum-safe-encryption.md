---
title: "Anthropic AI challenges the math behind quantum-safe encryption"
subtitle: "After days of speculation about AI breaking encryption, Anthropic has revealed a breakthrough—albeit one whose implications are more theoretical than practical"
author: "Peter Hall"
date: "2026-11-30"
category: "Artificial Intelligence"
read_time: "5 min read"
hero_image: "https://static.scientificamerican.com/dam/asset/1c14b443-daf4-4530-836c-575145a3a168/ladder-climbs-over-maze-new-cryptography-attack.jpg?m=1796079990.934&w=1200"
source_url: "https://www.scientificamerican.com/article/anthropic-ai-challenges-the-math-behind-quantum-safe-encryption/"
slug: "anthropic-ai-challenges-the-math-behind-quantum-safe-encryption"
---

# Anthropic AI challenges the math behind quantum-safe encryption

*After days of speculation about AI breaking encryption, Anthropic has revealed a breakthrough—albeit one whose implications are more theoretical than practical*

**By Peter Hall** | Edited by Eric Sullivan &bull; **2026-11-30** &bull; 5 min read

![Anthropic AI challenges the math behind quantum-safe encryption](https://static.scientificamerican.com/dam/asset/1c14b443-daf4-4530-836c-575145a3a168/ladder-climbs-over-maze-new-cryptography-attack.jpg?m=1796079990.934&w=1200)

---

AI has found a crack in our defenses against quantum computers


![Using AI, researchers found a new way over the defenses built up against quantum computers—at least, in theory. Cagkan Sayin/Shutterstock](https://static.scientificamerican.com/dam/asset/1c14b443-daf4-4530-836c-575145a3a168/ladder-climbs-over-maze-new-cryptography-attack.jpg?m=1796079990.934&amp;w=600)
*Using AI, researchers found a new way over the defenses built up against quantum computers—at least, in theory. Cagkan Sayin/Shutterstock*


Join Our Community of Science Lovers!

Two weeks ago a group of cryptographers met at the Massachusetts Institute of Technology at a workshop entitled “Lattice Frontier,” where they discussed what artificial intelligence models could mean for the study of lattice-based cryptography. Today a separate group—including many of the workshop’s speakers—announced that an AI model had found a crack in that frontier, challenging some of the mathematical assumptions behind our best defenses against quantum computers.

According to a new result from the AI company Anthropic, detailed by the group of cryptographers, researchers have found an algorithm that solves a 14-year-old problem that underpins encryption schemes that are designed to withstand powerful quantum computers. Even the National Institute of Standards and Technology was pushing to develop and eventually deploy such cryptography.

The problem concerns lattices, high-dimensional grids of points that cryptographers hope even quantum computers can’t easily untangle. As confirmed by the group of cryptographers—whose members come from a range of institutions, including the Massachusetts Institute of Technology and the University of Washington—Anthropic found that this hope may be misplaced in some circumstances because a type of lattice problem called module learning with errors can be solved faster than expected.

The original learning with errors (LWE) problem was first posed in 2005 as a way to hide a secret among the titular errors. Cryptographers believe recovering it is hard even with the computational power of quantum computers. Encryption schemes can be built around this difficulty, or “hardness.” The variant Anthropic claims to have found a faster way to solve emerged in 2012 as a more practical alternative, though schemes based on it are not yet as widespread as mainstream approaches such as elliptic curve cryptography.

To solve the problem, Anthropic produced an algorithm that could reverse engineer the secret. It could only be run on a quantum computer, though this caveat isn’t much solace, given that resistance to such machines is the main selling point of the problem in the first place.

There’s a catch. The algorithm is what computer scientists call “galactic,” meaning that while it is faster in theory, at the problem sizes used in cryptography, it would still be much slower than simply guessing the secret by brute force. In other words, Anthropic broke a mathematical assumption underlying the cryptography without necessarily compromising the security of the schemes built on it. Whether the algorithm could be made efficient enough to mount a practical attack remains unclear.

The group of 21 researchers, called the Cryptography Incident Review Group, or CIRG, went viral when Steve Weis, an Anthropic employee, posted a link to its website on X on Sunday, only to clarify its independence from the company later that day. This fueled rumors that had already been circulating about major cryptographic breakthroughs, with theories of what had been achieved ranging from progress toward rendering virtually all encryption vulnerable to the ability to break specific cryptosystems in widespread use.

This also isn’t the first time Anthropic has found weaknesses in quantum-resistant cryptography. In July a preview of the company’s Claude Mythos model helped researchers uncover an attack against HAWK, a digital signature scheme that NIST had also considered promising. Its developers consequently withdrew the scheme from consideration, a move that researchers developing cryptography based on module LWE may have to think about.

There’s a saying among cryptographers, invoked by one CIRG member in 2025: “cryptographers seldom sleep well.” Quantum computers have long been a source of anxiety in the field because of their promised computational power. Now, though, AI models and the models’ surprising knack for upending what researchers thought they knew may be testing those defenses before quantum computers can.

Editor’s Note (11/30/26): This is a developing story and will be updated.

---
### About the Author(s)
*Peter Hall is an artificial intelligence and technology reporter and is currently working as an editorial fellow at Scientific American, a role supported by the Tarbell Center for AI Journalism. His writing has appeared in MIT Technology Review, Science, Quanta Magazine, and more. He holds a Ph.D. in computer science from New York University.*

*Subscriptions keep this engine running so we can continue to deliver thoughtful, rigorous and independent science journalism to you. In an era of viral misinformation, this work is crucial. If you value what we do, I hope you’ll consider joining us as a subscriber*
