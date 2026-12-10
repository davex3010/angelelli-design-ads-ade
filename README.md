# ADS & ADE — AI-assisted vehicle design that knows *where* it resembles

**Angelelli Design Studio (ADS)** and **Angelelli Design Engine (ADE)** are two methods for AI-assisted design of vehicles and other shaped objects:

- **ADS** compares a design with existing products part by part. It shows on the design where it resembles them, and it corrects only the regions that need it.
- **ADE** makes iterative revisions fast. It reuses every region whose inputs have not changed and regenerates the rest.

> **Status:** research prototype, patent pending.
>
> - This repository contains documentation and the technical report. **It does not contain source code.**
> - The dimensional, packaging and aerodynamic-preview tools of the workbench already run.
> - The integration of ADS and ADE into the workbench is in progress.

[Technical report (PDF)](paper/ADS-ADE_Technical-Report_v1.0.pdf) · DOI: [10.5281/zenodo.25064469](https://doi.org/10.5281/zenodo.25064469) · [Patent notice](NOTICE.md) · [Licence](LICENSE.md)

![ADS workflow](images/ads_pipeline.jpg)

---

## Why

Generative models produce vehicle renderings in seconds, but they answer neither of the two questions a styling studio actually asks.

1. **Where does this proposal resemble what already exists, and is that resemblance wanted?** A lamp signature from the brand's own heritage is welcome. An intake that comes too close to a competitor's is not.
2. **How do we fix one region without regenerating, and re-approving, everything else?**

## ADS — Angelelli Design Studio

The designer assigns a **polarity** and a **similarity threshold** to each set of reference products:

- **affinity** means "recall this";
- **differentiation** means "stay away from this".

ADS then computes **localized correspondences** between the components of the design and the components of the references. Each correspondence has a similarity measure and a **spatial support** on the design.

![Localized map](images/ads_map.jpg)

When a threshold is violated, ADS works in four steps:

1. It derives a **write mask** inside that support. Protected regions such as approved surfaces or package hard points are excluded.
2. It invokes a conditional image generator **only there**.
3. It composites the result **only inside the mask**.
4. It **measures again** every affected correspondence, including the differentiation ones. A proposal is accepted only if all thresholds are satisfied and nothing outside the mask has changed.

![Write mask: support minus protected regions](images/ads_write_mask.jpg)

ADS also has an **analytical mode** that runs without generation. It produces a localized comparative report for designers and IP professionals: for each correspondence, the source, the available date, the similarity measure and the spatial support.

## ADE — Angelelli Design Engine

Design work is a sequence of regional edits. For each step, ADE records:

- the inputs actually supplied to the generator;
- the data that determine the final pixels.

ADE identifies the step by a **context signature** computed over this package. When the designer revisits an earlier decision, every later step whose signature still matches **reuses its stored patch without calling the generator**, even if other parts of the image have changed. Composition never touches pixels outside the write mask, and protected pixels are verified at every step.

![ADE revision](images/ade_revision.jpg)

*The figures are based on an original design sketch by the author; highlighted zones are illustrative, not outputs of the prototype.*

## The workbench

ADS and ADE are being integrated into a browser-based workbench for the early phases of vehicle design. The workbench already provides tools for principal dimensions, occupant packaging and a qualitative aerodynamic preview. Package volumes, hard points and approved surfaces become protection masks that no styling edit can alter.

## Who it is for

- **Automotive styling studios:** brand identity in the chosen details, fewer unwanted resemblances discovered late.
- **Industrial, product and furniture design:** a deliberate choice of what to quote and what not to.
- **Architecture:** reinterpreting a reference while keeping the approved massing and constraints.
- **IP professionals:** localized, dated, traceable evidence instead of lists of similar images.

ADS supports the judgement of designers and experts. It does not replace it, and a similarity score is not a legal assessment.

## Pilot projects and partners

We are building the prototype and are looking for:

- styling studios and design and architecture practices for the first pilot projects;
- partners and investors for development and international extension.

Davide Angelelli · Angelelli Automobili, Rome, Italy

Contact: **[angelelli@angelelliautomobili.com](mailto:angelelli@angelelliautomobili.com)** · LinkedIn: **[davide-angelelli](https://www.linkedin.com/in/davide-angelelli/)**

## Patents

The methods are the subject of two Italian patent applications filed on 10 December 2026 (patent pending). See [NOTICE.md](NOTICE.md).

## How to cite

See [`CITATION.cff`](CITATION.cff). GitHub shows a **"Cite this repository"** button that uses it.

> Angelelli, D. (2026). *Localized Similarity Control and Signature-Based Regional Regeneration for AI-Assisted Vehicle Design: Angelelli Design Studio (ADS) and Angelelli Design Engine (ADE)*. Technical report v1.0. https://doi.org/10.5281/zenodo.25064469

## Licence

Text, figures and technical report are released under **CC BY-NC-ND 4.0** ([LICENSE.md](LICENSE.md)). **No patent or trademark rights are licensed.**
