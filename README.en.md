# Time crystals: spontaneous breaking of time-translation symmetry and discrete time crystals

- Date: 2026-12-04 07:08 (Asia/Shanghai)
- Field: Physics
- Status: Open — formal statement, NOT proved

## Background

Spatial crystals repeat periodically in space, spontaneously breaking continuous spatial translation symmetry. A time crystal extends this analogy to the time dimension: some properties of the system repeat periodically in time, thereby spontaneously breaking time-translation symmetry.

**Concept proposed.** In 2012, theoretical physicist Frank Wilczek (2004 Nobel laureate in Physics, MIT) and Shapere proposed the idea of a time crystal: an equilibrium many-body system that can sustain stable periodic motion, returning to its initial form after each period without continuous energy input.

**The original concept was challenged.** Patrick Bruno, Haruki Watanabe and others later gave no-go arguments in the thermodynamic limit showing that the originally conceived equilibrium quantum time crystal model cannot exist; this prompted revisions to the definition.

**Discrete time crystals.** In 2015, Krzysztof Sacha explicitly introduced the notion of spontaneous breaking of discrete time symmetry: in periodically driven many-body localized systems the system can produce subharmonic oscillations that oscillate at a frequency different from the drive period, thereby breaking discrete time-translation symmetry.

**Experimental progress.** In 2016, Norman Yao (University of California, Berkeley) designed a concrete experimental blueprint; in March 2017 Nature published affirmative experimental results from two teams at the University of Maryland and Harvard University. On 30 November 2021 Nature online published work by the Google quantum-computer team realizing a discrete time crystal on the Sycamore superconducting processor based on the KMS model; the corresponding scheme had already been proposed by Vedika Khemani, Shivaji Sondhi and others in a preprint in June 2020. In March 2022 Science Advances reported a chain of 57 superconducting qubits forming what was then the largest discrete time crystal, by a team at the University of Melbourne; in August 2022 a group led by Deng Dongling at Tsinghua University and collaborators reported in Nature the first quantum simulation of a topological time crystal in a superconducting system.

## Proposition

Core open questions: under what conditions does the subharmonic response of a discrete time crystal persist robustly as a stable phase in periodically driven many-body localized (or otherwise protected) systems, and for how long; whether continuous time crystals can exist in open quantum many-body systems; and to what extent phenomena observed on different quantum platforms (trapped ions, diamond color centers, NMR, cold atoms, superconductors) correspond to the same theoretical phase.

Formal placeholder (see `Topic.lean`): the candidate proposition for this direction is recorded as `candidateStatement : Prop`, currently marked with `sorry` as an open goal; this does not represent a completed proof.

## Expected Contribution

- Basic science: deepen understanding of non-equilibrium phases, spontaneous symmetry breaking and many-body localization, connecting statistical physics, condensed matter physics and quantum information science.
- Simulation: time crystals can serve as a benchmark platform for digital quantum simulation and quantum many-body dynamics, testing long-time evolution and symmetry-protected behavior of many-body systems.
- Potential applications: provide a conceptual reference for stable periodic oscillation, precision measurement and coherence preservation in quantum devices; this remains far from engineering application at present.

## Limits and Risks

- Conceptual disputes: the original equilibrium continuous time crystal has been ruled out by no-go theorems; most existing experiments are discrete time crystals under periodic driving, and how closely they match the original theoretical concept remains under discussion.
- Interpretation of observations: subharmonic signals in some experiments may be affected by finite size, decoherence, drive error or measurement noise; conclusions need to be checked closer to the thermodynamic limit and over longer timescales.
- Theoretical difficulty: the Hilbert-space dimension of quantum many-body systems grows exponentially with particle number, making rigorous calculation and universal classification still very hard.
- Evidence boundary: this repository reviews the public state of the art and candidate directions; it does not promise any prize attribution or engineered product.

## References

- The Paper: Time crystals: conception, controversy and realization (2021 Google Sycamore Nature work; Khemani, Sondhi et al. 2020 preprint scheme): https://m.thepaper.cn/newsDetail_forward_16370671
- The Paper: Google's quantum computer builds a time crystal (Wilczek 2012 conceptual background): https://m.thepaper.cn/newsDetail_forward_13833279
- Toutiao / China Engineering Knowledge Center: This is not a perpetual motion machine, it is called a time crystal (Yao 2016 experimental blueprint; 2017 Maryland and Harvard Nature results): http://m.toutiao.com/group/6872998102920331789/
- Toutiao: World's largest time crystal, 57 qubits (Wilczek proposed in 2012; Bruno, Watanabe no-go; Sacha 2015 discrete time crystal): http://m.toutiao.com/group/7070808553866723876/
- Tsinghua University Department of Physics: Liu Yongchun group progress on time crystals (discrete / continuous time crystals and no-go theorems): https://www.phys.tsinghua.edu.cn/info/1248/5935.htm
- NSFC: Deng Dongling group and collaborators report in Nature the first quantum simulation of a topological time crystal in a superconducting system: https://www.nsfc.gov.cn/csc/20340/20343/62822/index.html

## Repository Structure

```
.
├── README.md          # Chinese abstract (this file's counterpart)
├── README.en.md      # English abstract, aligned section by section with the Chinese
├── Topic.lean        # Lean 4 open-proposition stub (not proved)
├── lakefile.toml      # Lake project config; lean_lib named NobelDaily
├── lean-toolchain    # Lean 4 toolchain version
├── .gitignore        # Build artifacts and manifest ignore rules
└── CHANGELOG.md      # Changelog (bilingual ZH/EN)
```

## License

This repository is licensed under Apache-2.0.

## Honesty Boundary (must read)

- "Potential laureate" is a topic-selection judgment based on public research visibility, impact and existing academic recognition. It is **not a prediction of any prize**, and this repository does not claim original research results or engineering conclusions.
- The cloud runtime has no Lean toolchain or Mathlib cache; `lake build` is **not guaranteed to pass**. The `sorry` in `Topic.lean` **does not represent a completed proof**.
- This repository stores no token, password or credential; such information must not be written into files or commit messages.
