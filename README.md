# Hand-Drawn Logic Design Recognition (1985)

**Graduation Thesis · Emin · Apple II+ · 1 MHz 6502 CPU · 48 KB RAM · BASIC Interpreter**

> *"Pattern recognition is the branch of computer science that is devoted to this area of work. It is one of the specific areas of artificial intelligence."*
> — From the thesis Introduction, 1985

---

## Overview

This repository preserves a complete 1985 graduation thesis implementing a **hand-drawn digital logic circuit recognition system** on an Apple II+ personal computer — a machine with a 1 MHz MOS 6502 CPU, 48 KB of RAM, no floating-point unit, and a BASIC interpreter.

The system accepted hand-drawn logic circuit diagrams as input (entered via digitizer), performed a full image processing pipeline, recognized logic gates and flip-flops using Finite State Automaton theory, and analysed the resulting circuit — including detection of unintended (hidden) sequential behaviour. Input count per gate was unlimited.

This work predates the mainstream computer vision era by more than two decades, and independently arrived at many architectural decisions that later became standard in the field.

---

## Historical Context

| Year | Context |
|------|---------|
| 1985 | Expert systems dominant; neural networks largely theoretical |
| 1985 | No GPU acceleration; no floating-point coprocessors in consumer hardware |
| 1985 | Image processing required specialized workstations costing tens of thousands of dollars |
| 1985 | **This thesis:** full vision pipeline on an Apple II+ with 48 KB RAM |
| 1987–1993 | Second AI winter validates the hardware bottleneck this thesis already worked around |

---

## Abstract (verbatim)

> *"As it is known, pattern recognition is one of the specific areas of artificial intelligence. This subject is uncommon to most of the people, yet it attracts a lot of attention.*
>
> *This paper presents the work done on hand-drawn logic design recognition which is a subset of pattern recognition. Firstly an overview of pattern recognition is given to the reader, followed by some common methods, discussion of preprocessing methods and recognition procedures. Results of the implemented procedures are given as printed outputs. And finally the future work that is planned to be done is summarized."*

---

## System Architecture

### Hardware Platform

| Component | Specification |
|-----------|--------------|
| Computer | Apple II+ |
| CPU | MOS Technology 6502, 1 MHz |
| RAM | 48 KB |
| Input | Digitizer (graph draw program, scale = 1) |
| Output | Apple dot-matrix printer |
| Storage | Floppy disk |

### Two-Layer Software Architecture

The system was deliberately split into two execution layers based on hard performance constraints:

**Layer 1 — 6502 Machine Code (hand-written assembly)**
All pixel-level image processing was implemented in machine code because the BASIC interpreter was far too slow for these operations at the required scale:
- Noise elimination (multi-pass amplitude/frequency filter)
- Line thinning / skeletonization (Sherman's Thinning Method)
- Gap filling
- Width regularization

**Layer 2 — BASIC Interpreter**
Higher-level semantic processing, where timing requirements were relaxed:
- Primitive extraction (lines, arcs, circles)
- Line database construction
- Gate and flip-flop recognition (FSA-based)
- Circuit topology analysis
- Hidden flip-flop detection
- Output and result reporting

---

## Processing Pipeline

```
Hand-drawn circuit diagram (on paper)
        │
        │  entered via digitizer at scale=1
        ▼
┌────────────────────────────────────────────┐
│  PREPROCESSING          [Machine Code]     │
│                                            │
│  1. Noise Elimination                      │
│     - Unique point elimination             │
│       N_ip = ABS(D_{i-1} - D_i)           │
│       N_in = ABS(D_i - D_{i+1})           │
│       D_i eliminated if N_ip or N_in       │
│       > threshold-1 (max length between    │
│       points)                              │
│     - Group noise elimination              │
│       (lines shorter than threshold-2      │
│       treated as noise)                    │
│                                            │
│  2. Thinning (Sherman's Thinning Method)   │
│     - 5×3 window, neighbour-based          │
│     - Reduces lines to 1-pixel skeleton    │
│     - Center erased unless it would:       │
│       disconnect black elements, or        │
│       remove the only black element        │
│       touching non-adjacent black elements │
│                                            │
│  3. Gap Filling                            │
│     - Detects and closes breaks in lines   │
│     - Conditions: center clear,            │
│       ≥1 X-neighbour set,                  │
│       ≥1 Y-neighbour set,                  │
│       all Z-neighbours clear               │
│     - Window rotated 90° if unmet          │
│                                            │
│  4. Width Regularization (3×3 window)      │
│     - Smooths irregularly drawn lines      │
│     - Threshold n (1≤n≤9) controls         │
│       thinning vs. thickening behaviour    │
└────────────────────────────────────────────┘
        │
        ▼
┌────────────────────────────────────────────┐
│  RECOGNITION            [BASIC]            │
│                                            │
│  5. Primitive Extraction                   │
│     - Lines, arcs, circles → Line Database │
│     - Grammar-based (PDL / PLANG)          │
│                                            │
│  6. Logic Gate Recognition                 │
│     - Finite State Automaton (FSA)         │
│     - Directions of sampled data used as   │
│       string input to FSA                  │
│     - Recognizes: AND, OR, NOT, NAND,      │
│       NOR, XOR gates                       │
│     - No limitation on number of inputs    │
│                                            │
│  7. Flip-Flop Detection                    │
│     - SR, D, JK, T flip-flops              │
│                                            │
│  8. Circuit Topology                       │
│     - Net connections, signal flow         │
└────────────────────────────────────────────┘
        │
        ▼
┌────────────────────────────────────────────┐
│  ANALYSIS               [BASIC]            │
│                                            │
│  9. Hidden Flip-Flop Detection             │
│     - Identifies implicit sequential       │
│       behaviour created by feedback loops  │
│       in combinational circuits            │
│                                            │
│  10. Test Vector Generation                │
│      - Predicts output behaviour for       │
│        given input combinations            │
└────────────────────────────────────────────┘
        │
        ▼
   Printed output (Apple dot-matrix printer)
```

---

## Theoretical Foundations

### Statistical Pattern Recognition (surveyed)
- Nearest Neighbour Classification (Cover, IEEE Trans. Information Theory, 1968)
- Minimum Distance Classification

### Syntactical / Structural Pattern Recognition (adopted)

The thesis adopted a **grammar-based approach** rather than template matching or statistical methods. Each pattern is represented as a structural composition of primitives, described by formal grammar rules, then recognised by parsing the pattern structure according to syntax rules.

**PDL — Picture Description Language** (Shaw, ACM Journal, 1970):
```
s  → P | (sgs) | (~s) | SL | (/sL)
SL → s' | (sLgsL) | (~sL) | (/sL)
```
Primitives have a *tail* and *head* and can be concatenated only at these points. The grammar directs the parser and calls primitive classification routines.

**PLANG — Picture Language Schema** (Sinha, Pattern Recognition, 1983):
An extension allowing multiple appearances of the same primitive via label designators; the `/` operator indicates retracing over operands.

**FSA — Finite State Automaton** (chosen method for this project):
Directions of sampled skeletal data are encoded as a string and fed into a Nondeterministic Push-Down FSA. The automaton recognises closed shapes and their connections. Chosen over the Mitsubishi line-sensor method (which required fixed symbol size and symmetric symbols) because it imposes **no limitation on symbol dimensions or input count**.

---

## Related Work Surveyed

| Work | Method | Limitation noted |
|------|--------|-----------------|
| Mitsubishi Laboratories | Line sensor, 3-sided, local analysis | Fixed size, symmetric symbols required; no preprocessing needed |
| Fukada (1984) | Primary algorithm for logic circuit understanding | — |
| Sahiner, METU (1982) | Character recognition for Turkish text | — |
| Masini & Mohr — Mirabelle (1983) | Structural analysis of drawings | — |

The project's FSA-based approach was selected precisely because it removed the fixed-size and fixed-input-count constraints present in all surveyed prior work.

---

## Key Technical Contributions

### 1. Noise-robust preprocessing under extreme memory constraints
The preprocessing pipeline operated within 48 KB total RAM, shared among OS, program, and image buffer. Machine code implementations ran in-place with minimal intermediate storage. The noise model — high amplitude, low frequency artifacts from the digitizer — was correctly characterised and algorithmically eliminated before any recognition attempt.

### 2. Unbounded input count
Unlike all surveyed contemporary systems, this implementation imposed no limit on the number of inputs to a logic gate. Recognition operated over topological relationships in the primitive database, not over fixed pixel templates.

### 3. Grammar-based structural recognition
Using PDL/PLANG formalisms, the recogniser was robust to scale, rotation, and hand-drawing style variation — properties that template-matching systems cannot provide.

### 4. Human-in-the-loop training
Because 48 KB was insufficient for autonomous learning, the recognition knowledge base (FSA transition tables, gate geometries, primitive descriptions) was entered manually by the author. This is functionally equivalent to what modern ML engineering calls *human-in-the-loop* or *expert-guided supervised learning*.

### 5. Semantic reasoning beyond recognition
The final analysis stage identified feedback paths creating unintended sequential behaviour (hidden flip-flops) — a form of circuit semantics extraction that goes well beyond pattern classification.

---

## Why This Work Remains Noteworthy

**A. The pipeline architecture is correct and still in use.**
Denoise → skeletonize → extract primitives → structural recognition → semantic analysis is the architecture used in modern document understanding, circuit diagram parsing, and sketch recognition. It was derived here from first principles and hardware constraints, not from a literature consensus that did not yet exist.

**B. Grammar-based recognition is experiencing a renaissance.**
After a decade of being overshadowed by deep learning, formal grammar approaches to structured object recognition have returned in neurosymbolic AI, program synthesis, and LLM-guided structured prediction. The approach taken here is more aligned with 2020s research directions than with 1990s ones.

**C. The hardware constraint produced algorithmic discipline.**
The two-layer architecture (machine code for dense computation, BASIC for control logic) reflects a clear understanding of the memory hierarchy and CPU bottleneck that is still architecturally sound. Modern systems make equivalent decisions when offloading matrix operations to GPUs while running control logic on CPUs.

**D. It was built in Turkey in 1985.**
Access to advanced computing resources, international research literature, and peer community was limited. The theoretical foundations — syntactic pattern recognition, PDL, FSA-based recognition — were sourced from available academic references and applied independently to a domain (logic circuit recognition) not yet addressed in the accessible literature.

---

## Repository Contents

35 scanned pages of the original thesis (typewritten text, hand-drawn figures, Apple II printer output, digitizer-generated circuit examples):

| File(s) | Content |
|---------|---------|
| `0-Header.jpg` | Title page |
| `1-Table of Contents.jpg` | Table of contents |
| `2-Abstract.jpg` | Abstract |
| `3-Acknowledgements.jpg` | Acknowledgements |
| `4-Introduction.jpg` | Introduction to Pattern Recognition |
| `5-Common-Methods.jpg`, `6-Common-Methods-2.jpg` | Statistical methods survey |
| `7-Syntactical-Patern-Recognition.jpg` | Syntactical pattern recognition |
| `8-Picture-Description-Language.jpg`, `9-PDL-2.jpg` | PDL formalism |
| `10-Plang.jpg`, `11-Plang-2.jpg` | PLANG picture language |
| `12-Design-Preprocess.jpg` | Preprocessing design overview |
| `13-Noise-Elimination.jpg`, `14-Noise-Elimination-2.jpg` | Noise elimination algorithm |
| `15-Thinning.jpg` | Sherman's Thinning Method |
| `16-GapFilling.jpg` | Gap filling + Width regularization |
| `17-Preprocess-Examples.jpg` | Preprocessing worked examples |
| `18-Recognition.jpg` | Survey of recognition methods |
| `19-Recognition-2.jpg`, `20-Recognition-3.jpg` | FSA-based recognition design |
| `21-Desing.jpg` – `25-Design-5.jpg` | System design details |
| `26-References.jpg` | Bibliography (7 references, 1960–1984) |
| `27-Example.jpg` – `34-example-preprocess.jpg` | Digitizer input examples and preprocessing output demonstrations |

---

## References (from thesis)

- Cover, T.M., *Estimation by Nearest Neighbour Rule*, IEEE Transactions on Information Theory, Jan. 1968, pp. 50–55.
- Fukada, Youji, *A Primary Algorithm for the Understanding of Logic Circuit Diagrams*, Pattern Recognition, Vol. 17, 1, pp. 125–134, 1984.
- Sahiner, Ali Vahit, *Character Recognition System for Turkish Text Reading*, Master Thesis, METU, 1982.
- Shaw, Alan C., *Parsing of Graph-Representable Pictures*, ACM Journal, 17, 3, pp. 453–481, July 1970.
- Sinha, R.M.K., *PLANG — A Picture Language Schema for a Class of Pictures*, Pattern Recognition, 16, 4, pp. 373–383, Sep. 1983.
- Sherman, H., *A Quasi-Topological Method for the Recognition of Line Patterns*, Information Processing, Proceedings of a UNESCO Conference in Paris, Butterworths, London, 1960, p. 232.
- Masini, Gerald and Mohr, Roger, *Mirabelle, A System for Structural Analysis of Drawings*, Pattern Recognition, Vol. 16, 4, pp. 363–372, 1983.

---

## Author

**Emin** ([@emin2010dan](https://github.com/emin2010dan))
Computer Engineering Graduate, 1985, Turkey

Career following this thesis spanned four decades of Turkish computing history: network infrastructure, banking systems, internet infrastructure, computer security, and enterprise software architecture.

---

## License

Shared for historical and educational purposes. All content is the intellectual property of the author.

---

*Original work completed 1985. Archived on GitHub 2026.*

