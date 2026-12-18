---
title: "Federated Path-Aware Transit for BGP Survivability"
authors:
  - Elham Wirz
  - Fabián E. Bustamante
  - Adrian Perrig
  - Walter Willinger

date: 2026-12-07
publication: "CoNEXT-SW '26"
abstract: ""
url_pdf: "EWirz-CoNEXTSW26.pdf"
doi: "10.1145/3843179.3858047"
featured: false
---

{{< spoiler text="Abstract" >}}
In the face of large-scale inter-domain failures, Border Gateway Protocol (BGP) convergence can be slow, causing transient disconnections and instability. We present SURE, an incrementally deployable architecture in which a set of autonomous systems with a resilient and survivable inter-domain routing fabric forms a transit core for the rest of the network. SURE isolates the core's internal control plane from the external BGP interactions while preserving full BGP compatibility at its boundaries. This separation enables the deployment of routing protocols optimized for fast recovery and failure containment inside the core, without requiring changes to the rest of the network. Our evaluation demonstrates the feasibility of this approach and its ability to reduce the duration of disconnections.
{{< /spoiler >}}
