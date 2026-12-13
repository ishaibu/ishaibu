<h1 align="center">Shaibu (Shai) Ibrahim, P.E.</h1>

<p align="center">
  <b>Power systems engineer · Open-source grid screening tools for inverter-based resources and large loads</b><br>
  Licensed Professional Engineer (IL, NJ, PA) · 10+ years in substation design, power system studies, and utility-scale solar, wind and battery energy storage interconnection
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/shaibuibrahim/"><img alt="LinkedIn" src="https://img.shields.io/badge/LinkedIn-Follow-0a9396?style=for-the-badge&logo=linkedin&logoColor=white"></a>
  <a href="https://orcid.org/0009-0009-5942-9702"><img alt="ORCID" src="https://img.shields.io/badge/ORCID-0009--0009--5942--9702-0a9396?style=for-the-badge&logo=orcid&logoColor=white"></a>
  <a href="https://shailearning.com"><img alt="Tutorials" src="https://img.shields.io/badge/Tutorials-ShaiLearning.com-0a9396?style=for-the-badge"></a>
</p>

<p align="center">
  <a href="https://ishaibu.github.io/scr-screen/">
    <img src="assets/scr-screen-network-map.gif" width="720" alt="SCR-Screen dashboard: short-circuit ratio heat map on the IEEE 39-bus network, with summary cards for buses screened, lowest SCR, flagged buses and lowest N-1 SCR">
  </a>
  <br>
  <sub>SCR-Screen dashboard on the IEEE 39-bus test network (illustrative data, default screening criteria). Click to open the live demo.</sub>
</p>

---

## What I am building

Interconnection queues are long, and many grid-strength, fault, frequency and capacity problems show up late, in detailed studies. I build **open-source screening tools** that let engineers, planners, or developers see and understand those risks earlier, on a standard test network, with every criterion visible and adjustable.

Each tool has a browser demo, a `pip` install, a printable report and a citable DOI.

## The Grid Screening Tool Suite

| Tool | What it screens | Try it | Cite |
|---|---|---|---|
| [![SCR-Screen](https://img.shields.io/badge/SCR--Screen-0b3b3d?style=flat-square)](https://github.com/ishaibu/scr-screen) | System strength: short-circuit ratio (SCR) at inverter-based resource (IBR) points of interconnection, with electromagnetic transient (EMT) study triage | [Demo](https://ishaibu.github.io/scr-screen/) · [![PyPI](https://img.shields.io/pypi/v/scr-screen?color=0a9396&label=PyPI&style=flat-square)](https://pypi.org/project/scr-screen/) | [DOI](https://doi.org/10.5281/zenodo.23130832) |
| [![IBR-FaultScreen](https://img.shields.io/badge/IBR--FaultScreen-12304f?style=flat-square)](https://github.com/ishaibu/ibr-faultscreen) | Fault risk: how IBR scenarios ride through grid faults, using time-domain simulation and machine learning | [Demo](https://ishaibu.github.io/ibr-faultscreen/) · [![PyPI](https://img.shields.io/pypi/v/ibr-faultscreen?color=0a9396&label=PyPI&style=flat-square)](https://pypi.org/project/ibr-faultscreen/) | [DOI](https://doi.org/10.5281/zenodo.23290219) · [Dataset](https://doi.org/10.5281/zenodo.23290449) |
| [![LargeLoad-Screen](https://img.shields.io/badge/LargeLoad--Screen-2a2f37?style=flat-square)](https://github.com/ishaibu/largeload-screen) | Large loads such as data centers: what happens to the grid when a large load trips or rides through a fault | [Demo](https://ishaibu.github.io/largeload-screen/demo/#overview) · [![PyPI](https://img.shields.io/pypi/v/largeload-screen?color=0a9396&label=PyPI&style=flat-square)](https://pypi.org/project/largeload-screen/) | [DOI](https://doi.org/10.5281/zenodo.24873744) |
| [![HostCap-Screen](https://img.shields.io/badge/HostCap--Screen-2b2a5e?style=flat-square)](https://github.com/ishaibu/hostcap-screen) | Hosting capacity: how many megawatts each bus can take before thermal or voltage limits, including single contingencies (N-1) | [Demo](https://ishaibu.github.io/hostcap-screen/) · [![PyPI](https://img.shields.io/pypi/v/hostcap-screen?color=0a9396&label=PyPI&style=flat-square)](https://pypi.org/project/hostcap-screen/) | [DOI](https://doi.org/10.5281/zenodo.24880850) |
| [![FreqResponse-Screen](https://img.shields.io/badge/FreqResponse--Screen-3d2c1e?style=flat-square)](https://github.com/ishaibu/freqresponse-screen) | Frequency response: frequency nadir and rate of change of frequency (RoCoF) after the loss of generation or load | [Demo](https://ishaibu.github.io/freqresponse-screen/) · [![PyPI](https://img.shields.io/pypi/v/freqresponse-screen?color=0a9396&label=PyPI&style=flat-square)](https://pypi.org/project/freqresponse-screen/) | [DOI](https://doi.org/10.5281/zenodo.24898826) · [Dataset](https://doi.org/10.5281/zenodo.25109331) |

**Quick start** (any tool, Python 3 required):

```bash
pip install scr-screen
```

> These are screening tools. They help you decide where to look first. They do not replace interconnection or planning studies and are not proof of compliance with any standard.

## Get involved

- ⭐ **Star a repository** if it is useful. It helps other engineers find it.
- 💬 **Ask questions or share results** in each repository's Discussions tab.
- 🐞 **Report a problem** through Issues, with your inputs and the version you ran.
- 📚 **Cite the tools** in papers and reports using the DOIs above (each repository has a `CITATION.cff`).

## Professional activity

- Contributor to IEEE standards working groups and CIGRE working groups
- Published author and speaker on power system stability and renewable integration ([Google Scholar](https://scholar.google.com/citations?user=xMgQtaYAAAAJ&hl=en))

---

<p align="center"><sub>Chicago, Illinois · Open to collaboration with utilities, developers, researchers and educators on grid screening methods</sub></p>
