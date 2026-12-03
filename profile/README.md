<p align="center">
  <a href="https://liscere.com/"><img src="https://raw.githubusercontent.com/LiscereSecurity/.github/main/profile/banner.png" alt="Liscere, industrial cybersecurity" width="100%"></a>
</p>

<p align="center">
  <b>Authorised is not always appropriate.</b><br>
  Industrial cybersecurity company based in Poland, working globally.
</p>

<p align="center">
  <a href="https://liscere.com/">Website</a> ·
  <a href="https://liscere.com/services.html">Services</a> ·
  <a href="https://liscere.com/research.html">Research</a> ·
  <a href="https://liscere.com/faq.html">FAQ</a> ·
  <a href="https://www.linkedin.com/company/liscere">LinkedIn</a> ·
  <a href="https://liscere.com/pl/">Polski</a>
</p>

<br>

## About Liscere

Liscere protects the systems that run physical processes: the controllers, operator stations and networks behind water treatment, energy, manufacturing and transport. We assess and secure OT environments, build automation that is secure from the first line of code, and publish the research behind our work, with the evidence attached.

We work with plant operators, utilities, machine builders, integrators and the suppliers that serve them, in Europe and beyond.

## Why OT security matters to us

In IT the asset is information, and the worst case is data stolen or encrypted. In OT the asset is a physical process, and the worst case is a pump, a breaker or a furnace driven into a state that damages equipment, stops production or hurts people.

These systems were built for reliability, not for adversaries. Many controllers speak decades-old protocols with little or no authentication, and they cannot simply be patched, rebooted or taken offline. Availability and safety come first, so security has to work around the process, never against it.

The record shows what is at stake:

- **Ukraine, December 2015.** Attackers took control of operator workstations at three distribution companies and opened breakers from them. Around 225,000 customers lost power.
- **Saudi Arabia, 2017.** The TRITON malware targeted the safety instrumented system of a petrochemical plant: the system meant to bring the plant to a safe state when everything else fails.
- **Pennsylvania, November 2023.** A water authority's booster station controller, reachable from the internet with a default password, was taken over and defaced.
- **Poland, 2025 and 2026.** Water treatment stations were targeted, and in some cases the attackers could change device parameters. Our [guide to recommendation 2026-67-8](https://liscere.com/research/gd-2026-10/) covers what followed.

The attacks differ in skill, but they share a pattern: a way in from outside, then commands the plant accepted as valid.

## What we do

### Industrial and OT security

| Service | What it covers |
| --- | --- |
| [OT and ICS security assessment](https://liscere.com/services/ot-security-assessment.html) | Controllers, operator stations, remote access and networks reviewed against IEC 62443, with penetration testing on agreed systems. |
| [Remote access review](https://liscere.com/services/remote-access-review.html) | Every way into the control system from outside: integrator VPNs, cellular routers, cloud panels and the accounts behind them. |
| [OT visibility and monitoring](https://liscere.com/services/ot-visibility-monitoring.html) | A complete OT asset inventory and a map of what talks to what on the control network. |
| [NIS2 readiness](https://liscere.com/services/nis2-ksc-compliance.html) | What NIS2 and the national law require, what is missing, and the evidence auditors will ask for, with the OT side covered. |
| [CRA readiness](https://liscere.com/services/cra-readiness.html) | Whether the Cyber Resilience Act reaches your products, their Annex III category, and the gap against Annex I. |
| [Machinery Regulation 1.1.9](https://liscere.com/services/machinery-regulation-1-1-9.html) | Protection against corruption for machines placed on the EU market from 20 January 2027, written into the technical file. |
| [Incident response for OT](https://liscere.com/services/ot-incident-response.html) | A plan that fits the plant: who decides to stop a line, how to isolate without losing view, how to report on time. |

### Automation engineering

| Service | What it covers |
| --- | --- |
| [Automation projects](https://liscere.com/services/automation-projects.html) | PLC and HMI software written to order, for one machine or a whole line. The code and documentation go to the client. |
| [Review and modernisation](https://liscere.com/services/automation-modernisation.html) | Existing PLC and HMI software analysed for faults, risks and security gaps, then improved or migrated from legacy platforms. |
| [Industrial training](https://liscere.com/services/industrial-training.html) | Practical training for operators and engineers in automation, OT networks and security, tailored to each team. |
| [Documentation and technical writing](https://liscere.com/services/engineering-documentation.html) | Electrical schematics in EPLAN, as-built updates and technical writing in English for automation suppliers. |

A [sample exposure report](https://liscere.com/sample-exposure-report.html) shows, page by page, what an assessment delivers.

## How we work

- **We observe before we touch.** On live OT networks nothing is scanned, injected or changed while the process is running. Active testing runs only on systems and in time windows agreed with your team.
- **Fixed scope, agreed up front.** You know what will be done and what you will receive before work starts.
- **Written findings with evidence.** Reports in plain language, findings ranked by priority, every claim traceable to what was observed.
- **Independent of vendors.** We are not tied to any manufacturer, so our advice is about your plant, not a product.
- **Built on the standards.** IEC 62443, NIS2 and its national transpositions, the Cyber Resilience Act and the Machinery Regulation.

## The framework

The most damaging OT attacks used legitimate traffic: valid commands from valid consoles, setpoints the equipment accepted without complaint. Nothing was malformed and nothing was unauthorised, so no signature could have fired.

Liscere is developing a framework for that class of attack. It reconstructs what the process is doing from the observed traffic and judges whether a control action is appropriate for the current state of the plant, not only whether it is permitted.

- **Passive.** It observes a copy of the traffic and sends nothing into the control network.
- **Evidence for every claim.** Each conclusion traces back to the traffic it came from.
- **Refuses when the evidence is insufficient.** An unresolved answer is a valid result; a confident wrong one is not.

The framework is in active development and validated in our laboratory. Organisations that want to see it on their own network can run a pilot as part of [OT visibility and monitoring](https://liscere.com/services/ot-visibility-monitoring.html).

## Research and publications

Everything is published at [liscere.com/research](https://liscere.com/research.html). The guides and field notes are in English and Polish.

**Technical reports and briefings.** Laboratory work and landscape studies, each with a DOI and a permanent copy on [Zenodo](https://zenodo.org/communities/liscere/). The evidence and code behind them are in [Research](https://github.com/LiscereSecurity/Research).

| Report | Title |
| --- | --- |
| [LB-2026-01](https://liscere.com/research/lb-2026-01/) | The OT Threat Landscape 2026: From Access to Action |
| [LB-2026-05](https://liscere.com/research/lb-2026-05/) | Passive vs Active Methods in OT Security |
| [LB-2026-04](https://liscere.com/research/lb-2026-04/) | The S7 Encryption Gap in the Installed Base |
| [LTR-2026-02](https://liscere.com/research/ltr-2026-02/) | The Liscere Framework for ICS Control Actions |
| [LTR-2026-04](https://liscere.com/research/ltr-2026-04/) | Passive OT Monitoring under TLS 1.3 |

**Guides.** The rules and standards, read from the plant floor.

| Guide | Topic |
| --- | --- |
| [GD-2026-01](https://liscere.com/research/gd-2026-01/) | NIS2 and Poland's KSC act |
| [GD-2026-03](https://liscere.com/research/gd-2026-03/) | IEC 62443 in practice |
| [GD-2026-04](https://liscere.com/research/gd-2026-04/) | The CRA and IEC 62443 |
| [GD-2026-09](https://liscere.com/research/gd-2026-09/) | Machinery Regulation 1.1.9 and EN 50742 |
| [GD-2026-10](https://liscere.com/research/gd-2026-10/) | Recommendation 2026-67-8: OT security in water utilities |

**Field notes.** Short reads on current OT advisories and incidents, and what they mean for the people who run the equipment.

## Repositories

| Repository | Contents |
| --- | --- |
| [Research](https://github.com/LiscereSecurity/Research) | Source, evidence and code for each technical report and briefing. |
| [OT-Lab](https://github.com/LiscereSecurity/OT-Lab) | Archived laboratory code for report LTR-2026-03. |

## Contact

Write to [hello@liscere.com](mailto:hello@liscere.com) or use the form at [liscere.com/services](https://liscere.com/services.html#contact).

<br>

<p align="center">
  <sub>Liscere sp. z o.o. · Based in Poland, working globally · <a href="https://liscere.com/">liscere.com</a></sub>
</p>
