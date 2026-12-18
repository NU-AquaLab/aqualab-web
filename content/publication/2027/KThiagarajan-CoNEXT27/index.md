---
title: "PTRs Are Not Just Strings — Scalable Infrastructure Geolocation at Internet Scale"
authors:
  - Kedar Thiagarajan
  - Esteban Carisimo
  - Fabián E. Bustamante
  - Oliver Gasser

date: 2027-03-01
publishDate: 2026-12-17
publication: "CoNEXT '27 (Proceedings of the ACM on Networking, March 2027)"
abstract: ""
url_project: "/project/thealeph/"
featured: false
---

{{< spoiler text="Abstract" >}}
Geolocating Internet infrastructure at city granularity remains challenging at Internet scale. Active probing is sparse and rate-limited, while commercial databases and delay-based trilateration frequently misplace routers or fall back to coarse defaults. DNS PTR records embed rich geographic cues, but their operator-specific and non-standardized structure has limited their use at scale. We present ℶ, a system for Internet-scale infrastructure geolocation that treats PTR hostnames as structured, operator-local signals rather than independent strings. ℶ partitions PTR corpora by administrative context, induces class-specific extractors from bounded evidence, and maps compact geo-hints using retrieval-augmented inference. Applied to 1.58 billion PTR records across 14,616 IPv4 and 4,738 IPv6 ASes, ℶ assigns city-level PTR-derived labels to 228 million IP addresses in 50,000+ cities, representing 42.9% of IPs with extracted geo-hints. Operator and public-documentation validation support the semantic correctness of reviewed hint mappings, while RTT-derived geometry is reported separately as a coarse physical-plausibility check: among the 2.3M city-level IPs with polygon area less than 2,500 km², 91.1% (IPv4) and 84.0% (IPv6) are RTT-consistent. A four-year longitudinal analysis shows that while IP-level PTR mappings churn rapidly, underlying naming conventions remain stable, enabling low-maintenance geolocation at global scale.
{{< /spoiler >}}
