---
title: "Beyond a Single Resolver: Onoma and the Case for Adaptive DNS Composition"
authors:
  - Rashna Kumar
  - Ying Zhang
  - Fabián E. Bustamante

date: 2027-01-01
publishDate: 2026-12-07
publication: "NINeS '27"
abstract: ""
featured: false
nugget: "No single DNS resolver is best for every user, network, and destination; composing several adaptively limits what any one provider learns while recovering the performance benefits of third-party DNS."
---

{{< spoiler text="Abstract" >}}
DNS clients are built around a simple abstraction: choose one recursive resolver and use it for every query. We argue that this abstraction is fundamentally limiting. No single resolver is best for every user, network, and destination, yet committing to one provider determines a user's privacy, performance, resilience, and failure dependencies. Instead, we argue that DNS resolution should be treated as an adaptive resolver composition problem.

We explore this idea through Onoma, an end-system realization of adaptive resolver composition. Rather than selecting a single DNS service, Onoma coordinates multiple resolvers and adapts their use to the user's network and operating conditions, limiting the information exposed to any individual provider while recovering the performance benefits of third-party DNS.

We implement Onoma and evaluate it across multiple geographic locations, DNS services, content providers, and CDNs. Our results show that the best resolver depends on where users are and how they connect, and that lower DNS latency does not necessarily translate into better Web performance. Across our evaluation, Onoma substantially reduces user re-identifiability, improves mean DNS resolution time by 38.8%, and reduces time-to-first-byte by up to 10%. These results demonstrate that adaptive resolver composition is both practical and effective, suggesting a more appropriate abstraction for DNS clients than static provider selection.
{{< /spoiler >}}
