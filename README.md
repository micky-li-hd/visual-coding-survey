<div align="center">

<!-- <img src="assets/webdev_frontier.png" width="100%" alt="Visual Coding: From Human Intent to Executable Visual Artifacts"/> -->

<h1>Visual Coding: From Human Intent to Executable Visual Artifacts</h1>

<p>
  <b>A survey of generating, editing, and verifying visual artifacts with code</b>
</p>

<p>
  <!-- TODO: replace each "#" with the real link -->
  <a href="#"><img src="https://img.shields.io/badge/Paper-arXiv-B31B1B?style=for-the-badge&logo=arxiv&logoColor=white" alt="arXiv"/></a>
  <a href="#"><img src="https://img.shields.io/badge/Paper-PDF-8C1B13?style=for-the-badge&logo=adobeacrobatreader&logoColor=white" alt="Paper PDF"/></a>
  <a href="#"><img src="https://img.shields.io/badge/Project-Website-2563EB?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Project Website"/></a>
</p>

<p>
  <a href="#introduction">Introduction</a> •
  <a href="#foundation-visual-programs-and-authoring-capabilities">Foundation</a> •
  <a href="#evolution-from-program-induction-to-visual-coding-agents">Evolution</a> •
  <a href="#harness-executable-environments-and-visual-feedback">Harness</a> •
  <a href="#optimization-learning-visual-programs-and-editing-policies">Optimization</a> •
  <a href="#application-visual-coding-across-artifact-domains">Application</a> •
  <a href="#frontier-generalization-reliability-efficiency-and-human-control">Frontier</a>
</p>

<sub>Continuously updated · Community contributions are welcome</sub>

<p>
  <b>⭐ If you find this GitHub useful, please cite the BibTeX below.</b>
</p>

</div>

---

## Citation

If you find this repository useful, please cite:

```bibtex
@article{visualcodesurvey2026,
  year    = 2026,
  author  = {Visual-Code-Survey Team},
  title   = {Visual Coding: From Human Intent to Executable Visual Artifacts},
  journal = {Preprint}
}
```

---

## News
- **[2026/12]** 📄 The survey *Visual Coding: From Human Intent to Executable Visual Artifacts* is available in [`paper/`](paper/visual-coding-survey.pdf).
- **[2026/12]** 🙌 Contributions are welcome via issues and pull requests.

<div align="center">
<img src="assets/webdev_frontier.png" width="90%" alt="Web-development coding frontier"/>
<br>
<em>Web-development coding frontier: ranks 13–2 span 1737–1818 Elo along the ridge, while GPT-6.3 Astra opens a +131 Elo summit lead (1949 ± 21); vertical elevation maps Elo (1700–1950) (<a href="https://arena.ai/leaderboard/code/webdev">Code Arena WebDev Overall</a>, 15 Dec 2026).</em>
</div>

---

## Introduction

Human visual intent takes many forms — a natural-language brief, a sketch, a reference screenshot, a data table, or an existing design — yet turning that intent into a finished visual artifact demands more than synthesizing convincing pixels. **Visual coding** realizes this intent by generating, editing, and verifying explicit representations — HTML/CSS/JavaScript, plotting scripts, SVG, TikZ, CAD feature sequences, procedural 3D scripts, animation programs, or native document object models — whose execution produces the target visual artifact. Programs expose explicit objects, parameters, and dependencies, while renderers and interactive environments make their consequences directly observable.

Over the past decade, visual coding has expanded rapidly along several fronts at once: from screenshot-to-interface systems and graphics-program induction, to domain-specific representations, multimodal foundation models, and agentic frameworks with planning, tool use, execution, visual inspection, and iterative repair. This rapid expansion creates an attribution problem: an improvement reported as stronger visual coding may stem from a better model, a more expressive representation, richer input context, more informative runtime observations, or a larger search budget.

> [!IMPORTANT]
> **Visual coding depends on the joint design of a learned policy, an executable representation, and a runtime that observes and revises its consequences.**

| Learned Policy | Executable Representation | Runtime Harness |
|:---|:---|:---|
| Translates human intent into program constructions and edits | Determines the controllable units and dependencies through which that intent is expressed | Executes the program, gathers visual or structural evidence, and guides subsequent decisions |

<div align="center">
<img src="assets/overview.png" width="95%" alt="Visual coding as a coupled policy-representation-runtime system"/>
<br>
<em><b>Figure 1.</b> Visual coding as a coupled <b>policy</b>–<b>representation</b>–<b>runtime</b> system. Task feedback supports refining the current artifact, while retrieved examples and curated experience support later tasks.</em>
</div>

---

## Table of Contents

<details open>
<summary><b>Explore the survey</b></summary>

- [Foundation: Visual Programs and Authoring Capabilities](#foundation-visual-programs-and-authoring-capabilities)
- [Evolution: From Program Induction to Visual Coding Agents](#evolution-from-program-induction-to-visual-coding-agents)
  - [Specialized Program Inference: Recovering Structure and Learning Construction Languages](#specialized-program-inference-recovering-structure-and-learning-construction-languages)
  - [Multimodal Translation: Connecting Visual Semantics with Programming Knowledge](#multimodal-translation-connecting-visual-semantics-with-programming-knowledge)
  - [Execution-Guided Authoring: Maintaining and Revising Visual Artifacts](#execution-guided-authoring-maintaining-and-revising-visual-artifacts)
- [Harness: Executable Environments and Visual Feedback](#harness-executable-environments-and-visual-feedback)
  - [Workflows: Direct Construction, Plan–Execute, and Branching Search](#workflows-direct-construction-planexecute-and-branching-search)
  - [Context and State: Source, Visual Evidence, and Persistent Experience](#context-and-state-source-visual-evidence-and-persistent-experience)
  - [Tools and Representation Interfaces](#tools-and-representation-interfaces)
  - [Orchestration: Decomposition, Dependencies, and Coordinated Roles](#orchestration-decomposition-dependencies-and-coordinated-roles)
  - [Validation Gates and Recovery](#validation-gates-and-recovery)
  - [Verification: Targets, Observations, Critics, and Stopping](#verification-targets-observations-critics-and-stopping)
- [Optimization: Learning Visual Programs and Editing Policies](#optimization-learning-visual-programs-and-editing-policies)
  - [Architectural and Representation Choices](#architectural-and-representation-choices)
  - [Data and Executable Environment Synthesis](#data-and-executable-environment-synthesis)
  - [Pretraining, Multimodal Alignment, and Mixtures](#pretraining-multimodal-alignment-and-mixtures)
  - [Supervised Instruction, Editing, and Correction Training](#supervised-instruction-editing-and-correction-training)
  - [Preference, Reward, and Reinforcement Learning](#preference-reward-and-reinforcement-learning)
  - [Distillation and Reusable Abstractions](#distillation-and-reusable-abstractions)
  - [Experience and Continual Adaptation](#experience-and-continual-adaptation)
- [Application: Visual Coding across Artifact Domains](#application-visual-coding-across-artifact-domains)
  - [Web Interfaces: From Page Reconstruction to Interactive Projects](#web-interfaces-from-page-reconstruction-to-interactive-projects)
  - [Scientific Visualization: Data, Encodings, and Iterative Explanation](#scientific-visualization-data-encodings-and-iterative-explanation)
  - [Structured Graphics: SVG, Diagrams, and Scientific Figures](#structured-graphics-svg-diagrams-and-scientific-figures)
  - [CAD and Procedural Scenes: Geometry, Constraints, and Observations](#cad-and-procedural-scenes-geometry-constraints-and-observations)
  - [Animation, Games, and Interactive Explanations](#animation-games-and-interactive-explanations)
  - [Documents and Design: Content, Composition, and Native Editing](#documents-and-design-content-composition-and-native-editing)
  - [Benchmarks and Reusable Resources](#benchmarks-and-reusable-resources)
- [Frontier: Generalization, Reliability, Efficiency, and Human Control](#frontier-generalization-reliability-efficiency-and-human-control)

</details>

---

## Foundation: Visual Programs and Authoring Capabilities

<div align="center">
<img src="assets/sec2_foundations.png" width="90%" alt="Three visual-authoring capabilities"/>
<br>
<em><b>Section figure.</b> Three complementary visual-authoring capabilities: <b>constructing</b> an executable artifact, <b>editing</b> a requested property while preserving other requirements, and producing <b>behavior</b> across actions or time.</em>
</div>

<br>

We formalize a **visual program** as an explicit construction whose execution materially produces the target artifact, $s=\mathcal{E}(p,a;e)$, and organize visual authoring into **three complementary capabilities** by the obligation each places on the resulting artifact:

| Capability | Task | Requirement |
|:---:|:---|:---|
| **Construction** | Produce a visual program from a description, reference, or data | The construction must capture useful relationships rather than only a close surface appearance |
| **Editing** | Apply a requested change to an existing state | The new artifact must satisfy the new instruction while retaining relevant properties of the previous state |
| **Behavior** | Construct and maintain state transitions in interactive and temporal artifacts | The artifact must respond to actions and preserve temporal relations across every state transition |

Visual coding is further separated from three neighboring activities — **direct raster generation**, **general code generation**, and **GUI operation** — by requiring a program or structured construction that materially creates or modifies the task-defining visual artifact.

<div align="center">
<img src="assets/sec2_boundaries.png" width="90%" alt="Visual coding and neighboring tasks"/>
<br>
<em><b>Section figure.</b> Visual coding and neighboring tasks: raster generation may supply assets, general code generation supplies executable behavior, and GUI operation may provide visual observations and actions.</em>
</div>

---

## Evolution: From Program Induction to Visual Coding Agents

<div align="center">
<img src="assets/sec3_evolution.png" width="95%" alt="Evolution of SVG visual coding across four model families"/>
<br>
<em><b>Section figure.</b> Evolution of SVG visual coding across four model families on a shared animation prompt ("a pelican riding a bicycle"): rendered stills from 39 models — GPT (13), Claude (9), Gemini (9), and Qwen (8).</em>
</div>

### Specialized Program Inference: Recovering Structure and Learning Construction Languages

- **`2017`** pix2code: Generating Code from a Graphical User Interface Screenshot. [[paper](https://arxiv.org/abs/1705.07962)]
- **`2017`** Learning to Infer Graphics Programs from Hand-Drawn Images. [[paper](https://arxiv.org/abs/1707.09627)]
- **`2020`** DreamCoder: Growing generalizable, interpretable knowledge with wake-sleep Bayesian program learning. [[paper](https://arxiv.org/abs/2006.08381)]
- **`2020`** ShapeAssembly: Learning to Generate Programs for 3D Shape Structure Synthesis. [[paper](https://arxiv.org/abs/2009.08026)]
- **`2020`** Differentiable vector graphics rasterization for editing and learning. [[paper](http://dx.doi.org/10.1145/3414685.3417871)]
- **`2021`** DeepCAD: A Deep Generative Network for Computer-Aided Design Models. [[paper](https://arxiv.org/abs/2105.09492)]

### Multimodal Translation: Connecting Visual Semantics with Programming Knowledge

- **`2024`** DeTikZify: Synthesizing Graphics Programs for Scientific Figures and Sketches with TikZ. [[paper](https://arxiv.org/abs/2405.15306)]
- **`2025`** VisCodex: Unified Multimodal Code Generation via Merging Vision and Coding Models. [[paper](https://arxiv.org/abs/2508.09945)]
- **`2025`** StarVector: Generating Scalable Vector Graphics Code from Images and Text. [[paper](https://arxiv.org/abs/2312.11556)]
- **`2026`** VisCoder2: Building Multi-Language Visualization Coding Agents. [[paper](https://arxiv.org/abs/2510.23642)]

### Execution-Guided Authoring: Maintaining and Revising Visual Artifacts

- **`2024`** SceneCraft: An LLM Agent for Synthesizing 3D Scene as Blender Code. [[paper](https://arxiv.org/abs/2403.01248)]
- **`2024`** BlenderAlchemy: Editing 3D Graphics with Vision-Language Models. [[paper](https://arxiv.org/abs/2404.17672)]
- **`2024`** MatPlotAgent: Method and Evaluation for LLM-Based Agentic Scientific Data Visualization. [[paper](https://arxiv.org/abs/2402.11453)]
- **`2025`** CAD-Assistant: Tool-Augmented VLLMs as Generic CAD Task Solvers. [[paper](https://arxiv.org/abs/2412.13810)]
- **`2025`** WebVIA: A Web-based Vision-Language Agentic Framework for Interactive and Verifiable UI-to-Code Generation. [[paper](https://arxiv.org/abs/2511.06251)]
- **`2026`** SLIDEFORGE: An LLM Agent for Controllable Editing of Slides as Structured Artifacts. [[paper](https://arxiv.org/abs/2609.03109)]

---

## Harness: Executable Environments and Visual Feedback

<div align="center">
<img src="assets/sec4_harness.png" width="92%" alt="Six functions of a visual authoring runtime"/>
<br>
<em><b>Section figure.</b> Six functions of a visual authoring runtime around a construction–observation–revision loop.</em>
</div>

### Workflows: Direct Construction, Plan–Execute, and Branching Search

**Direct Construction and Serial Feedback**
- **`2017`** pix2code: Generating Code from a Graphical User Interface Screenshot. [[paper](https://arxiv.org/abs/1705.07962)]
- **`2024`** MatPlotAgent: Method and Evaluation for LLM-Based Agentic Scientific Data Visualization. [[paper](https://arxiv.org/abs/2402.11453)]
- **`2025`** StarVector: Generating Scalable Vector Graphics Code from Images and Text. [[paper](https://arxiv.org/abs/2312.11556)]
- **`2026`** Rendering-in-the-Loop: An Execution-Driven Agent for Interactive Web Development. [[paper](https://arxiv.org/abs/2609.02088)]
- **`2026`** Vision-as-Inverse-Graphics Agent via Interleaved Multimodal Reasoning. [[paper](https://arxiv.org/abs/2601.11109)]

**Plan–Execute Workflows**
- **`2023`** LIDA: A Tool for Automatic Generation of Grammar-Agnostic Visualizations and Infographics using Large Language Models. [[paper](https://arxiv.org/abs/2303.02927)]
- **`2026`** Thinking in Blender: Staged Executable Inverse Graphics with Vision-Language Models. [[paper](https://arxiv.org/abs/2606.02580)]
- **`2026`** DesignAsCode: Bridging Structural Editability and Visual Fidelity in Graphic Design Generation. [[paper](https://arxiv.org/abs/2602.17690)]

**Branching and Commitment**
- **`2024`** DeTikZify: Synthesizing Graphics Programs for Scientific Figures and Sketches with TikZ. [[paper](https://arxiv.org/abs/2405.15306)]
- **`2024`** BlenderAlchemy: Editing 3D Graphics with Vision-Language Models. [[paper](https://arxiv.org/abs/2404.17672)]
- **`2025`** BlenderGym: Benchmarking Foundational Model Systems for Graphics Editing. [[paper](https://arxiv.org/abs/2504.01786)]

### Context and State: Source, Visual Evidence, and Persistent Experience

**Source and Assets as Recoverable State**
- **`2024`** BlenderAlchemy: Editing 3D Graphics with Vision-Language Models. [[paper](https://arxiv.org/abs/2404.17672)]
- **`2025`** LL3M: Large Language 3D Modelers. [[paper](https://arxiv.org/abs/2508.08228)]
- **`2026`** SLIDEFORGE: An LLM Agent for Controllable Editing of Slides as Structured Artifacts. [[paper](https://arxiv.org/abs/2609.03109)]

**Visual Evidence Must Retain Its Provenance**
- **`2026`** Procedura: Agentic 3D Modeling with Procedural Control. [[paper](https://arxiv.org/abs/2608.26238)]
- **`2026`** Vision-as-Inverse-Graphics Agent via Interleaved Multimodal Reasoning. [[paper](https://arxiv.org/abs/2601.11109)]

**Within-Task Continuity and Cross-Task Memory**
- **`2024`** SceneCraft: An LLM Agent for Synthesizing 3D Scene as Blender Code. [[paper](https://arxiv.org/abs/2403.01248)]
- **`2026`** ManimAgent: Self-Evolving Multimodal Agents for Visual Education. [[paper](https://arxiv.org/abs/2606.30296)]
- **`2026`** ChartEditBench: Evaluating Grounded Multi-Turn Chart Editing in Multimodal Language Models. [[paper](https://arxiv.org/abs/2602.15758)]

### Tools and Representation Interfaces

**Observation Interfaces Determine What Can Be Diagnosed**
- **`2023`** LIDA: A Tool for Automatic Generation of Grammar-Agnostic Visualizations and Infographics using Large Language Models. [[paper](https://arxiv.org/abs/2303.02927)]
- **`2024`** MatPlotAgent: Method and Evaluation for LLM-Based Agentic Scientific Data Visualization. [[paper](https://arxiv.org/abs/2402.11453)]
- **`2025`** WebVIA: A Web-based Vision-Language Agentic Framework for Interactive and Verifiable UI-to-Code Generation. [[paper](https://arxiv.org/abs/2511.06251)]
- **`2026`** Rendering-in-the-Loop: An Execution-Driven Agent for Interactive Web Development. [[paper](https://arxiv.org/abs/2609.02088)]

**Representation Interfaces Redistribute Reasoning**
- **`2020`** Differentiable vector graphics rasterization for editing and learning. [[paper](http://dx.doi.org/10.1145/3414685.3417871)]
- **`2024`** DeTikZify: Synthesizing Graphics Programs for Scientific Figures and Sketches with TikZ. [[paper](https://arxiv.org/abs/2405.15306)]
- **`2024`** SceneCraft: An LLM Agent for Synthesizing 3D Scene as Blender Code. [[paper](https://arxiv.org/abs/2403.01248)]
- **`2025`** CAD-Assistant: Tool-Augmented VLLMs as Generic CAD Task Solvers. [[paper](https://arxiv.org/abs/2412.13810)]
- **`2025`** StarVector: Generating Scalable Vector Graphics Code from Images and Text. [[paper](https://arxiv.org/abs/2312.11556)]
- **`2026`** CADSmith: Multi-Agent CAD Generation with Programmatic Geometric Validation. [[paper](https://arxiv.org/abs/2603.26512)]
- **`2026`** Procedura: Agentic 3D Modeling with Procedural Control. [[paper](https://arxiv.org/abs/2608.26238)]
- **`2026`** aDSL: Agentic 3D Creation via Joint Agent-Program Design. [[paper](https://arxiv.org/abs/2608.17975)]

**Document and Animation Interfaces**
- **`2026`** SeaSlides: Semantic Abstraction Layer for Agentic Slide Generation. [[paper](https://arxiv.org/abs/2608.03298)]
- **`2026`** See Before You Code: Learning Visual Priors for Spatially Aware Educational Animation Generation. [[paper](https://arxiv.org/abs/2605.15585)]
- **`2026`** SLIDEFORGE: An LLM Agent for Controllable Editing of Slides as Structured Artifacts. [[paper](https://arxiv.org/abs/2609.03109)]

### Orchestration: Decomposition, Dependencies, and Coordinated Roles

**Decompose by Dependencies and Corrective Authority**
- **`2026`** Thinking in Blender: Staged Executable Inverse Graphics with Vision-Language Models. [[paper](https://arxiv.org/abs/2606.02580)]
- **`2026`** Procedura: Agentic 3D Modeling with Procedural Control. [[paper](https://arxiv.org/abs/2608.26238)]
- **`2026`** DeepPresenter: Environment-Grounded Reflection for Agentic Presentation Generation. [[paper](https://arxiv.org/abs/2602.22839)]

**Separate Complementary Evidence Channels**
- **`2025`** METAL: A Multi-Agent Framework for Chart Generation with Test-Time Scaling. [[paper](https://arxiv.org/abs/2502.17651)]
- **`2025`** LL3M: Large Language 3D Modelers. [[paper](https://arxiv.org/abs/2508.08228)]
- **`2026`** CADSmith: Multi-Agent CAD Generation with Programmatic Geometric Validation. [[paper](https://arxiv.org/abs/2603.26512)]

**Coordinate through Inspectable Artifacts**
- **`2026`** Rendering-in-the-Loop: An Execution-Driven Agent for Interactive Web Development. [[paper](https://arxiv.org/abs/2609.02088)]

### Validation Gates and Recovery

**Gate Execution before Spending Visual Judgment**
- **`2026`** CADSmith: Multi-Agent CAD Generation with Programmatic Geometric Validation. [[paper](https://arxiv.org/abs/2603.26512)]
- **`2026`** SeaSlides: Semantic Abstraction Layer for Agentic Slide Generation. [[paper](https://arxiv.org/abs/2608.03298)]
- **`2026`** Procedura: Agentic 3D Modeling with Procedural Control. [[paper](https://arxiv.org/abs/2608.26238)]
- **`2026`** Text-to-CAD Evaluation with CADTests. [[paper](https://arxiv.org/abs/2605.07807)]

**Checkpoints and Rollback Preserve Useful Progress**
- **`2024`** BlenderAlchemy: Editing 3D Graphics with Vision-Language Models. [[paper](https://arxiv.org/abs/2404.17672)]
- **`2026`** Rendering-in-the-Loop: An Execution-Driven Agent for Interactive Web Development. [[paper](https://arxiv.org/abs/2609.02088)]
- **`2026`** ChartEditBench: Evaluating Grounded Multi-Turn Chart Editing in Multimodal Language Models. [[paper](https://arxiv.org/abs/2602.15758)]
- **`2026`** Vision-as-Inverse-Graphics Agent via Interleaved Multimodal Reasoning. [[paper](https://arxiv.org/abs/2601.11109)]

### Verification: Targets, Observations, Critics, and Stopping

**Define What Evidence Is Intended to Verify**
- **`2025`** Design2Code: Benchmarking Multimodal Code Generation for Automated Front-End Engineering. [[paper](https://arxiv.org/abs/2403.03163)]
- **`2025`** ChartMimic: Evaluating LMM's Cross-Modal Reasoning Capability via Chart-to-Code Generation. [[paper](https://arxiv.org/abs/2406.09961)]
- **`2025`** ArtifactsBench: Bridging the Visual-Interactive Gap in LLM Code Generation Evaluation. [[paper](https://arxiv.org/abs/2507.04952)]
- **`2026`** Rendering-in-the-Loop: An Execution-Driven Agent for Interactive Web Development. [[paper](https://arxiv.org/abs/2609.02088)]
- **`2026`** Animation2Code: Evaluating Temporal Visual Reasoning in Video-to-Code Generation. [[paper](https://arxiv.org/abs/2606.28593)]
- **`2026`** MT-Web2Code: Benchmarking Coding Agents on Multi-Turn Regional Reconstruction and Localized Modification. [[paper](https://arxiv.org/abs/2608.03474)]
- **`2026`** SLIDEFORGE: An LLM Agent for Controllable Editing of Slides as Structured Artifacts. [[paper](https://arxiv.org/abs/2609.03109)]

**Observation Selection Is Part of Verification**
- **`2025`** CAD-Assistant: Tool-Augmented VLLMs as Generic CAD Task Solvers. [[paper](https://arxiv.org/abs/2412.13810)]
- **`2026`** Procedura: Agentic 3D Modeling with Procedural Control. [[paper](https://arxiv.org/abs/2608.26238)]
- **`2026`** Vision-as-Inverse-Graphics Agent via Interleaved Multimodal Reasoning. [[paper](https://arxiv.org/abs/2601.11109)]

**Critics Must Produce Usable Correction Signals**
- **`2024`** BlenderAlchemy: Editing 3D Graphics with Vision-Language Models. [[paper](https://arxiv.org/abs/2404.17672)]
- **`2025`** METAL: A Multi-Agent Framework for Chart Generation with Test-Time Scaling. [[paper](https://arxiv.org/abs/2502.17651)]
- **`2026`** DesignAsCode: Bridging Structural Editability and Visual Fidelity in Graphic Design Generation. [[paper](https://arxiv.org/abs/2602.17690)]
- **`2026`** Imperfect Visual Verification for Code Edition : A Case Study on TikZ. [[paper](https://arxiv.org/abs/2606.15693)]

**Decide When to Inspect Again, Revise, or Stop**
- **`2025`** BlenderGym: Benchmarking Foundational Model Systems for Graphics Editing. [[paper](https://arxiv.org/abs/2504.01786)]
- **`2026`** IterCAD: Iterative Program Repair for CAD Code Generation from Orthographic Views. [[paper](https://arxiv.org/abs/2608.24020)]

---

## Optimization: Learning Visual Programs and Editing Policies

<div align="center">
<img src="assets/sec5_optimization.png" width="92%" alt="Learning visual programs and editing policies"/>
<br>
<em><b>Section figure.</b> Learning visual programs and editing policies: executable data, visual–code alignment, initial generation, correction, and outcome-based learning provide different supervision.</em>
</div>

### Architectural and Representation Choices

- **`2017`** pix2code: Generating Code from a Graphical User Interface Screenshot. [[paper](https://arxiv.org/abs/1705.07962)]
- **`2017`** Learning to Infer Graphics Programs from Hand-Drawn Images. [[paper](https://arxiv.org/abs/1707.09627)]
- **`2020`** ShapeAssembly: Learning to Generate Programs for 3D Shape Structure Synthesis. [[paper](https://arxiv.org/abs/2009.08026)]
- **`2020`** Differentiable vector graphics rasterization for editing and learning. [[paper](http://dx.doi.org/10.1145/3414685.3417871)]
- **`2021`** DeepCAD: A Deep Generative Network for Computer-Aided Design Models. [[paper](https://arxiv.org/abs/2105.09492)]
- **`2024`** DeTikZify: Synthesizing Graphics Programs for Scientific Figures and Sketches with TikZ. [[paper](https://arxiv.org/abs/2405.15306)]
- **`2025`** StarVector: Generating Scalable Vector Graphics Code from Images and Text. [[paper](https://arxiv.org/abs/2312.11556)]
- **`2026`** Thinking in Blender: Staged Executable Inverse Graphics with Vision-Language Models. [[paper](https://arxiv.org/abs/2606.02580)]
- **`2026`** aDSL: Agentic 3D Creation via Joint Agent-Program Design. [[paper](https://arxiv.org/abs/2608.17975)]

### Data and Executable Environment Synthesis

- **`2017`** pix2code: Generating Code from a Graphical User Interface Screenshot. [[paper](https://arxiv.org/abs/1705.07962)]
- **`2023`** Infinite Photorealistic Worlds using Procedural Generation. [[paper](https://arxiv.org/abs/2306.09310)]
- **`2024`** DeTikZify: Synthesizing Graphics Programs for Scientific Figures and Sketches with TikZ. [[paper](https://arxiv.org/abs/2405.15306)]
- **`2025`** Learning Only with Images: Visual Reinforcement Learning with Reasoning, Rendering, and Visual Feedback. [[paper](https://arxiv.org/abs/2507.20766)]
- **`2025`** VisCodex: Unified Multimodal Code Generation via Merging Vision and Coding Models. [[paper](https://arxiv.org/abs/2508.09945)]
- **`2025`** StarVector: Generating Scalable Vector Graphics Code from Images and Text. [[paper](https://arxiv.org/abs/2312.11556)]
- **`2025`** WebVIA: A Web-based Vision-Language Agentic Framework for Interactive and Verifiable UI-to-Code Generation. [[paper](https://arxiv.org/abs/2511.06251)]
- **`2026`** VisCoder2: Building Multi-Language Visualization Coding Agents. [[paper](https://arxiv.org/abs/2510.23642)]
- **`2026`** MM-ReCoder: Advancing Chart-to-Code Generation with Reinforcement Learning and Self-Correction. [[paper](https://arxiv.org/abs/2604.01600)]
- **`2026`** IterCAD: Iterative Program Repair for CAD Code Generation from Orthographic Views. [[paper](https://arxiv.org/abs/2608.24020)]

### Pretraining, Multimodal Alignment, and Mixtures

- **`2020`** ShapeAssembly: Learning to Generate Programs for 3D Shape Structure Synthesis. [[paper](https://arxiv.org/abs/2009.08026)]
- **`2021`** DeepCAD: A Deep Generative Network for Computer-Aided Design Models. [[paper](https://arxiv.org/abs/2105.09492)]
- **`2024`** DeTikZify: Synthesizing Graphics Programs for Scientific Figures and Sketches with TikZ. [[paper](https://arxiv.org/abs/2405.15306)]
- **`2025`** VisCodex: Unified Multimodal Code Generation via Merging Vision and Coding Models. [[paper](https://arxiv.org/abs/2508.09945)]
- **`2025`** StarVector: Generating Scalable Vector Graphics Code from Images and Text. [[paper](https://arxiv.org/abs/2312.11556)]
- **`2026`** VisCoder2: Building Multi-Language Visualization Coding Agents. [[paper](https://arxiv.org/abs/2510.23642)]

### Supervised Instruction, Editing, and Correction Training

- **`2025`** WebVIA: A Web-based Vision-Language Agentic Framework for Interactive and Verifiable UI-to-Code Generation. [[paper](https://arxiv.org/abs/2511.06251)]
- **`2026`** See Before You Code: Learning Visual Priors for Spatially Aware Educational Animation Generation. [[paper](https://arxiv.org/abs/2605.15585)]
- **`2026`** DesignAsCode: Bridging Structural Editability and Visual Fidelity in Graphic Design Generation. [[paper](https://arxiv.org/abs/2602.17690)]
- **`2026`** MM-ReCoder: Advancing Chart-to-Code Generation with Reinforcement Learning and Self-Correction. [[paper](https://arxiv.org/abs/2604.01600)]
- **`2026`** IterCAD: Iterative Program Repair for CAD Code Generation from Orthographic Views. [[paper](https://arxiv.org/abs/2608.24020)]

### Preference, Reward, and Reinforcement Learning

- **`2024`** BlenderAlchemy: Editing 3D Graphics with Vision-Language Models. [[paper](https://arxiv.org/abs/2404.17672)]
- **`2025`** Learning Only with Images: Visual Reinforcement Learning with Reasoning, Rendering, and Visual Feedback. [[paper](https://arxiv.org/abs/2507.20766)]
- **`2025`** UI2Code<sup>N</sup>: UI-to-Code Generation as Interactive Visual Optimization. [[paper](https://arxiv.org/abs/2511.08195)]
- **`2026`** Training and Agentic Inference Strategies for LLM-based Manim Animation Generation. [[paper](https://arxiv.org/abs/2604.18364)]
- **`2026`** MM-ReCoder: Advancing Chart-to-Code Generation with Reinforcement Learning and Self-Correction. [[paper](https://arxiv.org/abs/2604.01600)]
- **`2026`** IntroSVG: Learning from Rendering Feedback for Text-to-SVG Generation via an Introspective Generator-Critic Framework. [[paper](https://arxiv.org/abs/2603.09312)]
- **`2026`** IterCAD: Iterative Program Repair for CAD Code Generation from Orthographic Views. [[paper](https://arxiv.org/abs/2608.24020)]

### Distillation and Reusable Abstractions

- **`2020`** DreamCoder: Growing generalizable, interpretable knowledge with wake-sleep Bayesian program learning. [[paper](https://arxiv.org/abs/2006.08381)]
- **`2024`** SceneCraft: An LLM Agent for Synthesizing 3D Scene as Blender Code. [[paper](https://arxiv.org/abs/2403.01248)]
- **`2025`** WebVIA: A Web-based Vision-Language Agentic Framework for Interactive and Verifiable UI-to-Code Generation. [[paper](https://arxiv.org/abs/2511.06251)]
- **`2026`** DesignAsCode: Bridging Structural Editability and Visual Fidelity in Graphic Design Generation. [[paper](https://arxiv.org/abs/2602.17690)]
- **`2026`** MM-ReCoder: Advancing Chart-to-Code Generation with Reinforcement Learning and Self-Correction. [[paper](https://arxiv.org/abs/2604.01600)]
- **`2026`** aDSL: Agentic 3D Creation via Joint Agent-Program Design. [[paper](https://arxiv.org/abs/2608.17975)]

### Experience and Continual Adaptation

- **`2020`** DreamCoder: Growing generalizable, interpretable knowledge with wake-sleep Bayesian program learning. [[paper](https://arxiv.org/abs/2006.08381)]
- **`2024`** SceneCraft: An LLM Agent for Synthesizing 3D Scene as Blender Code. [[paper](https://arxiv.org/abs/2403.01248)]
- **`2026`** ManimAgent: Self-Evolving Multimodal Agents for Visual Education. [[paper](https://arxiv.org/abs/2606.30296)]

---

## Application: Visual Coding across Artifact Domains

<div align="center">
<img src="assets/sec6_applications.png" width="95%" alt="Six artifact domains"/>
<br>
<em><b>Section figure.</b> Six artifact domains and their program–operation–evidence interfaces.</em>
</div>

### Web Interfaces: From Page Reconstruction to Interactive Projects

**Recovering Layout and Implementation Structure**
- **`2017`** pix2code: Generating Code from a Graphical User Interface Screenshot. [[paper](https://arxiv.org/abs/1705.07962)]
- **`2025`** DesignCoder: Hierarchy-Aware and Self-Correcting UI Code Generation with Large Language Models. [[paper](https://arxiv.org/abs/2506.13663)]
- **`2025`** Design2Code: Benchmarking Multimodal Code Generation for Automated Front-End Engineering. [[paper](https://arxiv.org/abs/2403.03163)]
- **`2026`** MT-Web2Code: Benchmarking Coding Agents on Multi-Turn Regional Reconstruction and Localized Modification. [[paper](https://arxiv.org/abs/2608.03474)]

**Making Interaction Observable**
- **`2025`** WebGen-Agent: Enhancing Interactive Website Generation with Multi-Level Feedback and Step-Level Reinforcement Learning. [[paper](https://arxiv.org/abs/2509.22644)]
- **`2025`** WebVIA: A Web-based Vision-Language Agentic Framework for Interactive and Verifiable UI-to-Code Generation. [[paper](https://arxiv.org/abs/2511.06251)]
- **`2025`** UI2Code<sup>N</sup>: UI-to-Code Generation as Interactive Visual Optimization. [[paper](https://arxiv.org/abs/2511.08195)]
- **`2026`** Rendering-in-the-Loop: An Execution-Driven Agent for Interactive Web Development. [[paper](https://arxiv.org/abs/2609.02088)]
- **`2026`** InteractWeb-Bench: Can Multimodal Agent Escape Blind Execution in Interactive Website Generation?. [[paper](https://arxiv.org/abs/2604.27419)]
- **`2026`** FronTalk: Benchmarking Front-End Development as Conversational Code Generation with Multi-Modal Feedback. [[paper](https://arxiv.org/abs/2601.04203)]

**Repairing Deployed Visual Behavior**
- **`2024`** DesignRepair: Dual-Stream Design Guideline-Aware Frontend Repair with Large Language Models. [[paper](https://arxiv.org/abs/2411.01606)]
- **`2025`** Seeing is Fixing: Cross-Modal Reasoning with Multimodal LLMs for Visual Software Issue Fixing. [[paper](https://arxiv.org/abs/2506.16136)]
- **`2026`** FailureMem: A Failure-Aware Multimodal Framework for Autonomous Software Repair. [[paper](https://arxiv.org/abs/2603.17826)]
- **`2026`** SVRepair: Structured Visual Reasoning for Automated Program Repair. [[paper](https://arxiv.org/abs/2602.06090)]
- **`2026`** VisualRepair: Dynamic Tool Calling and Region Focusing for Visual Software Issue Repair. [[paper](https://arxiv.org/abs/2607.14075)]

### Scientific Visualization: Data, Encodings, and Iterative Explanation

**Constructing a Visualization from a Question**
- **`2017`** Vega-Lite: A Grammar of Interactive Graphics. [[paper](http://dx.doi.org/10.1109/TVCG.2016.2599030)]
- **`2023`** LIDA: A Tool for Automatic Generation of Grammar-Agnostic Visualizations and Infographics using Large Language Models. [[paper](https://arxiv.org/abs/2303.02927)]
- **`2024`** MatPlotAgent: Method and Evaluation for LLM-Based Agentic Scientific Data Visualization. [[paper](https://arxiv.org/abs/2402.11453)]
- **`2025`** PlotGen: Multi-Agent LLM-based Scientific Data Visualization via Multimodal Feedback. [[paper](https://arxiv.org/abs/2502.00988)]
- **`2025`** METAL: A Multi-Agent Framework for Chart Generation with Test-Time Scaling. [[paper](https://arxiv.org/abs/2502.17651)]
- **`2026`** VisCoder2: Building Multi-Language Visualization Coding Agents. [[paper](https://arxiv.org/abs/2510.23642)]

**Reconstruction, Repair, and Conversational Refinement**
- **`2025`** Improved Iterative Refinement for Chart-to-Code Generation via Structured Instruction. [[paper](https://arxiv.org/abs/2506.14837)]
- **`2025`** ChartMimic: Evaluating LMM's Cross-Modal Reasoning Capability via Chart-to-Code Generation. [[paper](https://arxiv.org/abs/2406.09961)]
- **`2026`** ViCo: Visual-oriented Coding with Self-Reflection for Chart Replication. [[paper](https://arxiv.org/abs/2609.16014)]
- **`2026`** ChartEditBench: Evaluating Grounded Multi-Turn Chart Editing in Multimodal Language Models. [[paper](https://arxiv.org/abs/2602.15758)]
- **`2026`** VisEditBench: Can Vision-Language Models Edit Visualization Code from Multimodal Feedback?. [[paper](https://arxiv.org/abs/2608.10408)]
- **`2026`** MM-ReCoder: Advancing Chart-to-Code Generation with Reinforcement Learning and Self-Correction. [[paper](https://arxiv.org/abs/2604.01600)]
- **`2026`** VisInteract: Towards Dynamic Interactive Text-to-Visualization under Imperfect Queries. [[paper](https://arxiv.org/abs/2609.15182)]
- **`2026`** RealChart2Code: Advancing Chart-to-Code Generation with Real Data and Multi-Task Evaluation. [[paper](https://arxiv.org/abs/2603.25804)]

**Scientific Validity beyond Appearance**
- **`2026`** SciVisAgentBench: A Benchmark for Evaluating Scientific Data Analysis and Visualization Agents. [[paper](https://arxiv.org/abs/2603.29139)]
- **`2026`** SciVisAgentSkills: Design and Evaluation of Agent Skills for Scientific Data Analysis and Visualization. [[paper](https://arxiv.org/abs/2606.05525)]

### Structured Graphics: SVG, Diagrams, and Scientific Figures

**Choosing Semantic Objects Rather Than Only Curves**
- **`2020`** Differentiable vector graphics rasterization for editing and learning. [[paper](http://dx.doi.org/10.1145/3414685.3417871)]
- **`2025`** VCode: a Multimodal Coding Benchmark with SVG as Symbolic Visual Representation. [[paper](https://arxiv.org/abs/2511.02778)]
- **`2025`** StarVector: Generating Scalable Vector Graphics Code from Images and Text. [[paper](https://arxiv.org/abs/2312.11556)]
- **`2026`** RefineSVG: Visual Feedback-Driven Reinforcement Learning for Image-to-SVG Generation. [[paper](https://arxiv.org/abs/2607.27699)]
- **`2026`** IntroSVG: Learning from Rendering Feedback for Text-to-SVG Generation via an Introspective Generator-Critic Framework. [[paper](https://arxiv.org/abs/2603.09312)]

**From Spatial Layout to Relational Meaning**
- **`2024`** DeTikZify: Synthesizing Graphics Programs for Scientific Figures and Sketches with TikZ. [[paper](https://arxiv.org/abs/2405.15306)]
- **`2026`** Imperfect Visual Verification for Code Edition : A Case Study on TikZ. [[paper](https://arxiv.org/abs/2606.15693)]
- **`2026`** LiveFigure: Generating Editable Scientific Illustration with VLM Agents. [[paper](https://arxiv.org/abs/2605.23527)]
- **`2026`** OmniDiagram: Advancing Unified Diagram Code Generation via Visual Interrogation Reward. [[paper](https://arxiv.org/abs/2604.05514)]

**Assessing Reconstruction and Future Use**
- **`2026`** DrawAI: Agentic Benchmark and Workflow for Making Raster Images Editable. [[paper](https://arxiv.org/abs/2608.00548)]
- **`2026`** VectorGym: A Multi-Task Benchmark for SVG Code Generation, Sketching and Editing. [[paper](https://arxiv.org/abs/2603.29852)]

### CAD and Procedural Scenes: Geometry, Constraints, and Observations

**Construction Sequences and Geometric Obligations**
- **`2021`** DeepCAD: A Deep Generative Network for Computer-Aided Design Models. [[paper](https://arxiv.org/abs/2105.09492)]
- **`2024`** Generating CAD Code with Vision-Language Models for 3D Designs. [[paper](https://arxiv.org/abs/2410.05340)]
- **`2025`** CAD-Assistant: Tool-Augmented VLLMs as Generic CAD Task Solvers. [[paper](https://arxiv.org/abs/2412.13810)]
- **`2026`** CADSmith: Multi-Agent CAD Generation with Programmatic Geometric Validation. [[paper](https://arxiv.org/abs/2603.26512)]
- **`2026`** CADReasoner: Iterative Program Editing for CAD Reverse Engineering. [[paper](https://arxiv.org/abs/2603.29847)]
- **`2026`** Text-to-CAD Evaluation with CADTests. [[paper](https://arxiv.org/abs/2605.07807)]
- **`2026`** IterCAD: Iterative Program Repair for CAD Code Generation from Orthographic Views. [[paper](https://arxiv.org/abs/2608.24020)]
- **`2026`** Large Language Models for Computer-Aided Design: A Survey. [[paper](https://arxiv.org/abs/2505.08137)]

**Parts, Assemblies, and Physical Requirements**
- **`2020`** ShapeAssembly: Learning to Generate Programs for 3D Shape Structure Synthesis. [[paper](https://arxiv.org/abs/2009.08026)]
- **`2026`** Procedura: Agentic 3D Modeling with Procedural Control. [[paper](https://arxiv.org/abs/2608.26238)]
- **`2026`** ArtiCAD: Articulated CAD Assembly Design via Multi-Agent Code Generation. [[paper](https://arxiv.org/abs/2604.10992)]
- **`2026`** Self-Improving CAD Generation Agents with Finite Element Analysis as Feedback. [[paper](https://arxiv.org/abs/2605.17448)]

**Procedural Scene Construction and Inverse Graphics**
- **`2023`** Infinite Photorealistic Worlds using Procedural Generation. [[paper](https://arxiv.org/abs/2306.09310)]
- **`2024`** SceneCraft: An LLM Agent for Synthesizing 3D Scene as Blender Code. [[paper](https://arxiv.org/abs/2403.01248)]
- **`2024`** BlenderAlchemy: Editing 3D Graphics with Vision-Language Models. [[paper](https://arxiv.org/abs/2404.17672)]
- **`2024`** 3D-GPT: Procedural 3D Modeling with Large Language Models. [[paper](https://arxiv.org/abs/2310.12945)]
- **`2024`** CityX: Controllable Procedural Content Generation for Unbounded 3D Cities. [[paper](https://arxiv.org/abs/2407.17572)]
- **`2025`** BlenderGym: Benchmarking Foundational Model Systems for Graphics Editing. [[paper](https://arxiv.org/abs/2504.01786)]
- **`2025`** LL3M: Large Language 3D Modelers. [[paper](https://arxiv.org/abs/2508.08228)]
- **`2026`** 3DCodeBench: Benchmarking Agentic Procedural 3D Modeling Via Code. [[paper](https://arxiv.org/abs/2606.01057)]
- **`2026`** Thinking in Blender: Staged Executable Inverse Graphics with Vision-Language Models. [[paper](https://arxiv.org/abs/2606.02580)]
- **`2026`** SceneAssistant: A Visual Feedback Agent for Open-Vocabulary 3D Scene Generation. [[paper](https://arxiv.org/abs/2603.12238)]
- **`2026`** Code as Worlds: Agentic Discovery of Executable World Representations for Physical Reasoning. [[paper](https://arxiv.org/abs/2608.27549)]
- **`2026`** aDSL: Agentic 3D Creation via Joint Agent-Program Design. [[paper](https://arxiv.org/abs/2608.17975)]
- **`2026`** Vision-as-Inverse-Graphics Agent via Interleaved Multimodal Reasoning. [[paper](https://arxiv.org/abs/2601.11109)]

### Animation, Games, and Interactive Explanations

**Programs That Unfold Over Time**
- **`2026`** Animation2Code: Evaluating Temporal Visual Reasoning in Video-to-Code Generation. [[paper](https://arxiv.org/abs/2606.28593)]
- **`2026`** ManimAgent: Self-Evolving Multimodal Agents for Visual Education. [[paper](https://arxiv.org/abs/2606.30296)]
- **`2026`** See Before You Code: Learning Visual Priors for Spatially Aware Educational Animation Generation. [[paper](https://arxiv.org/abs/2605.15585)]
- **`2026`** Training and Agentic Inference Strategies for LLM-based Manim Animation Generation. [[paper](https://arxiv.org/abs/2604.18364)]

**Games as Programs, Assets, and Behavior**
- **`2025`** InteractScience: Programmatic and Visually-Grounded Evaluation of Interactive Scientific Demonstration Code Generation. [[paper](https://arxiv.org/abs/2510.09724)]
- **`2026`** GameDevBench: Evaluating Agentic Capabilities Through Game Development. [[paper](https://arxiv.org/abs/2602.11103)]
- **`2026`** OpenGame: Open Agentic Coding for Games. [[paper](https://arxiv.org/abs/2604.18394)]
- **`2026`** Tycho: Active Abstraction with Programmatic World Models for ARC-AGI-3. [[paper](https://arxiv.org/abs/2607.28287)]
- **`2026`** GameCraft-Bench: Can Agents Build Playable Games End-to-End in a Real Game Engine?. [[paper](https://arxiv.org/abs/2606.17861)]
- **`2026`** Code as Worlds: Agentic Discovery of Executable World Representations for Physical Reasoning. [[paper](https://arxiv.org/abs/2608.27549)]

### Documents and Design: Content, Composition, and Native Editing

**From Source Material to a Designed Artifact**
- **`2025`** Paper2Poster: Towards Multimodal Poster Automation from Scientific Papers. [[paper](https://arxiv.org/abs/2505.21497)]
- **`2026`** PosterMELD: Multi-Agent Paper-to-Poster Generation for Controllable Design Diversity with Editable Print-Ready Outputs. [[paper](https://arxiv.org/abs/2608.02218)]
- **`2026`** DesignAsCode: Bridging Structural Editability and Visual Fidelity in Graphic Design Generation. [[paper](https://arxiv.org/abs/2602.17690)]
- **`2026`** Any2Poster: Any-Source Poster Generation Across Modalities and Domains. [[paper](https://arxiv.org/abs/2606.02915)]
- **`2026`** Editable Visual Design. [[paper](https://arxiv.org/abs/2609.04034)]

**Native Document State and Controlled Transformation**
- **`2025`** PPTArena: A Benchmark for PowerPoint Editing. [[paper](https://arxiv.org/abs/2512.03042)]
- **`2026`** SeaSlides: Semantic Abstraction Layer for Agentic Slide Generation. [[paper](https://arxiv.org/abs/2608.03298)]
- **`2026`** DeepPresenter: Environment-Grounded Reflection for Agentic Presentation Generation. [[paper](https://arxiv.org/abs/2602.22839)]
- **`2026`** SLIDEFORGE: An LLM Agent for Controllable Editing of Slides as Structured Artifacts. [[paper](https://arxiv.org/abs/2609.03109)]

### Benchmarks and Reusable Resources

- **`2025`** BlenderGym: Benchmarking Foundational Model Systems for Graphics Editing. [[paper](https://arxiv.org/abs/2504.01786)]
- **`2025`** PPTArena: A Benchmark for PowerPoint Editing. [[paper](https://arxiv.org/abs/2512.03042)]
- **`2025`** Design2Code: Benchmarking Multimodal Code Generation for Automated Front-End Engineering. [[paper](https://arxiv.org/abs/2403.03163)]
- **`2025`** ChartMimic: Evaluating LMM's Cross-Modal Reasoning Capability via Chart-to-Code Generation. [[paper](https://arxiv.org/abs/2406.09961)]
- **`2025`** ArtifactsBench: Bridging the Visual-Interactive Gap in LLM Code Generation Evaluation. [[paper](https://arxiv.org/abs/2507.04952)]
- **`2026`** SciVisAgentBench: A Benchmark for Evaluating Scientific Data Analysis and Visualization Agents. [[paper](https://arxiv.org/abs/2603.29139)]
- **`2026`** DrawAI: Agentic Benchmark and Workflow for Making Raster Images Editable. [[paper](https://arxiv.org/abs/2608.00548)]
- **`2026`** GameDevBench: Evaluating Agentic Capabilities Through Game Development. [[paper](https://arxiv.org/abs/2602.11103)]
- **`2026`** 3DCodeBench: Benchmarking Agentic Procedural 3D Modeling Via Code. [[paper](https://arxiv.org/abs/2606.01057)]
- **`2026`** PosterMELD: Multi-Agent Paper-to-Poster Generation for Controllable Design Diversity with Editable Print-Ready Outputs. [[paper](https://arxiv.org/abs/2608.02218)]
- **`2026`** Animation2Code: Evaluating Temporal Visual Reasoning in Video-to-Code Generation. [[paper](https://arxiv.org/abs/2606.28593)]
- **`2026`** ChartEditBench: Evaluating Grounded Multi-Turn Chart Editing in Multimodal Language Models. [[paper](https://arxiv.org/abs/2602.15758)]
- **`2026`** MT-Web2Code: Benchmarking Coding Agents on Multi-Turn Regional Reconstruction and Localized Modification. [[paper](https://arxiv.org/abs/2608.03474)]
- **`2026`** GameCraft-Bench: Can Agents Build Playable Games End-to-End in a Real Game Engine?. [[paper](https://arxiv.org/abs/2606.17861)]
- **`2026`** Text-to-CAD Evaluation with CADTests. [[paper](https://arxiv.org/abs/2605.07807)]
- **`2026`** VisEditBench: Can Vision-Language Models Edit Visualization Code from Multimodal Feedback?. [[paper](https://arxiv.org/abs/2608.10408)]
- **`2026`** VectorGym: A Multi-Task Benchmark for SVG Code Generation, Sketching and Editing. [[paper](https://arxiv.org/abs/2603.29852)]
- **`2026`** InteractWeb-Bench: Can Multimodal Agent Escape Blind Execution in Interactive Website Generation?. [[paper](https://arxiv.org/abs/2604.27419)]
- **`2026`** FronTalk: Benchmarking Front-End Development as Conversational Code Generation with Multi-Modal Feedback. [[paper](https://arxiv.org/abs/2601.04203)]
- **`2026`** RealChart2Code: Advancing Chart-to-Code Generation with Real Data and Multi-Task Evaluation. [[paper](https://arxiv.org/abs/2603.25804)]
- **`2026`** Omni-I2C: A Holistic Benchmark for High-Fidelity Image-to-Code Generation. [[paper](https://arxiv.org/abs/2603.17508)]

---

## Frontier: Generalization, Reliability, Efficiency, and Human Control

Four axes organize **nine research directions**. Progress along one component can expose limitations in another: better perception cannot recover a relation absent from the output language; richer structure does not ensure that an editor uses it correctly; additional execution helps only when its observations inform the next decision.

| Axis | Direction | Present limitation |
|:---|:---|:---|
| **I. Generalization** | Transfer across representations | Shared appearance conceals different editable semantics |
| | Adaptation to new states and environments | Synthetic errors and fixed runtimes narrow training coverage |
| **II. Reliability** | Active observation | Fixed screenshots or views leave relevant properties hidden |
| | Preservation across edit sequences | Local changes can invalidate earlier requirements |
| | Calibrated verification | Judge confidence and feedback usefulness can diverge |
| **III. Efficiency** | Adaptive computation | Fixed generation and checking budgets waste resources |
| | Experience consolidation | Libraries, memory, and weights retain different knowledge |
| **IV. Human Control** | Human-editable controls | Source availability does not establish usable authoring |
| | Intent negotiation | Ambiguous instructions admit incompatible valid outputs |

Representative references for the frontier:
- **`2020`** DreamCoder: Growing generalizable, interpretable knowledge with wake-sleep Bayesian program learning. [[paper](https://arxiv.org/abs/2006.08381)]
- **`2020`** ShapeAssembly: Learning to Generate Programs for 3D Shape Structure Synthesis. [[paper](https://arxiv.org/abs/2009.08026)]
- **`2021`** DeepCAD: A Deep Generative Network for Computer-Aided Design Models. [[paper](https://arxiv.org/abs/2105.09492)]
- **`2023`** Infinite Photorealistic Worlds using Procedural Generation. [[paper](https://arxiv.org/abs/2306.09310)]
- **`2024`** DeTikZify: Synthesizing Graphics Programs for Scientific Figures and Sketches with TikZ. [[paper](https://arxiv.org/abs/2405.15306)]
- **`2024`** SceneCraft: An LLM Agent for Synthesizing 3D Scene as Blender Code. [[paper](https://arxiv.org/abs/2403.01248)]
- **`2024`** BlenderAlchemy: Editing 3D Graphics with Vision-Language Models. [[paper](https://arxiv.org/abs/2404.17672)]
- **`2025`** BlenderGym: Benchmarking Foundational Model Systems for Graphics Editing. [[paper](https://arxiv.org/abs/2504.01786)]
- **`2025`** StarVector: Generating Scalable Vector Graphics Code from Images and Text. [[paper](https://arxiv.org/abs/2312.11556)]
- **`2025`** WebVIA: A Web-based Vision-Language Agentic Framework for Interactive and Verifiable UI-to-Code Generation. [[paper](https://arxiv.org/abs/2511.06251)]
- **`2026`** Animation2Code: Evaluating Temporal Visual Reasoning in Video-to-Code Generation. [[paper](https://arxiv.org/abs/2606.28593)]
- **`2026`** ManimAgent: Self-Evolving Multimodal Agents for Visual Education. [[paper](https://arxiv.org/abs/2606.30296)]
- **`2026`** ChartEditBench: Evaluating Grounded Multi-Turn Chart Editing in Multimodal Language Models. [[paper](https://arxiv.org/abs/2602.15758)]
- **`2026`** See Before You Code: Learning Visual Priors for Spatially Aware Educational Animation Generation. [[paper](https://arxiv.org/abs/2605.15585)]
- **`2026`** DesignAsCode: Bridging Structural Editability and Visual Fidelity in Graphic Design Generation. [[paper](https://arxiv.org/abs/2602.17690)]
- **`2026`** Text-to-CAD Evaluation with CADTests. [[paper](https://arxiv.org/abs/2605.07807)]
- **`2026`** VisCoder2: Building Multi-Language Visualization Coding Agents. [[paper](https://arxiv.org/abs/2510.23642)]
- **`2026`** Imperfect Visual Verification for Code Edition : A Case Study on TikZ. [[paper](https://arxiv.org/abs/2606.15693)]
- **`2026`** MM-ReCoder: Advancing Chart-to-Code Generation with Reinforcement Learning and Self-Correction. [[paper](https://arxiv.org/abs/2604.01600)]
- **`2026`** aDSL: Agentic 3D Creation via Joint Agent-Program Design. [[paper](https://arxiv.org/abs/2608.17975)]
- **`2026`** IterCAD: Iterative Program Repair for CAD Code Generation from Orthographic Views. [[paper](https://arxiv.org/abs/2608.24020)]
- **`2026`** VisInteract: Towards Dynamic Interactive Text-to-Visualization under Imperfect Queries. [[paper](https://arxiv.org/abs/2609.15182)]
