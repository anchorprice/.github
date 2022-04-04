[EN](./README.md)  |  [PT](./README.pt.md)

[![License](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](LICENSE)
[![Maintenance](https://img.shields.io/badge/Maintained%3F-yes-green.svg)](https://github.com/AnchorPrice)

# AnchorPrice

**Research Laboratory for Price Intelligence & Dimensional Consumer Analysis**

**AnchorPrice** investigates the engineering of automated systems for price analysis — enabling the collection, normalization, and dimensional comparison of product prices from public and retail data (labels, packaging, catalogs, e-commerce APIs).

This is independent research focused on:
- 📊 **Price Intelligence (PRICEINT)**: Systematic analysis of how prices are presented, perceived, and distorted in consumer contexts.
- 🏢 **Price data extraction**: Collection and normalization of prices, quantities, units, and packaging from heterogeneous sources.
- 🔗 **Dimensional correlation**: Conversion of prices to fundamental units (price per ml, per g, per unit) to enable real comparison between products.
- 🛡️ **Reproducible intelligence**: Protocols ensuring transparency, verifiability, and methodological rigor.
- ⚙️ **Resilient pipelines**: Systems designed for long-term monitoring despite format changes, rate limits, or anti-scraping measures.

The output is twofold: functional open-source tools for price intelligence and the scientific insights derived from building them.

> *"The real price only appears when the unit is revealed."*

## :microscope: Research Questions

Current investigations explore:

- How to design unified abstractions for price data extraction across heterogeneous sources (REST APIs, HTML scrapers, structured feeds, PDF catalogs, physical labels)?
- How does marketing exploit human numerical perception (peculiar quantities such as 742 ml, 246 ml, anchored prices, fractional formats) to hinder real price comparison?
- What is the true cost (accuracy, timeliness, bias detection, maintenance) of automated price intelligence pipelines?
- How to reliably convert prices to fundamental units (dimensional rule of three), including compound units, densities, and non-standard packaging?
- Which price signals indicate market trends (shelf inflation, shrinkflation, promotional anchors, cost pressure)?
- Can price intelligence systems survive source failures (format changes, access restrictions, takedowns) through graceful degradation and fallback mechanisms?
- How do regional markets differ in price data availability and structure, and what adaptations do cross-economy comparisons require?

Detailed research threads are documented in each repository's `RESEARCH.md`.

## :bulb: Projects

**Status and roadmaps** are maintained in the [**AnchorPrice GitHub Projects**](https://github.com/orgs/AnchorPrice/projects).

Each repository is the **single source of truth** for its tool:
- 📋 Core documentation and intelligence protocols
- 🔍 Source coverage matrix (badges for retailers, regions, data types)
- 🗂️ Issues and research discussions
- 🌐 Multi-language documentation (`README.pt.md`, `README.es.md`, etc.)

## :handshake: Collaboration

This research benefits from engagement with economists, consumer analysts, data scientists, consumer advocacy researchers, and open data advocates.

| Resource | Purpose |
|----------|---------|
| [**Organization CONTRIBUTING.md**](CONTRIBUTING.md) | General guidelines for engaging with AnchorPrice |
| **Repository CONTRIBUTING.md** | Tool-specific collaboration workflows |
| **Issues with `research` tag** | Discussions around price intelligence methodologies |
| **Issues with `good first issue` tag** | Entry points for new contributors |

:globe_with_meridians: **Multi-language**: Key documentation is available in Portuguese, Spanish, and English — look for `.pt.md`, `.es.md` files alongside English versions.

## :link: Related Research Initiatives

These organizations explore complementary aspects of software engineering and intelligence gathering:

| Organization | Focus |
|--------------|-------|
| [**ValueScan**](https://github.com/ValueScan) | Data acquisition via scanner, mobile camera, and sensors — the physical capture layer that feeds dimensional price analysis. |
| [**EconObs**](https://github.com/EconObs) | Financial Intelligence & Economic Observation — macro-financial indicators and cross-source correlation. |

Together, they form a broader investigation into resilient, cross-domain intelligence systems spanning **prices and consumption**, **labor markets**, **financial systems**, and **infrastructure automation**.

## :pushpin: Pace & Context

Independent research, conducted alongside professional work. Updates are pragmatic, not performative. Contributions aligned with the research questions are welcome.

## :balance_scale: License

Code: Apache 2.0
Documentation: CC BY 4.0

<br />

---

<div align="center">
  <a href="https://github.com/AnchorPrice"><img alt="Static Badge" src="https://img.shields.io/badge/-GitHub?style=social&logo=github&logoSize=auto&label=AnchorPrice&link=https%3A%2F%2Fgithub.com%2FAnchorPrice"></a>
  <a href="https://gitlab.com/AnchorPrice"><img alt="Static Badge" src="https://img.shields.io/badge/-GitLab?style=social&logo=gitlab&logoSize=auto&label=AnchorPrice&link=https%3A%2F%2Fgitlab.com%2FAnchorPrice"></a>
</div>
