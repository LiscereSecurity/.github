<div align="center">

# Liscere

*Authorised is not always appropriate.*

[liscere.com](https://liscere.com/) · [Research](https://liscere.com/research.html) · [Polski](https://liscere.com/pl/) · [hello@liscere.com](mailto:hello@liscere.com)

</div>

<br>

Liscere is an industrial cybersecurity company based in Łódź, Poland, working across Europe. We protect the systems that run physical processes, build automation that is secure from the first line of code, and publish the research behind both.

## What we do

**Industrial and OT security.** OT and ICS security assessments aligned with IEC 62443, OT visibility and monitoring, remote access review, NIS2 and KSC readiness, CRA readiness, Machinery Regulation 1.1.9, and incident response for OT.

**Automation engineering.** PLC and HMI projects, review and modernisation of existing automation, industrial training, and technical documentation.

Each service has its own page at [liscere.com/services](https://liscere.com/services.html).

## Why OT security is different

In IT the asset is information, and the worst case is data stolen or encrypted. In OT the asset is a physical process, and the worst case is a pump, a breaker or a furnace driven into a state that damages equipment, stops production or hurts people.

The systems cannot simply be patched, rebooted or taken offline. And a valid command and a malicious one look identical on the wire: the difference is not in the message, it is in whether it should have been sent at that moment.

## The framework

The most damaging OT incidents were carried out with legitimate traffic: valid commands from valid consoles, setpoints the drives accepted without complaint. Nothing was malformed, nothing was unauthorised, and no signature could have fired.

Liscere is developing a framework for that class of attack. It reconstructs what the process is doing from the observed traffic and judges whether a control action is appropriate for the current state of the plant, not only whether it is permitted.

- **Passive.** It observes a copy of the traffic and sends nothing into the control network.
- **Evidence for every claim.** Each conclusion traces back to the traffic it came from.
- **Refuses when the evidence is insufficient.** An unresolved answer is a valid result; a confident wrong one is not.

The framework is in active development and validated in our laboratory. It is not sold as a product; organisations that want to see it on their own network can run a pilot as part of [OT visibility and monitoring](https://liscere.com/services/ot-visibility-monitoring.html).

## Public work

- [Research](https://github.com/LiscereSecurity/Research): technical reports and landscape briefings, with the evidence and code behind each one. Every report has a DOI on [Zenodo](https://zenodo.org/communities/liscere/).
- [Guides and field notes](https://liscere.com/research.html): NIS2 and the Polish KSC act, IEC 62443, the Cyber Resilience Act, the Machinery Regulation, and notes on current OT advisories, in English and Polish.
- [Sample exposure report](https://liscere.com/sample-exposure-report.html): what an assessment delivers, page by page.

<br>

<div align="center">
<sub>Liscere sp. z o.o. · Łódź, Poland</sub>
</div>
