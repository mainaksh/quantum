# The Quantum Processor

### From Noisy Qubits to Fault-Tolerant Machines

**Mainaksh NP Singh**
M.Tech, National University of Singapore · B.Tech, National Institute of Technology, Hamirpur (HP)

**Read the book online: [https://mainaksh.github.io/quantum](https://mainaksh.github.io/quantum/)**

A complete book on how a quantum processor is built, from today's noisy machines (NISQ) to fault-tolerant quantum computing (FTQC), and on what such machines will be used for.

> **Copyright © 2026 Mainaksh NP Singh. All rights reserved.**

---

## About the book

The book answers one question, in order: **how do you build a machine that computes with quantum mechanics, and what is it for?**

It begins with the limits of classical computers and the rules of quantum mechanics. It then goes through every major kind of physical qubit, shows how today's noisy processors are assembled and measured, and spends its central third on the subject that decides whether the technology works at all: quantum error correction and fault tolerance. The final part examines the applications one field at a time.

It is written for two readers at once:

- **The general reader**, with no physics or mathematics beyond school level. Every idea is first explained in plain words.
- **The technical reader**, who wants the precise statement, the equations and the original papers. These are in clearly marked boxes that the general reader can pass over.

The edition date is **November 2026**. Statements about the state of hardware are dated, and published roadmaps are labelled as the intentions of the organisations that issued them.

## The book at a glance

| | |
|---|---|
| Parts | 7 |
| Chapters | 32 |
| Numbered sections | 164 |
| Words | about 396,000 |
| Figures | 483 |
| Tables | 642 |
| Sources cited | 850 numbered entries |
| Back matter | 4 appendices, a glossary of 325 terms, and the full list of sources |
| Edition | November 2026 |

## How each chapter is written

Every chapter follows the same plan.

1. **An opening story**, and the question the chapter sets out to answer.
2. **Numbered sections and sub-sections**, written as continuous prose.
3. **Three layers of explanation**, visually distinct on the page:
   - *In plain words*: the idea with no mathematics.
   - *The main text*: the precise statement.
   - *The mathematics*: the equations, for those who want them.
4. **Honest labels**: boxes that separate what is established from what is claimed and what is only intended.
5. **Figures and tables** throughout.
6. **The chapter in brief**, and the problem the next chapter must solve.
7. **Sources**, numbered, with a reference in the text at each claim.

## Subjects covered

- **Foundations:** superposition, interference, entanglement, measurement, Bell's inequality, the no-cloning theorem, the Bloch sphere, universal gate sets, the Clifford group and the T gate.
- **Hardware platforms:** superconducting circuits (transmon, fluxonium, circuit QED), trapped ions (QCCD), neutral atoms (optical tweezers, Rydberg blockade), photons (fusion, cluster states, GKP), spins in silicon and diamond, and topological qubits (Majorana zero modes).
- **Running a noisy machine:** cryogenics and control electronics, calibration and compilation, randomized benchmarking, cross-entropy benchmarking, quantum volume, random circuit sampling, variational algorithms, error mitigation.
- **Quantum error correction:** stabilizer codes, the threshold theorem, the surface code and the error-suppression factor Λ, colour codes, quantum LDPC and bivariate bicycle codes, bosonic codes, real-time decoding.
- **Fault-tolerant computing:** transversal gates, lattice surgery, magic-state distillation and cultivation, machine architecture, resource estimation for factoring and chemistry, the megaquop regime.
- **Algorithms and applications:** phase estimation, the quantum Fourier transform, Shor's and Grover's algorithms, Hamiltonian simulation, quantum chemistry, post-quantum cryptography and quantum key distribution, optimisation and machine learning, quantum sensing, clocks and networks.

---

## Table of contents


### Part I: Why a quantum computer

Why classical computers run out of road, the rules of quantum mechanics that offer a way past, and how those rules become qubits, gates and circuits.


#### [Chapter 1. The limits of the classical machine](https://mainaksh.github.io/quantum/chapter-01.html)

Seventy years of ever-faster chips, the wall they are now approaching, and the problems that would stay unsolved even if the wall were not there.

- **1.1** What a computer is: bits, logic gates and the transistor
- **1.2** Seventy years of scaling
- **1.3** Problems that stay hard
- **1.4** Feynman's proposal and Deutsch's universal quantum computer
- **1.5** The plan of the book


#### [Chapter 2. The quantum rules](https://mainaksh.github.io/quantum/chapter-02.html)

Four rules, each forced on physicists by an experiment they could not explain any other way, and the consequences on which every quantum computer depends.

- **2.1** The experiments that forced a new physics
- **2.2** State, amplitude and probability: the Born rule
- **2.3** Superposition, and what it does not mean
- **2.4** Interference: the real source of quantum advantage
- **2.5** Measurement and its disturbance
- **2.6** Entanglement
- **2.7** No-cloning: why quantum information cannot be copied
- **2.8** Decoherence: how the quantum world turns classical


#### [Chapter 3. The qubit](https://mainaksh.github.io/quantum/chapter-03.html)

One unit of quantum information: how to write it down, how to draw it, what happens when many are combined, and how little of what it contains can ever be read.

- **3.1** From bit to qubit: Dirac notation
- **3.2** The Bloch sphere
- **3.3** Many qubits: tensor products and the exponential state space
- **3.4** Pure and mixed states: the density matrix
- **3.5** How much information a qubit holds: Holevo's bound


#### [Chapter 4. Gates, circuits and computation](https://mainaksh.github.io/quantum/chapter-04.html)

How quantum states are steered, which few operations are enough to do everything, what the resulting machines can and cannot solve, and the first algorithms that proved the point.

- **4.1** Unitary evolution and reversibility
- **4.2** Single-qubit gates: Pauli, Hadamard, phase and T
- **4.3** Two-qubit gates: CNOT, CZ and the creation of entanglement
- **4.4** Universality
- **4.5** The circuit model and its alternatives
- **4.6** What quantum computers can and cannot do: BQP among the complexity classes
- **4.7** First algorithms: Deutsch–Jozsa, Bernstein–Vazirani, Simon


### Part II: The physical qubit

The physical systems that can hold a qubit: what each is made of, how it is controlled and read, what limits it, and how the platforms compare.


#### [Chapter 5. What makes a good qubit](https://mainaksh.github.io/quantum/chapter-05.html)

The checklist every candidate must pass, the handful of numbers by which each is judged, and the forms that failure takes.

- **5.1** The DiVincenzo criteria
- **5.2** Coherence: T₁, T₂ and their physical origins
- **5.3** Fidelity: gate, state preparation and measurement errors
- **5.4** Noise as mathematics: quantum channels, Pauli errors, leakage and erasure
- **5.5** Speed, connectivity and scale: the trade-offs every platform faces


#### [Chapter 6. Superconducting circuits](https://mainaksh.github.io/quantum/chapter-06.html)

How an electrical circuit, cooled until it loses all resistance, can be made to behave like a single atom, and what it takes to wire up a thousand of them.

- **6.1** Superconductivity and the Josephson junction
- **6.2** From LC oscillator to artificial atom
- **6.3** Circuit quantum electrodynamics: control and readout
- **6.4** Two-qubit gates: fixed-frequency, tunable and coupler-based
- **6.5** Fabrication: materials, junctions and loss
- **6.6** The dilution refrigerator and the cryogenic stack
- **6.7** Bosonic qubits: cat and dual-rail encodings in a cavity


#### [Chapter 7. Trapped ions](https://mainaksh.github.io/quantum/chapter-07.html)

Single charged atoms, held motionless in empty space by electric fields: the most perfect qubits yet made, and the slowest.

- **7.1** Trapping a single atom: the Paul trap
- **7.2** Hyperfine and optical qubits
- **7.3** Laser cooling, state preparation and readout
- **7.4** Entangling through shared motion: the Mølmer–Sørensen gate
- **7.5** Scaling: the QCCD architecture, junctions and ion shuttling


#### [Chapter 8. Neutral atoms](https://mainaksh.github.io/quantum/chapter-08.html)

Thousands of atoms arranged by laser light, inflated to giant size when they must interact, and carried about in the middle of a calculation.

- **8.1** Optical tweezers and atom arrays
- **8.2** Rydberg states and the blockade gate
- **8.3** Reconfigurable arrays: moving qubits during a computation
- **8.4** Atom loss, mid-circuit readout and continuous reloading
- **8.5** Analog simulation versus digital operation


#### [Chapter 9. Photons](https://mainaksh.github.io/quantum/chapter-09.html)

Computing with particles of light that never sit still and never interact, by letting measurement do the work of a gate.

- **9.1** The photon as a qubit: path, polarization and time-bin encodings
- **9.2** Sources, detectors and loss
- **9.3** Linear-optical computing: the KLM scheme
- **9.4** Measurement-based and fusion-based computation
- **9.5** Continuous variables and the GKP state


#### [Chapter 10. Spins in solids](https://mainaksh.github.io/quantum/chapter-10.html)

Qubits made the way transistors are made: one electron, or one atom, held inside a chip of silicon or a crystal of diamond.

- **10.1** Silicon quantum dots and donor spins
- **10.2** Compatibility with semiconductor manufacturing
- **10.3** Colour centres in diamond and silicon carbide


#### [Chapter 11. Topological qubits](https://mainaksh.github.io/quantum/chapter-11.html)

The idea of a qubit protected by the physics of its own material, the long attempt to build one, and the unfinished argument over whether it has been done.

- **11.1** Protection by topology: anyons and braiding
- **11.2** Majorana zero modes in nanowires
- **11.3** The experimental record and the scientific dispute


#### [Chapter 12. The platforms compared](https://mainaksh.github.io/quantum/chapter-12.html)

Six kinds of qubit measured on the same terms: why each leads on something, why none has won, and why the eventual machine may be built from several.

- **12.1** A common scorecard: fidelity, speed, connectivity, scale
- **12.2** Why no platform has yet won
- **12.3** Hybrid and modular approaches


### Part III: Building the NISQ processor

How qubits become a working machine: the control stack, how a noisy processor is measured, what the NISQ era has shown, and what can be computed without error correction.


#### [Chapter 13. Anatomy of a quantum computer](https://mainaksh.github.io/quantum/chapter-13.html)

A present-day machine taken apart, layer by layer: the chip and its package, the refrigerator and its cables, the amplifiers, the calibration and the compiler.

- **13.1** The full stack, from physics to software
- **13.2** The quantum processing unit: layout, coupling and packaging
- **13.3** Control electronics and the wiring problem
- **13.4** Readout chains and amplifiers
- **13.5** Calibration: keeping the processor in tune
- **13.6** Compilation: from abstract circuits to native gates


#### [Chapter 14. Measuring a noisy machine](https://mainaksh.github.io/quantum/chapter-14.html)

How the errors of a quantum computer are measured with the computer's own imperfect tools, and what the published numbers do and do not mean.

- **14.1** State and process tomography
- **14.2** Randomized benchmarking
- **14.3** Cross-entropy benchmarking
- **14.4** Quantum volume, layer fidelity and measures of speed
- **14.5** The error budget of a processor


#### [Chapter 15. The NISQ era](https://mainaksh.github.io/quantum/chapter-15.html)

What noisy quantum computers have been shown to do that classical computers cannot, how each claim has fared, and why noise sets a limit that more qubits cannot remove.

- **15.1** Preskill's 2018 definition
- **15.2** The supremacy experiments
- **15.3** From supremacy to utility and verifiable advantage
- **15.4** The depth and width that noise allows


#### [Chapter 16. Algorithms without error correction](https://mainaksh.github.io/quantum/chapter-16.html)

Variational algorithms, barren plateaus, error mitigation and analog simulation: what a decade of work on noisy quantum computers achieved, and what it did not.

- **16.1** Variational algorithms: VQE and QAOA
- **16.2** Barren plateaus and the limits of variational methods
- **16.3** Error mitigation
- **16.4** Analog quantum simulation
- **16.5** The honest verdict on NISQ


### Part IV: Error correction

The central problem. How quantum information can be protected from noise at all, the threshold theorem, the surface code, its more efficient rivals, and the classical decoding that must keep pace.


#### [Chapter 17. How quantum errors can be corrected at all](https://mainaksh.github.io/quantum/chapter-17.html)

A quantum state cannot be copied, cannot be inspected, and can go wrong in infinitely many ways. Here is how it can be protected all the same.

- **17.1** Three obstacles: no cloning, continuous errors, destructive measurement
- **17.2** The classical repetition code as a starting point
- **17.3** The three-qubit bit-flip and phase-flip codes
- **17.4** Shor's nine-qubit code: digitizing a continuous error
- **17.5** Syndrome measurement: learning the error without learning the data
- **17.6** The stabilizer formalism


#### [Chapter 18. The threshold theorem](https://mainaksh.github.io/quantum/chapter-18.html)

Error correction is done by faulty machinery. Below a certain error rate it wins all the same, and bigger becomes better. Everything depends on this.

- **18.1** Fault tolerance: stopping errors from spreading
- **18.2** Concatenation and the first threshold proofs
- **18.3** What the threshold means, and what it assumes about noise
- **18.4** Logical error rate versus code distance: the scaling law


#### [Chapter 19. The surface code](https://mainaksh.github.io/quantum/chapter-19.html)

A chessboard of qubits that watches itself for mistakes: where it came from, how it works, what the experiments show, and what it costs.

- **19.1** Kitaev's toric code and its planar descendants
- **19.2** Data qubits, measure qubits and the syndrome-extraction cycle
- **19.3** Error chains, the decoding problem and code distance
- **19.4** Below threshold in the laboratory: the error-suppression factor
- **19.5** Rare events: correlated errors, leakage and cosmic rays
- **19.6** The cost: physical qubits per logical qubit


#### [Chapter 20. Beyond the surface code](https://mainaksh.github.io/quantum/chapter-20.html)

Newer codes that promise the same protection for far fewer qubits: what each one changes, what it asks of the hardware, and how far each has been tested.

- **20.1** Colour codes
- **20.2** Quantum LDPC codes
- **20.3** Bosonic codes: cat, binomial and GKP
- **20.4** Biased noise and erasure conversion
- **20.5** Concatenating hardware-level and code-level protection


#### [Chapter 21. Decoding in real time](https://mainaksh.github.io/quantum/chapter-21.html)

The ordinary computer that must out-think the errors, a million times a second: what it is given, how it reasons, how fast it must be, and what it is built from.

- **21.1** The decoder as part of the processor
- **21.2** Minimum-weight perfect matching, union-find and belief propagation
- **21.3** Machine-learned decoders
- **21.4** Latency, throughput and the backlog problem
- **21.5** FPGA, ASIC and GPU implementations


### Part V: The fault-tolerant machine

From a protected memory to a computer: logical gates, magic states, the architecture of a full machine, what the famous algorithms would cost, and how the field gets from here to there.


#### [Chapter 22. Logical gates](https://mainaksh.github.io/quantum/chapter-22.html)

Operating on protected information without unprotecting it: the gates that come free, the theorem that says no code can supply them all, and the methods by which the rest are obtained.

- **22.1** Transversal gates
- **22.2** The Eastin–Knill theorem: no code has everything
- **22.3** Lattice surgery
- **22.4** Code switching and gauge fixing
- **22.5** Demonstrated logical operations to date


#### [Chapter 23. Magic states](https://mainaksh.github.io/quantum/chapter-23.html)

The one ingredient a fault-tolerant computer has to manufacture: what it is, how it is spent, how it is refined, and how its price has fallen.

- **23.1** Why non-Clifford gates need a separate supply chain
- **23.2** State injection and gate teleportation
- **23.3** Magic-state distillation and its factories
- **23.4** Magic-state cultivation and other cheaper routes
- **23.5** The T-count as the currency of fault-tolerant algorithms


#### [Chapter 24. Architecture of a fault-tolerant computer](https://mainaksh.github.io/quantum/chapter-24.html)

The floor plan of a machine with a million parts: its zones, its classical half, the links between its modules, and four very different ways of building it.

- **24.1** Logical memory, logical processing units and routing space
- **24.2** The classical control system at scale
- **24.3** Modularity: couplers, interconnects and networked modules
- **24.4** Architectures by platform
- **24.5** Power, cooling and the physical plant


#### [Chapter 25. Counting the cost: resource estimation](https://mainaksh.github.io/quantum/chapter-25.html)

How anyone knows what a future quantum computer will need: the chain of reasoning from a problem to a count of qubits and hours, two worked cases, and how to read the result.

- **25.1** From algorithm to logical circuit to physical machine
- **25.2** Space–time volume
- **25.3** Case study: factoring a 2048-bit RSA integer, and how the estimate has fallen
- **25.4** Case study: a molecule of chemical interest
- **25.5** Reading a resource estimate critically


#### [Chapter 26. From NISQ to FTQC: the transition](https://mainaksh.github.io/quantum/chapter-26.html)

Where the field stands on the bridge between the two eras: the milestones in order, the megaquop regime, the roadmaps as their authors state them, what remains unsolved, and a dated snapshot.

- **26.1** Milestones in order: break-even, below threshold, logical gates, logical algorithms
- **26.2** Early fault tolerance: the megaquop regime
- **26.3** Published industrial roadmaps, stated as their authors state them
- **26.4** What remains unsolved
- **26.5** Status as of the edition date


### Part VI: Algorithms and real-world applications

What the machine is for. The algorithms, and then each field of application examined for what is proven, what is hoped for and what it would cost.


#### [Chapter 27. The algorithmic toolbox](https://mainaksh.github.io/quantum/chapter-27.html)

A small set of ideas behind every quantum speed-up: the Fourier transform, phase estimation, Shor, Grover, simulation, the unifying transformation, and an honest account of which advantages are proven and which survive.

- **27.1** The quantum Fourier transform and phase estimation
- **27.2** Shor's algorithm: period finding
- **27.3** Grover's search and amplitude amplification
- **27.4** Hamiltonian simulation: Trotter, qubitization and block encoding
- **27.5** The quantum singular value transformation: a unifying view
- **27.6** Linear systems: HHL and its caveats
- **27.7** Where speedups are proven, conjectured or absent


#### [Chapter 28. Chemistry, materials and medicine](https://mainaksh.github.io/quantum/chapter-28.html)

Simulating nature with a machine that obeys nature's own rules: what is hard for classical computers, what a quantum computer would add, and how much of the usual account survives the classical solution of its own benchmark.

- **28.1** The electronic-structure problem
- **28.2** Catalysis and nitrogen fixation: the FeMoco benchmark
- **28.3** Batteries, superconductors and strongly correlated materials
- **28.4** Drug discovery: what quantum computing changes and what it does not
- **28.5** Agriculture and crop chemistry: fertilizer and active-ingredient design


#### [Chapter 29. Cryptography and security](https://mainaksh.github.io/quantum/chapter-29.html)

The locks that will break, and the new ones already being fitted: how public-key cryptography works, what Shor's algorithm does to it, why recorded traffic is already at risk, the post-quantum standards, and quantum key distribution.

- **29.1** How RSA and elliptic-curve cryptography work
- **29.2** What Shor's algorithm breaks, and what Grover's weakens
- **29.3** Harvest now, decrypt later
- **29.4** Post-quantum cryptography and the NIST standards
- **29.5** Quantum key distribution and its limits


#### [Chapter 30. Optimisation, machine learning and finance](https://mainaksh.github.io/quantum/chapter-30.html)

The most advertised applications, examined without the advertising: what a quadratic speed-up is worth after error correction, why loading data defeats quantum machine learning, what quantum Monte Carlo would need, and what annealers have and have not shown.

- **30.1** Quadratic speedups and their overhead
- **30.2** Quantum machine learning: data loading and dequantization
- **30.3** Monte Carlo methods and derivative pricing
- **30.4** Annealing and special-purpose machines
- **30.5** A sober assessment


#### [Chapter 31. Physics, sensing and networks](https://mainaksh.github.io/quantum/chapter-31.html)

Quantum technology beyond the computer itself: simulating matter and the forces of nature, clocks and sensors that already outperform every classical instrument, networks that distribute entanglement, and the quantum processor as an accelerator beside a supercomputer.

- **31.1** Simulating quantum matter and high-energy physics
- **31.2** Quantum sensing and metrology
- **31.3** Quantum networks and distributed computing
- **31.4** Quantum computers alongside supercomputers


### Part VII: The road ahead

The open questions, the roadmaps, and how to read claims about quantum computing.


#### [Chapter 32. What comes next](https://mainaksh.github.io/quantum/chapter-32.html)

The open problems, and a checklist for reading the news: what is still unknown and what is merely unbuilt, what a million-qubit machine demands and costs, who is paying, India's National Quantum Mission, how to judge an announcement, and what a fault-tolerant world would look like.

- **32.1** The open scientific problems
- **32.2** Engineering at the scale of a million qubits
- **32.3** Economics, energy and the supply chain
- **32.4** National programmes and the global race, including India's National Quantum Mission
- **32.5** Separating claim from evidence: a reader's checklist
- **32.6** What a fault-tolerant world could look like


### Back matter

| | Title | Contents |
|---|---|---|
| [Appendix A](https://mainaksh.github.io/quantum/appendix-a.html) | Mathematics primer | Complex numbers, vectors and matrices, from the beginning: everything the mathematics boxes of this book assume, with worked examples checked by computer, and nothing beyond school arithmetic taken for granted. |
| [Appendix B](https://mainaksh.github.io/quantum/appendix-b.html) | Dirac notation and the postulates | The formal rules of quantum mechanics in one place: kets and bras, the four postulates with a worked example of each, no-cloning, Bell's inequality, density matrices and the Pauli algebra. |
| [Appendix C](https://mainaksh.github.io/quantum/appendix-c.html) | Reference tables | Constants and units, gates, noise, codes, logical operations and hardware parameters in one place, each with the chapter it comes from. |
| [Appendix D](https://mainaksh.github.io/quantum/appendix-d.html) | Timeline | From Planck's quantum in 1900 to the edition date: the physics, the algorithms, the hardware and the error correction, in order, with the chapter where each is discussed. |
| [Glossary](https://mainaksh.github.io/quantum/glossary.html) | Every term, defined once | Plain-language definitions of the technical terms of the book, in alphabetical order, each with the chapter where it is explained. |
| [References](https://mainaksh.github.io/quantum/references.html) | Sources by chapter | The original papers, books, reports and announcements behind the claims of the book, gathered from the end of every chapter and appendix. |

---

## A note on dates and sources

Quantum hardware changes quickly. The tables of platform performance, records and roadmaps describe the position in late 2026 and will age. Many results of 2025 and 2026 were reported in preprints or company announcements that had not been peer-reviewed at the edition date, and the chapters say where a claim rests on one. Every such claim carries a numbered source, and all of them are gathered on the [References](https://mainaksh.github.io/quantum/references.html) page.

## Corrections

Corrections are welcome. Write to **mainaksh@u.nus.edu** with the chapter and section number, the sentence or table entry in question, and what you believe is correct, with a source if you have one.

## How to cite

> Mainaksh NP Singh, *The Quantum Processor: From Noisy Qubits to Fault-Tolerant Machines* (edition of November 2026). https://mainaksh.github.io/quantum

```bibtex
@book{singh2026quantumprocessor,
  author  = {Singh, Mainaksh NP},
  title   = {The Quantum Processor: From Noisy Qubits to Fault-Tolerant Machines},
  year    = {2026},
  edition = {Edition of November 2026},
  url     = {https://mainaksh.github.io/quantum}
}
```

## Copyright

**Copyright © 2026 Mainaksh NP Singh. All rights reserved.**

This is a copyrighted book. It is not released under an open-source or Creative Commons licence. No part of the text, figures or tables may be copied, reproduced, republished, translated, redistributed, mirrored or used to train machine-learning models without the author's written permission.

You are welcome to read the book online, to link to any page, and to quote short passages with attribution for review, criticism or scholarship.

## Contact

**Mainaksh NP Singh**
Permissions, corrections and correspondence: **mainaksh@u.nus.edu**
