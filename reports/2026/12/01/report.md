# Daily Tech Intelligence

## 01 December 2026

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

## 1. RoboPSer: Reliable and Diverse Robotic Pen Spinning via Guided Model-to-Policy Refinement

Authors: Xueyi Liu, Haozhe Cui, Xizhe Feng, He Wang, Li Yi

Publication: 2026-11-30T18:59:48Z

Category: cs.RO, cs.AI, cs.CV

Relevance Score: 0.84

Paper: [arXiv:2611.41908](https://arxiv.org/abs/2611.41908v1) | [PDF](https://arxiv.org/pdf/2611.41908v1)

### Summary

Addressing critical demands in Robotics, this research investigates simulation-trained policies can fail entirely on real robots when dexterous manipulation requires precisely timed forces and contact transitions, even after actuator, delay, and contact calibration. We present a three-stage framework that advances such policies from zero success to reliable execution across ten pen-spinning tasks spanning rapid motion, changing frictional contacts, and geometrically constrained finger gaiting. The framework uses real-world experience to improve both the training simulator and the deployed controller. Website: https://robopser.pages.dev/ Simulation-trained policies can fail entirely on real robots when dexterous manipulation requires precisely timed forces and contact transitions, even after actuator, delay, and contact calibration.

### Key Concepts

* Reinforcement Learning
* Sim-to-Real Transfer
* Zero-shot
* Dexterous Manipulation
* Manipulation
* Base Rollouts

### Technical Insights

**Problem**

Addresses foundational constraints in Robotics and existing computational workflows.

**Approach**

We present a three-stage framework that advances such policies from zero success to reliable execution across ten pen-spinning tasks spanning rapid motion, changing frictional contacts, and geometrically constrained finger gaiting.

**Key Innovation**

Formulates an integrated mechanism leveraging Reinforcement Learning, Sim-to-Real Transfer.

**Results**

Not specified in the available abstract.

**Applications**

Autonomous robotic manipulation, sim-to-real transfer, and agile mobile navigation systems. High-resolution real-time visual perception, automated 3D reconstruction, and embodied vision.

**Limitations**

Not specified in the available abstract.

---

## 2. RoMA: VLM as Universal Robot Policy via Environment Scaling

Authors: Siyuan Hu, Haiwen Diao, Kairui Hu, Weichen Fan, Ziwei Liu

Publication: 2026-11-30T18:21:28Z

Category: cs.RO, cs.CV

Relevance Score: 0.80

Paper: [arXiv:2611.41797](https://arxiv.org/abs/2611.41797v1) | [PDF](https://arxiv.org/pdf/2611.41797v1)

### Summary

Addressing critical demands in Robotics, this research investigates everyday world knowledge, coding, 2d grounding, and mathematics already give vision-language models (vlms) the capabilities to model 3d physical scenes in code and infer 3d geometry from rgb images. We introduce RoMA, showing that VLMs can turn these native capabilities into both an agentic world model and an end-to-end robot policy. These results show that VLMs can both model physical worlds and act zero-shot via environment scaling, offering a direct path toward universal robot policies. Everyday world knowledge, coding, 2D grounding, and mathematics already give vision-language models (VLMs) the capabilities to model 3D physical scenes in code and infer 3D geometry from RGB images.

### Key Concepts

* World Model
* Zero-shot
* Manipulation
* Robot Policy
* Agent Synthesizes Executable
* Agentic World

### Technical Insights

**Problem**

Addresses foundational constraints in Robotics and existing computational workflows.

**Approach**

We introduce RoMA, showing that VLMs can turn these native capabilities into both an agentic world model and an end-to-end robot policy.

**Key Innovation**

Formulates an integrated mechanism leveraging World Model, Zero-shot.

**Results**

These results show that VLMs can both model physical worlds and act zero-shot via environment scaling, offering a direct path toward universal robot policies.

**Applications**

Autonomous robotic manipulation, sim-to-real transfer, and agile mobile navigation systems. High-resolution real-time visual perception, automated 3D reconstruction, and embodied vision.

**Limitations**

Not specified in the available abstract.

---

## 3. Terrain-Grounded Imagination: A Recipe for Training Perceptive Legged Locomotion through a World Model

Authors: Matthias Heyrman, Marco Hutter

Publication: 2026-11-30T18:09:18Z

Category: cs.RO, cs.LG

Relevance Score: 0.80

Paper: [arXiv:2611.41771](https://arxiv.org/abs/2611.41771v1) | [PDF](https://arxiv.org/pdf/2611.41771v1)

### Summary

However, the terrain is generated before training and is therefore already known in simulation. We present terrain-grounded imagination (TGI), in which the world model only learns how the robot responds to a pre-generated terrain, and rewards, terminations, and robot perception are computed from differentiable queries of the terrain geometry. Typically, such a model would also have to predict the environment that the robot walks on and the resulting perceptive inputs for the policy. Training for the same number of iterations takes 6.1x less time for humanoid locomotion on 2.5D terrain and 4.9x less time for contact-rich quadruped locomotion, for which PPO uses default settings.

### Key Concepts

* World Model
* Reinforcement Learning
* Collection Time Typically
* Computed Differentiable
* Transition Function
* Transitions Time

### Technical Insights

**Problem**

However, the terrain is generated before training and is therefore already known in simulation.

**Approach**

We present terrain-grounded imagination (TGI), in which the world model only learns how the robot responds to a pre-generated terrain, and rewards, terminations, and robot perception are computed from differentiable queries of the terrain geometry.

**Key Innovation**

Formulates an integrated mechanism leveraging World Model, Reinforcement Learning.

**Results**

Not specified in the available abstract.

**Applications**

Autonomous robotic manipulation, sim-to-real transfer, and agile mobile navigation systems.

**Limitations**

Not specified in the available abstract.

---

## 4. ASAP: Arbitrary-Step Safe Planning with MeanFlow and Control Barrier Functions

Authors: Tzu-Yuan Huang, Yi Yue, Dai-Jie Wu, Stefan Sosnowski, Shih-Hsin Wang, Kenneth Marino, Armin Lederer, Sandra Hirche

Publication: 2026-11-30T18:19:41Z

Category: cs.RO, cs.LG, eess.SY

Relevance Score: 0.78

Paper: [arXiv:2611.41794](https://arxiv.org/abs/2611.41794v1) | [PDF](https://arxiv.org/pdf/2611.41794v1)

### Summary

Addressing critical demands in Robotics, this research investigates generative models have emerged as a powerful paradigm for data-driven robotic planning. We propose Arbitrary-Step SAfe Planning (ASAP), a control-augmented MeanFlow framework for safe generation with any number of sampling steps, including one step. Bridging these limitations is essential for real-world deployment, where planners must support both fast generation and formal safety guarantees. We further validate ASAP on a real-world robot handover task, where it maintains safety and high task performance under an obstacle, requiring only 0.04 s per plan and achieving over a 200x speedup over the safe baseline. Generative models have emerged as a powerful paradigm for data-driven robotic planning.

### Key Concepts

* Dexterous Manipulation
* Manipulation
* Accounts Sampling
* Achieving Speedup
* Affine Barrier
* Asap Control-augmented

### Technical Insights

**Problem**

Addresses foundational constraints in Robotics and existing computational workflows.

**Approach**

We propose Arbitrary-Step SAfe Planning (ASAP), a control-augmented MeanFlow framework for safe generation with any number of sampling steps, including one step.

**Key Innovation**

Formulates an integrated mechanism leveraging Dexterous Manipulation, Manipulation.

**Results**

Not specified in the available abstract.

**Applications**

Autonomous robotic manipulation, sim-to-real transfer, and agile mobile navigation systems.

**Limitations**

Existing flow-matching planners typically rely on multi-step sampling and lack principled mechanisms for enforcing safety constraints at test time.

---

## 5. Vision in the Era of Agents: Toward Recursive Self-Improvement

Authors: Dong Chen, Shuai Ge, Yu Fu, Xiangyu Ren, Zhihao Zhang, Hao Wang, Changshuo Wang, Jiayi Ji, Henghui Ding, Shuting He

Publication: 2026-11-30T18:51:01Z

Category: cs.CV

Relevance Score: 0.78

Paper: [arXiv:2611.41879](https://arxiv.org/abs/2611.41879v1) | [PDF](https://arxiv.org/pdf/2611.41879v1)

### Summary

Large language model (LLM) agents have emerged as a paradigm for goal-directed problem solving, leveraging reasoning, planning, and tool use to accomplish complex tasks. Beyond text-based applications, these capabilities are increasingly being extended to visual domains, where visual agents ground their decisions and actions in images, videos, and interactive feedback. This paper provides a systematic overview of recent advances in these visual agents. To support further research, resources are available at http://visual-agent-survey.github.io We first conceptualize visual agents as systems in which one or more models operate within an associated agent harness. We then categorize mechanisms for improving agent capabilities by the depth of experience-driven change in these systems, distinguishing within-task adaptation, self-evolution, and recursive self-improvement (RSI).

### Key Concepts

* Large Language Model
* Accomplish Complex
* Actions Images
* Adaptation Self-evolution
* Advances Visual
* Agent Capabilities

### Technical Insights

**Problem**

Large language model (LLM) agents have emerged as a paradigm for goal-directed problem solving, leveraging reasoning, planning, and tool use to accomplish complex tasks.

**Approach**

Beyond text-based applications, these capabilities are increasingly being extended to visual domains, where visual agents ground their decisions and actions in images, videos, and interactive feedback.

**Key Innovation**

Formulates an integrated mechanism leveraging Large Language Model, Accomplish Complex.

**Results**

Not specified in the available abstract.

**Applications**

High-resolution real-time visual perception, automated 3D reconstruction, and embodied vision.

**Limitations**

Not specified in the available abstract.

---

## 6. LoopCA: Joint Embodied 4D World Modeling with Looped Computation and Aligned Camera-Action Control

Authors: Shu Han, Bohan Li, Shuaiwei Wang, Gen Li, Hangyu Li, Yu Dong, Ji Wu, Hao Zhao, Xiaopeng Li

Publication: 2026-11-30T18:59:29Z

Category: cs.CV, cs.RO

Relevance Score: 0.77

Paper: [arXiv:2611.41903](https://arxiv.org/abs/2611.41903v1) | [PDF](https://arxiv.org/pdf/2611.41903v1)

### Summary

First, joint appearance-geometry generation increases both parameters and latency with depth, making deployment on robots costly. We present LoopCA, a looped dual-stream diffusion Transformer for efficient and accurate 4D world modeling under generalized camera-action control. Video diffusion Transformers have become the mainstream backbone for such models, but face two challenges in robotics. These results establish LoopCA as an efficient, accurate, and controllable 4D world model for robotics. Anticipating how actions and cameras reshape the observed world is central to embodied intelligence. Joint embodied 4D world models achieve this by predicting future appearance and 3D geometry, serving as learned simulators for policy training and data generation.

### Key Concepts

* World Model
* Manipulation
* Embodied Intelligence
* Camera-action Control
* Action Fields Raafs
* Actions Cameras

### Technical Insights

**Problem**

First, joint appearance-geometry generation increases both parameters and latency with depth, making deployment on robots costly.

**Approach**

We present LoopCA, a looped dual-stream diffusion Transformer for efficient and accurate 4D world modeling under generalized camera-action control.

**Key Innovation**

Formulates an integrated mechanism leveraging World Model, Manipulation.

**Results**

Not specified in the available abstract.

**Applications**

Autonomous robotic manipulation, sim-to-real transfer, and agile mobile navigation systems. High-resolution real-time visual perception, automated 3D reconstruction, and embodied vision.

**Limitations**

Not specified in the available abstract.

---

## 7. SelfGuard: Self-Supervised Deviation Modeling for Multi-Modal Jailbreak Detection

Authors: Chenchen Jing, Hongli Guo, Huarong Jia, Tianwei Bai, Che Sun, Yang Liu, Chunhua Shen

Publication: 2026-11-30T18:59:51Z

Category: cs.AI

Relevance Score: 0.76

Paper: [arXiv:2611.41910](https://arxiv.org/abs/2611.41910v1) | [PDF](https://arxiv.org/pdf/2611.41910v1)

### Summary

Multi-modal large language models (MLLMs) achieve strong vision-language reasoning ability but remain vulnerable to jailbreak attacks that exploit subtle cross-modal cues to bypass safety mechanisms. We propose SelfGuard, a self-supervised framework, which models benign multi-modal regularities and learns to score structured violations via controlled pseudo-harmful deviations. In this paper, we cast multi-modal jailbreak detection as self-supervised deviation modeling and learn generalizable deviation signals from benign data only. The code is available at https://github.com/jingchenchen/SelfGuard. Detecting such attacks is difficult because harmful data are scarce and rapidly evolving, while detectors trained on known patterns often fail to generalize. SelfGuard synthesizes pseudo-harmful samples via controlled transformations that target three signature cues, cross-modal semantic inconsistency, format manipulation, and semantic toxicity.

### Key Concepts

* Multi-modal
* Self-supervised Learning
* Manipulation
* Achieve Strong
* Aggregating Task-specific
* Attacks Difficult

### Technical Insights

**Problem**

Multi-modal large language models (MLLMs) achieve strong vision-language reasoning ability but remain vulnerable to jailbreak attacks that exploit subtle cross-modal cues to bypass safety mechanisms.

**Approach**

We propose SelfGuard, a self-supervised framework, which models benign multi-modal regularities and learns to score structured violations via controlled pseudo-harmful deviations.

**Key Innovation**

Formulates an integrated mechanism leveraging Multi-modal, Self-supervised Learning.

**Results**

Not specified in the available abstract.

**Applications**

Autonomous agentic reasoning, multi-agent coordination, and decision-support platforms.

**Limitations**

Not specified in the available abstract.

---

## 8. A Self-Hosted, Time-Budgeted Agent for Lean Proof Refactoring with an Open-Weight Model

Authors: Ke Zhang, Pengzhen Lin, Zhouxing Shi, Maziar Raissi

Publication: 2026-11-30T18:27:01Z

Category: cs.AI

Relevance Score: 0.74

Paper: [arXiv:2611.41820](https://arxiv.org/abs/2611.41820v1) | [PDF](https://arxiv.org/pdf/2611.41820v1)

### Summary

A single open-weight LLM, Qwen3.8-Flash-Next in its FP8 release without fine-tuning, is served with vLLM on four A100 80 GB GPUs and drives one tool-calling agent per problem, while the node's CPUs compile, measure and search around it. A single open-weight LLM, Qwen3.8-Flash-Next in its FP8 release without fine-tuning, is served with vLLM on four A100 80 GB GPUs and drives one tool-calling agent per problem, while the node's CPUs compile, measure and search around it. The agent edits the reference proof through tools that compile and score it in the problem's own Lean project, and every valid proof is kept as a scored candidate. Code: https://github.com/grenadeComing/lean-refactor-arena

### Key Concepts

* Zero-shot
* Arena General
* Best Candidate
* Cache Evict
* Cached Prefixes
* Submitted Proofs

### Technical Insights

**Problem**

A single open-weight LLM, Qwen3.8-Flash-Next in its FP8 release without fine-tuning, is served with vLLM on four A100 80 GB GPUs and drives one tool-calling agent per problem, while the node's CPUs compile, measure and search around it.

**Approach**

A single open-weight LLM, Qwen3.8-Flash-Next in its FP8 release without fine-tuning, is served with vLLM on four A100 80 GB GPUs and drives one tool-calling agent per problem, while the node's CPUs compile, measure and search around it.

**Key Innovation**

Formulates an integrated mechanism leveraging Zero-shot, Arena General.

**Results**

Not specified in the available abstract.

**Applications**

Autonomous agentic reasoning, multi-agent coordination, and decision-support platforms.

**Limitations**

Not specified in the available abstract.

---

## 9. Harness^2: Building Robotic Harnesses with a VLM Harness for Fine-Grained Manipulation

Authors: Zekai Li, Jiayi Yu, Jinlu Zhang, Leyao Wei, Xinze Liu, Zekun Qi, Yuxuan Wan, Luyang Niu, Sikai Liang, Ruixi Yu, Xuchuan Chen, Zhuo Cao, Dairu Liu, Yintianrun Zhang, YingSheng Zhang, He Wang, Yizhou Wang, Li Yi

Publication: 2026-11-30T18:39:03Z

Category: cs.RO

Relevance Score: 0.73

Paper: [arXiv:2611.41846](https://arxiv.org/abs/2611.41846v1) | [PDF](https://arxiv.org/pdf/2611.41846v1)

### Summary

Addressing critical demands in Robotics, this research investigates robot agents built on vision-language models (vlms) now lead general manipulation benchmarks, yet they still fail at fine-grained manipulation, where success depends on millimeter alignment and stable contact. We present Harness^2, in which a coding agent takes over this engineering. On eight fine-grained RoboDojo tasks, Harness^2 raises average success to 69.0% from 38.5% for the best previous performance per task; on a real dual-arm robot, without real-robot demonstrations, it outperforms a VLA trained on 100 real demonstrations per task on both insertion tasks. Robot agents built on vision-language models (VLMs) now lead general manipulation benchmarks, yet they still fail at fine-grained manipulation, where success depends on millimeter alignment and stable contact.

### Key Concepts

* Reinforcement Learning
* Manipulation
* Agent Builds
* Agent Takes
* Agent Used
* Alignment Stable

### Technical Insights

**Problem**

Addresses foundational constraints in Robotics and existing computational workflows.

**Approach**

We present Harness^2, in which a coding agent takes over this engineering.

**Key Innovation**

Formulates an integrated mechanism leveraging Reinforcement Learning, Manipulation.

**Results**

On eight fine-grained RoboDojo tasks, Harness^2 raises average success to 69.0% from 38.5% for the best previous performance per task; on a real dual-arm robot, without real-robot demonstrations, it outperforms a VLA trained on 100 real demonstrations per task on both insertion tasks.

**Applications**

Autonomous robotic manipulation, sim-to-real transfer, and agile mobile navigation systems.

**Limitations**

Not specified in the available abstract.

---

## 10. FormalGen: Agentic formalization and verification of physical mechanisms for compositional design

Authors: Lee Marom, Markus J. Buehler

Publication: 2026-11-30T18:24:26Z

Category: cs.AI, cond-mat.mtrl-sci, cs.LO

Relevance Score: 0.73

Paper: [arXiv:2611.41809](https://arxiv.org/abs/2611.41809v1) | [PDF](https://arxiv.org/pdf/2611.41809v1)

### Summary

Addressing critical demands in Artificial Intelligence, this research investigates artificial intelligence (ai) is undergoing a transition from open-ended to formal mathematical reasoning. Here we introduce FormalGen, a multi-agent framework that brings this paradigm to physics-driven design, applied to multiscale materials. From 8 to 32 mechanisms, proofs of individual laws increase fourfold while two-mechanism chains certified by proof reuse increase 27-fold, a basis for cumulative discovery. Artificial intelligence (AI) is undergoing a transition from open-ended to formal mathematical reasoning. Can a similar transition be achieved in the physical sciences, where discovery also requires constructing, composing and testing representations of physical reality?

### Key Concepts

* Achieved Physical
* Applied Multiscale
* Artificial Intelligence
* Bamboo Graded-wall
* Basis Cumulative
* Behavioral Claims

### Technical Insights

**Problem**

Addresses foundational constraints in Artificial Intelligence and existing computational workflows.

**Approach**

Here we introduce FormalGen, a multi-agent framework that brings this paradigm to physics-driven design, applied to multiscale materials.

**Key Innovation**

Formulates an integrated mechanism leveraging Achieved Physical, Applied Multiscale.

**Results**

Not specified in the available abstract.

**Applications**

Autonomous agentic reasoning, multi-agent coordination, and decision-support platforms.

**Limitations**

Not specified in the available abstract.

---
