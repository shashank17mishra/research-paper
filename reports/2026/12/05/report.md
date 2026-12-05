# Daily Tech Intelligence

## 05 December 2026

### Today's Overview

10 research papers analyzed.

Topics:

* Artificial Intelligence
* Machine Learning
* Robotics

![Daily Research Infographic](infographic.png)

### Visual Intelligence Templates

* **Template 3: Gen-Z Spotlight Broadside (Primary)**: [View High-Res](infographic_spotlight.png)
* **Template 2: Modern Tech Studio**: [View High-Res](infographic_modern.png)
* **Template 1: Editorial Research Journal**: [View High-Res](infographic_editorial.png)

---

## 1. Toccata: Scaling Dexterous Hand-Object Tracking with Physics Simulation Gradients

Authors: Tianhao Zang, Pengfei Zhou, Hanyu Zhou, Haidong Huang, Shixuan Chen, Wei Zhang

Publication: 2026-12-03T18:17:04Z

Category: cs.RO

Relevance Score: 0.77

Paper: [arXiv:2612.06199](https://arxiv.org/abs/2612.06199v1) | [PDF](https://arxiv.org/pdf/2612.06199v1)

### Summary

Learning robot dexterity from human hand-object interaction remains a central challenge. We introduce Toccata, a generalist dexterous hand-object tracking policy learned through world-model gradients. Finally, swapping these gradients for PPO on the same world model loses 19 percentage points. Physics-based tracking makes human demonstrations executable, yet most trackers rely on reinforcement learning, whose compute grows with data, while exact simulator gradients vanish or explode at contact. Learning through contact needs informative gradients before and during contact; a learned world model provides them by smoothing contact. Toccata realizes this insight with an object-conditioned world model that moves objects only through predicted contact wrenches, plus signed-distance guidance before contact.

### Key Concepts

* World Model
* Reinforcement Learning
* Zero-shot
* Aligned Simulator
* Central Challenge
* Challenge Physics-based

### Technical Insights

**Problem**

Learning robot dexterity from human hand-object interaction remains a central challenge.

**Approach**

We introduce Toccata, a generalist dexterous hand-object tracking policy learned through world-model gradients.

**Key Innovation**

Formulates an integrated mechanism leveraging World Model, Reinforcement Learning.

**Results**

Not specified in the available abstract.

**Applications**

Autonomous robotic manipulation, sim-to-real transfer, and agile mobile navigation systems.

**Limitations**

Not specified in the available abstract.

---

## 2. RoboLINE: Learning Interaction-Aware Navigation from Egocentric Human Videos

Authors: Mingfei Chen, Amrita Mazumdar, Elie Aljalbout, Alperen Degirmenci, Shengze Wang, Claudia D'Arpino, Christian Jacobsen, Yashraj Narang, Eli Shlizerman, Shalini De Mello, Koki Nagano

Publication: 2026-12-03T18:57:03Z

Category: cs.RO, cs.AI, cs.CV, cs.HC

Relevance Score: 0.76

Paper: [arXiv:2612.06297](https://arxiv.org/abs/2612.06297v1) | [PDF](https://arxiv.org/pdf/2612.06297v1)

### Summary

Learning this capability presents three key challenges: (1) multi-person audiovisual dynamics are hard to simulate, motivating learning from egocentric multi-human videos; (2) raw human demonstrations entangle orientation changes due to navigation with spontaneous head turns; and (3) human-robot differences in physical and safety constraints prevent naive retargeting from humans to robots. We present RoboLINE, the first multimodal framework for learning this task. Across unseen and zero-shot scenes, RoboLINE achieves state-of-the-art collision-free arrival, path efficiency, and timely orientation toward active speakers, streaming 10 FPS perception with <100 ms gaze forecasting and 0.45 s per 2 s action chunk on a single GPU.

### Key Concepts

* Reinforcement Learning
* Zero-shot
* Active Speakers
* Speaker Orientation
* Speakers Natural
* Speakers Streaming

### Technical Insights

**Problem**

Learning this capability presents three key challenges: (1) multi-person audiovisual dynamics are hard to simulate, motivating learning from egocentric multi-human videos; (2) raw human demonstrations entangle orientation changes due to navigation with spontaneous head turns; and (3) human-robot differences in physical and safety constraints prevent naive retargeting from humans to robots.

**Approach**

We present RoboLINE, the first multimodal framework for learning this task.

**Key Innovation**

Formulates an integrated mechanism leveraging Reinforcement Learning, Zero-shot.

**Results**

Across unseen and zero-shot scenes, RoboLINE achieves state-of-the-art collision-free arrival, path efficiency, and timely orientation toward active speakers, streaming 10 FPS perception with <100 ms gaze forecasting and 0.45 s per 2 s action chunk on a single GPU.

**Applications**

Autonomous robotic manipulation, sim-to-real transfer, and agile mobile navigation systems. High-resolution real-time visual perception, automated 3D reconstruction, and embodied vision.

**Limitations**

Learning this capability presents three key challenges: (1) multi-person audiovisual dynamics are hard to simulate, motivating learning from egocentric multi-human videos; (2) raw human demonstrations entangle orientation changes due to navigation with spontaneous head turns; and (3) human-robot differences in physical and safety constraints prevent naive retargeting from humans to robots.

---

## 3. Agentic Policies: A Tutorial

Authors: Benjamin A. Christie, Simon Stepputtis, Dylan P. Losey

Publication: 2026-12-03T18:58:38Z

Category: cs.RO

Relevance Score: 0.75

Paper: [arXiv:2612.06301](https://arxiv.org/abs/2612.06301v1) | [PDF](https://arxiv.org/pdf/2612.06301v1)

### Summary

For each challenge we show where the agentic policy falls short, extend our Push-T code, and lay out the design decisions and the tensions that remain unresolved. One route is to train ever-larger robot foundation models on as much robot data as possible, as internet-scale data did for language models. But robot data is scarcer and more expensive than language and vision data. The accompanying website is available at https://agenticpolicies.org. General-purpose policies are a goal of modern robotics. Agentic policies take a different route: they pair an off-the-shelf language or vision-language model with a harness that the designer builds to connect the model to the robot.

### Key Concepts

* Agentic Policies
* Agentic Policy
* Sense Observes
* Short Extend
* Step-by-step Code
* Steps Designers

### Technical Insights

**Problem**

For each challenge we show where the agentic policy falls short, extend our Push-T code, and lay out the design decisions and the tensions that remain unresolved.

**Approach**

One route is to train ever-larger robot foundation models on as much robot data as possible, as internet-scale data did for language models.

**Key Innovation**

Formulates an integrated mechanism leveraging Agentic Policies, Agentic Policy.

**Results**

Not specified in the available abstract.

**Applications**

Autonomous robotic manipulation, sim-to-real transfer, and agile mobile navigation systems.

**Limitations**

Not specified in the available abstract.

---

## 4. Agentic Data Curation: Coding Agents Can Train Policies to Privileged-Code Success Rates

Authors: Xinyue Zhu, Shuangyu Xie, Kaiyuan Chen, Uksang Yoo, Yuke Zhu, Linxi Fan, Spencer Huang, Ken Goldberg

Publication: 2026-12-03T18:43:37Z

Category: cs.RO

Relevance Score: 0.75

Paper: [arXiv:2612.06252](https://arxiv.org/abs/2612.06252v1) | [PDF](https://arxiv.org/pdf/2612.06252v1)

### Summary

However, these policies can perform poorly and substantially underperform the privileged code that generated their data. To address this gap, we introduce Agentic Data Curation, a novel, fully autonomous Agentic Robotics paradigm that uses coding agents to iteratively write code that generates demonstrations, trains policies, evaluates and analyzes their failures and refines the code to maximize policy success. To address this gap, we introduce Agentic Data Curation, a novel, fully autonomous Agentic Robotics paradigm that uses coding agents to iteratively write code that generates demonstrations, trains policies, evaluates and analyzes their failures and refines the code to maximize policy success. We call the gap between the success of privileged code and that of the policies trained on its data the teacher-student performance gap. Across 25 tasks on nine benchmarks, with policies from state-based BC-RNN to the vision-language-action models SmolVLA and π_{0.5}, average robot policy success on the eleven single tasks rises from 34.5% with the benchmarks' published data and training recipes to 98.0% with Agentic Data Curation, and some policies trained in simulation can transfer to real robots zero-shot.

### Key Concepts

* Imitation Learning
* Zero-shot
* Address Gap Introduce
* Agentic Robotics
* Ambiguous Strategies
* Autonomously Discover

### Technical Insights

**Problem**

However, these policies can perform poorly and substantially underperform the privileged code that generated their data.

**Approach**

To address this gap, we introduce Agentic Data Curation, a novel, fully autonomous Agentic Robotics paradigm that uses coding agents to iteratively write code that generates demonstrations, trains policies, evaluates and analyzes their failures and refines the code to maximize policy success.

**Key Innovation**

To address this gap, we introduce Agentic Data Curation, a novel, fully autonomous Agentic Robotics paradigm that uses coding agents to iteratively write code that generates demonstrations, trains policies, evaluates and analyzes their failures and refines the code to maximize policy success.

**Results**

Not specified in the available abstract.

**Applications**

Autonomous robotic manipulation, sim-to-real transfer, and agile mobile navigation systems.

**Limitations**

Not specified in the available abstract.

---

## 5. Scaling Laws for End-to-End LeVJEPA Pretraining: Compute- and Data-Efficient Representation Learning

Authors: Andy Zeyi Liu, Haoran Sun, Yagiz Devre, Lukas Kuhn, Michael Li, Lucas Maes, Lucas Baker, Randall Balestriero, John Sous

Publication: 2026-12-03T18:29:31Z

Category: cs.LG, cs.AI, cs.CV, stat.ML

Relevance Score: 0.74

Paper: [arXiv:2612.06223](https://arxiv.org/abs/2612.06223v1) | [PDF](https://arxiv.org/pdf/2612.06223v1)

### Summary

However, until now, there has been no systematic study of how JEPA pretraining scales. In this work, we study a video JEPA model, LeVJEPA, and derive its scaling laws for encoders of 5.5M--1.01B parameters pretrained on approximately 170,000 hours of video data. The Joint-Embedding Predictive Architecture (JEPA) is a new paradigm of machine learning that learns and predicts in representation space rather than input space, and has thus received wide interest due to its promise in vision and robotics. On fresh data, the compute-optimal data size grows nearly as the square root of the model size, suggesting that training on fresh data at larger scales may be possible with aggressive scaling of model parameters, which becomes more useful as fresh data become harder to obtain.

### Key Concepts

* Scaling Laws
* Representation Learning
* Manipulation
* Test Loss

### Technical Insights

**Problem**

However, until now, there has been no systematic study of how JEPA pretraining scales.

**Approach**

In this work, we study a video JEPA model, LeVJEPA, and derive its scaling laws for encoders of 5.5M--1.01B parameters pretrained on approximately 170,000 hours of video data.

**Key Innovation**

The Joint-Embedding Predictive Architecture (JEPA) is a new paradigm of machine learning that learns and predicts in representation space rather than input space, and has thus received wide interest due to its promise in vision and robotics.

**Results**

Not specified in the available abstract.

**Applications**

High-resolution real-time visual perception, automated 3D reconstruction, and embodied vision.

**Limitations**

Not specified in the available abstract.

---

## 6. DexNDF: Object-Aware Geometric Dexterous Hand Priors

Authors: Zuhao Liu, Tolga Birdal

Publication: 2026-12-03T18:59:04Z

Category: cs.RO, cs.CV, stat.ML

Relevance Score: 0.73

Paper: [arXiv:2612.06306](https://arxiv.org/abs/2612.06306v1) | [PDF](https://arxiv.org/pdf/2612.06306v1)

### Summary

Addressing critical demands in Robotics, this research investigates learning dexterous manipulation priors requires modeling object-dependent robot-hand configuration spaces from sparse demonstrations. We introduce DexNDF, a cross-embodiment, object-aware geometric neural distance field. Our novel stochastic tempered geodesic projection unifies denoising and sampling. We represent revolute joints on a product of circles via our TorusHand. Over six training embodiments and one unseen hand, we demonstrate improved denoising and manipulation performance across pose denoising, pose generation, dexterous grasping, RL-based imitation learning, and model predictive control. Learning dexterous manipulation priors requires modeling object-dependent robot-hand configuration spaces from sparse demonstrations. Through embodiment-specific embeddings, object-aware grasp pooling, and negative sampling, we learn a shared conditional field, which is formulated as an energy-based model, that connects distance-field gradients to the Riemannian score, yielding a score direction supervision alongside distance regression.

### Key Concepts

* Imitation Learning
* Zero-shot
* Dexterous Manipulation
* Manipulation
* Alongside Distance
* Circles Torushand

### Technical Insights

**Problem**

Addresses foundational constraints in Robotics and existing computational workflows.

**Approach**

We introduce DexNDF, a cross-embodiment, object-aware geometric neural distance field.

**Key Innovation**

Our novel stochastic tempered geodesic projection unifies denoising and sampling.

**Results**

Not specified in the available abstract.

**Applications**

Autonomous robotic manipulation, sim-to-real transfer, and agile mobile navigation systems. High-resolution real-time visual perception, automated 3D reconstruction, and embodied vision.

**Limitations**

Not specified in the available abstract.

---

## 7. SuGA: Surgical Gradient Alignment for Multi-Task Robot Learning

Authors: Aditya Dutt, Rong Xue, Benjamin J Kolligs, Junjie Ye, Yuliang Guo

Publication: 2026-12-03T18:55:48Z

Category: cs.RO, cs.LG

Relevance Score: 0.72

Paper: [arXiv:2612.06289](https://arxiv.org/abs/2612.06289v1) | [PDF](https://arxiv.org/pdf/2612.06289v1)

### Summary

Addressing critical demands in Robotics, this research investigates robotic foundation models require post-training for contact-rich manipulation, ideally in one multi-task policy instead of per-task specialists. Guided by these findings, we present SuGA (Surgical Gradient Alignment), an online post-training framework with zero inference overhead. Across π_{0.5}, ABC-DiT, and 5B XR-1, SuGA closes 51%-95% of the simulation specialist gap on conflicting skills and gains up to 12.8 points over joint fine-tuning under visual randomization with zero added parameters. On physical bimanual robots, SuGA raises success from 20.0% to 55.0% on π_{0.5} and from 55.0% to 66.7% on XR-1, where it outperforms single-task specialists on every task.

### Key Concepts

* Manipulation
* Abc-dit Xr-
* Action Modules
* Action-denoising Noise
* Adaptations Modules
* Added Parameters

### Technical Insights

**Problem**

Addresses foundational constraints in Robotics and existing computational workflows.

**Approach**

Guided by these findings, we present SuGA (Surgical Gradient Alignment), an online post-training framework with zero inference overhead.

**Key Innovation**

Formulates an integrated mechanism leveraging Manipulation, Abc-dit Xr-.

**Results**

Across π_{0.5}, ABC-DiT, and 5B XR-1, SuGA closes 51%-95% of the simulation specialist gap on conflicting skills and gains up to 12.8 points over joint fine-tuning under visual randomization with zero added parameters.

**Applications**

Autonomous robotic manipulation, sim-to-real transfer, and agile mobile navigation systems.

**Limitations**

Guided by these findings, we present SuGA (Surgical Gradient Alignment), an online post-training framework with zero inference overhead.

---

## 8. Agentic Geometric Perception

Authors: Seokju Cho, Chan Hee Song, Abhishek Badki, Hang Su, Bowen Wen, Ryo Hachiuma, Byung-Kwan Lee, Siyi Chen, Valts Blukis, Chiao-An Yang, Sifei Liu, Stan Birchfield, Jan Kautz, Seungryong Kim, Yu-Chiang Frank Wang, Min-Hung Chen

Publication: 2026-12-03T18:59:57Z

Category: cs.CV, cs.AI

Relevance Score: 0.71

Paper: [arXiv:2612.06322](https://arxiv.org/abs/2612.06322v1) | [PDF](https://arxiv.org/pdf/2612.06322v1)

### Summary

AI agents enable a new paradigm of problem solving in which they dynamically compose tools, inspect intermediate results, and adapt their strategies rather than following a fixed procedure. We introduce Agentic Geometric Perception, a formulation in which an agent uses test-time computation to search over the inference procedure itself. AI agents enable a new paradigm of problem solving in which they dynamically compose tools, inspect intermediate results, and adapt their strategies rather than following a fixed procedure. Across 12 tasks spanning camera and object pose estimation, point tracking, and view synthesis, this minimal instantiation outperforms the strongest existing method in 15 of 16 benchmark settings, with accuracy improvements of up to 5.8x. Beyond improving accuracy, the programs constructed by the agent reveal useful combinations of information and geometric reasoning, suggesting directions for future geometric perception methods.

### Key Concepts

* Agentic Geometric
* Geometric Perception
* Accuracy Improvements
* Accuracy Programs
* Adapt Strategies
* Advance Limiting

### Technical Insights

**Problem**

AI agents enable a new paradigm of problem solving in which they dynamically compose tools, inspect intermediate results, and adapt their strategies rather than following a fixed procedure.

**Approach**

We introduce Agentic Geometric Perception, a formulation in which an agent uses test-time computation to search over the inference procedure itself.

**Key Innovation**

AI agents enable a new paradigm of problem solving in which they dynamically compose tools, inspect intermediate results, and adapt their strategies rather than following a fixed procedure.

**Results**

Across 12 tasks spanning camera and object pose estimation, point tracking, and view synthesis, this minimal instantiation outperforms the strongest existing method in 15 of 16 benchmark settings, with accuracy improvements of up to 5.8x.

**Applications**

High-resolution real-time visual perception, automated 3D reconstruction, and embodied vision.

**Limitations**

Not specified in the available abstract.

---

## 9. ControlEarth: Controllable Ultra-High-Resolution Image Generation for Earth Observation

Authors: Ziqi Ye, Zepeng Xin, Zhen Zou, Danfeng Li, Ziyang Gong, Hongruixuan Chen, Di Wang, Xiaoxing Hu, Dongshuo Yin, Zhihang Zhong, Yue Zhou, Xiangyong Cao, Xue Yang, Yansheng Li, Haifeng Li, Feng Xu, Haipeng Wang, Junchi Yan

Publication: 2026-12-03T18:59:46Z

Category: cs.CV

Relevance Score: 0.69

Paper: [arXiv:2612.06315](https://arxiv.org/abs/2612.06315v1) | [PDF](https://arxiv.org/pdf/2612.06315v1)

### Summary

Addressing critical demands in Machine Learning, this research investigates training models to interpret earth observation (eo) imagery requires diverse images paired with reliable annotations, motivating controllable synthesis as a scalable source of supervision. We introduce ControlEarth, a framework for direct 4K EO image generation guided by semantic layouts, injecting regional category prompts and structural conditions into a pretrained multimodal flow-matching Transformer. Our project homepage is available at https://conquer997.github.io/ControlEarth/. Training models to interpret Earth observation (EO) imagery requires diverse images paired with reliable annotations, motivating controllable synthesis as a scalable source of supervision. Useful synthetic EO scenes require radiometric realism, accurate semantic layouts, and long-range spatial context, yet pixel-aligned control at 4096\times4096 poses substantial spatial-conditioning and attention-memory bottlenecks.

### Key Concepts

* Earth Observation
* Controllable Synthesis
* Images Paired
* Semantic Layouts
* Supervision Useful Synthetic
* Synthesis Scalable

### Technical Insights

**Problem**

Addresses foundational constraints in Machine Learning and existing computational workflows.

**Approach**

We introduce ControlEarth, a framework for direct 4K EO image generation guided by semantic layouts, injecting regional category prompts and structural conditions into a pretrained multimodal flow-matching Transformer.

**Key Innovation**

Formulates an integrated mechanism leveraging Earth Observation, Controllable Synthesis.

**Results**

Not specified in the available abstract.

**Applications**

High-resolution real-time visual perception, automated 3D reconstruction, and embodied vision.

**Limitations**

Not specified in the available abstract.

---

## 10. MINDI: The Missing Instance Dimension in Visual Foundation Models

Authors: Florent Chiaroni, Ola Ahmad

Publication: 2026-12-03T18:59:00Z

Category: cs.CV, cs.AI

Relevance Score: 0.68

Paper: [arXiv:2612.06304](https://arxiv.org/abs/2612.06304v1) | [PDF](https://arxiv.org/pdf/2612.06304v1)

### Summary

We challenge this paradigm with MINDI, a representation-learning framework that explicitly incorporates category-agnostic instance discrimination into visual foundation models while preserving their semantic capabilities. Yet, their dense features often lack the instance-level discrimination needed to separate individual objects, particularly those belonging to the same category. MINDI-L/16 substantially improves instance ARI over the original DINOv3-L/16 by 20.7 points on LVIS novel, whose vocabulary comprises 1,124 categories, all unseen during MINDI supervision. As a result, extracting instance-level predictions from frozen backbones commonly requires sophisticated task-specific decoders. Code will be made publicly available. Modern visual foundation models have demonstrated remarkable semantic representation capabilities.

### Key Concepts

* Knowledge Distillation
* Visual Foundation
* Adaptation Direct
* Ari Original
* Backbone Code
* Backbones Commonly

### Technical Insights

**Problem**

We challenge this paradigm with MINDI, a representation-learning framework that explicitly incorporates category-agnostic instance discrimination into visual foundation models while preserving their semantic capabilities.

**Approach**

Yet, their dense features often lack the instance-level discrimination needed to separate individual objects, particularly those belonging to the same category.

**Key Innovation**

MINDI-L/16 substantially improves instance ARI over the original DINOv3-L/16 by 20.7 points on LVIS novel, whose vocabulary comprises 1,124 categories, all unseen during MINDI supervision.

**Results**

Not specified in the available abstract.

**Applications**

High-resolution real-time visual perception, automated 3D reconstruction, and embodied vision.

**Limitations**

Not specified in the available abstract.

---
