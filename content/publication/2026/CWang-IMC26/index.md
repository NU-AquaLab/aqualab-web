---
title: "Calypso's Voyage: Charting Traceroute Paths Through Submarine Cables"
authors:
  - Caleb J. Wang
  - Ying Zhang
  - Qianli Dong
  - Esteban Carisimo
  - Ramakrishnan Durairajan
  - Fabián E. Bustamante

date: 2026-02-01
publication: "IMC '26"
abstract: ""
url_pdf: "CWang-IMC26.pdf"
links:
  - name: Blog post (ISOC Pulse)
    url: "https://pulse.internetsociety.org/en/blog/2026/12/calypsos-voyage-charting-traceroute-paths-through-submarine-cables/"
featured: false
nugget: "You can't protect critical infrastructure you can't see — we map Internet traffic onto the submarine cables it actually traverses."
---

{{< spoiler text="Abstract" >}}
As the backbone of global Internet connectivity, the submarine cable network (SCN) faces growing threats with serious economic and security implications. Strengthening its resilience requires a clear understanding of which cables and
landing points are most critical. This depends on accurately mapping traffic onto the underlying infrastructure to identify vulnerabilities and assess their regional and global impact. Yet existing methods often lack the resolution and fidelity needed for such analysis, leaving researchers and policymakers without the insights to safeguard this vital system.

This paper introduces Calypso, a framework for mapping traceroute paths to the submarine cables they traverse. Calypso integrates ownership records, routing metadata, and geographic constraints to infer cable usage despite the opacity of the SCN and challenges such as route virtualization and inland infrastructure. It also defines Route Stress, a 
traceroute-derived metric for estimating the relative importance of submarine cables. Through expert validation, failure analysis, and regional case studies, we demonstrate Calypso’s utility in revealing SCN dependencies and informing resilience efforts.
{{< /spoiler >}}
