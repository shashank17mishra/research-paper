# Daily Tech Intelligence

## 24 December 2026

### Today's Overview

10 research papers analyzed.

Topics:

* Artificial Intelligence
* Machine Learning
* Natural Language Processing
* Robotics

![Daily Research Infographic](infographic.png)

### Visual Intelligence Templates

* **Template 3: Gen-Z Spotlight Broadside (Primary)**: [View High-Res](infographic_spotlight.png)
* **Template 2: Modern Tech Studio**: [View High-Res](infographic_modern.png)
* **Template 1: Editorial Research Journal**: [View High-Res](infographic_editorial.png)

---

## 1. TacSpace: Kinematic Hand-Cloud Querying with Spatial Tactile-Geometric Fusion for Contact-Rich Dexterous Manipulation

Authors: Xingting Li, Yifan Han, Yue Yuan, Wei Hou, Han Liu, Congsheng Xu, Chuqiao Lyu, Shoujie Li, Wenbo Ding

Publication: 2026-12-23T18:05:30Z

Category: cs.RO

Relevance Score: 0.78

Paper: [arXiv:2612.39639](https://arxiv.org/abs/2612.39639v1) | [PDF](https://arxiv.org/pdf/2612.39639v1)

### Summary

Contact-rich dexterous manipulation requires accurate geometric alignment and fine-grained multi-finger force regulation, yet single-view 3D policies suffer from hand self-occlusion and lack direct contact feedback. We present TacSpace, a language-conditioned, hand-anchored 3D visual-tactile policy framework. Project page and videos are available at https://tacspace2026.github.io. Existing visual-tactile methods often omit full 3D hand morphology or pool visual and tactile features globally, failing to link fingertip forces with local object geometry. Using forward kinematics, TacSpace samples the articulated hand surface into both the RGB-D scene cloud and three-axis fingertip tactile cloud in a shared robot-base frame, completing occluded hand geometry while establishing shared 3D anchors for spatially aligned scene and tactile encoding.

### Key Concepts

* Zero-shot
* Dexterous Manipulation
* Manipulation
* Contact Feedback
* Stable Contact-phase
* State Global

### Technical Insights

**Problem**

Contact-rich dexterous manipulation requires accurate geometric alignment and fine-grained multi-finger force regulation, yet single-view 3D policies suffer from hand self-occlusion and lack direct contact feedback.

**Approach**

We present TacSpace, a language-conditioned, hand-anchored 3D visual-tactile policy framework.

**Key Innovation**

Formulates an integrated mechanism leveraging Zero-shot, Dexterous Manipulation.

**Results**

Not specified in the available abstract.

**Applications**

Autonomous robotic manipulation, sim-to-real transfer, and agile mobile navigation systems.

**Limitations**

Not specified in the available abstract.

---

## 2. Marlin: Recurrent KV Memory for Looped Language Models

Authors: Konstantinos Sarantinos, Gregory Sarantinos

Publication: 2026-12-23T18:46:32Z

Category: cs.CL, cs.LG

Relevance Score: 0.76

Paper: [arXiv:2612.39723](https://arxiv.org/abs/2612.39723v1) | [PDF](https://arxiv.org/pdf/2612.39723v1)

### Summary

Addressing critical demands in Machine Learning, this research investigates pretrained looped language models reuse shared transformer blocks per token, but achieve 0.0% accuracy on unseen zero-leakage two-hop queries without chain-of-thought (cot). We introduce Marlin, a parameter-free recurrent KV memory mechanism for looped decoding. Overwriting one fixed register on Markovian chains maintains 100% zero-shot accuracy up to 100 hops after short-chain training. Once equipped with manifold-aligned recurrent KV memory, pretrained looped Transformers execute multi-hop reasoning without explicit CoT. Pretrained looped language models reuse shared Transformer blocks per token, but achieve 0.0% accuracy on unseen zero-leakage two-hop queries without chain-of-thought (CoT). This failure stems from two bottlenecks.

### Key Concepts

* Zero-shot
* Decoding Phase
* Embedding Manifold
* Hidden States
* Prefix Slots
* Pretrained Looped

### Technical Insights

**Problem**

Addresses foundational constraints in Machine Learning and existing computational workflows.

**Approach**

We introduce Marlin, a parameter-free recurrent KV memory mechanism for looped decoding.

**Key Innovation**

Formulates an integrated mechanism leveraging Zero-shot, Decoding Phase.

**Results**

Overwriting one fixed register on Markovian chains maintains 100% zero-shot accuracy up to 100 hops after short-chain training.

**Applications**

Next-generation large language model workflows, retrieval-augmented intelligence, and structured document parsing.

**Limitations**

Not specified in the available abstract.

---

## 3. Learning Efficient Linguistic Protocols for Agent Communication

Authors: Zheng Wei Lim, Ivan Titov

Publication: 2026-12-23T18:26:43Z

Category: cs.CL, cs.MA

Relevance Score: 0.76

Paper: [arXiv:2612.39676](https://arxiv.org/abs/2612.39676v1) | [PDF](https://arxiv.org/pdf/2612.39676v1)

### Summary

Addressing critical demands in Artificial Intelligence, this research investigates large language model (llm) agents often exchange verbose and redundant messages, incurring substantial computational overhead. We propose Efficient Linguistic Protocols for Agent Communication (ELPAC), a lightweight framework that accounts for three dimensions of communication efficiency: sender output length, receiver processing effort, and architecture-specific decoding efficiency. Together, our work highlights the potential of natural language protocols for efficient and human-auditable multi-agent communication. Large language model (LLM) agents often exchange verbose and redundant messages, incurring substantial computational overhead. Yet shorter messages can impose greater reasoning demands on their recipients, and messages of equal length can incur different decoding costs.

### Key Concepts

* Large Language Model
* Agent Communication
* Ablations Suggest
* Accepted Verification
* Accounts Dimensions
* Architecture-specific Decoding

### Technical Insights

**Problem**

Addresses foundational constraints in Artificial Intelligence and existing computational workflows.

**Approach**

We propose Efficient Linguistic Protocols for Agent Communication (ELPAC), a lightweight framework that accounts for three dimensions of communication efficiency: sender output length, receiver processing effort, and architecture-specific decoding efficiency.

**Key Innovation**

Formulates an integrated mechanism leveraging Large Language Model, Agent Communication.

**Results**

Not specified in the available abstract.

**Applications**

Next-generation large language model workflows, retrieval-augmented intelligence, and structured document parsing.

**Limitations**

Large language model (LLM) agents often exchange verbose and redundant messages, incurring substantial computational overhead.

---

## 4. Belief in Hand: Purely Tactile Object Reorientation from Unknown Initial Poses

Authors: Lennart Röstel, Johannes Pitz, Leon Sievers, Berthold Bäuml

Publication: 2026-12-23T18:53:43Z

Category: cs.RO, cs.AI

Relevance Score: 0.74

Paper: [arXiv:2612.39744](https://arxiv.org/abs/2612.39744v1) | [PDF](https://arxiv.org/pdf/2612.39744v1)

### Summary

Addressing critical demands in Machine Learning, this research investigates we study purely tactile, goal-conditioned in-hand reorientation: a multi-fingered robotic hand manipulates an object to a desired goal pose using only joint position and torque measurements, without vision. Unlike prior work, we give the agent no information about the initial object pose, so it must identify the pose through manipulation before it can reorient the object, all without dropping it. Our agent combines a learned particle-filter state estimator with a reinforcement learning policy conditioned on the full particle belief, both trained jointly from shared experience in simulation. The agent reaches a success rate of 92% in simulation and transfers zero-shot to a torque-controlled humanoid hand, reorienting challenging objects with success rates of 76% to 95%.

### Key Concepts

* Reinforcement Learning
* Zero-shot
* Manipulation
* Actor-critic
* Agent Combines
* Agent Information

### Technical Insights

**Problem**

Addresses foundational constraints in Machine Learning and existing computational workflows.

**Approach**

Unlike prior work, we give the agent no information about the initial object pose, so it must identify the pose through manipulation before it can reorient the object, all without dropping it.

**Key Innovation**

Formulates an integrated mechanism leveraging Reinforcement Learning, Zero-shot.

**Results**

Not specified in the available abstract.

**Applications**

Autonomous robotic manipulation, sim-to-real transfer, and agile mobile navigation systems.

**Limitations**

Not specified in the available abstract.

---

## 5. MimicNow: Full-Coverage, Large-Scale Motion Tracking in Minutes via World-Model Curricula

Authors: Yen-Jen Wang, Shuying Deng, Haozhe Jiang, S. Shankar Sastry, Haozhi Qi, Pieter Abbeel

Publication: 2026-12-23T18:59:52Z

Category: cs.RO, cs.AI, eess.SY

Relevance Score: 0.72

Paper: [arXiv:2612.39768](https://arxiv.org/abs/2612.39768v1) | [PDF](https://arxiv.org/pdf/2612.39768v1)

### Summary

While recent trackers cover most motions, full coverage remains costly: SuperMimic requires 19.6 GPU-hours for zero failures, whereas existing methods trained for 15 minutes still fail on 18 to 496 clips on average. We present MimicNow, a humanoid motion-tracking framework that trains in 15 minutes on one consumer GPU and tracks all 129,514 BONES-SEED clips in simulation with zero failures. Closing these remaining failures within minutes is difficult because failed clips vary across random seeds, making repeated full-library physics evaluation too slow, and because learned world models degrade near self-contact, compromising gradient-based policy updates. Across ten 15-minute runs on one RTX 5090, MimicNow achieves 0/129,514 simulated failures (78.4x fewer GPU-hours than SuperMimic) and transfers zero-shot to a physical Unitree G1 across several motions.

### Key Concepts

* World Model
* Zero-shot
* Accurate Minute
* Achieves Simulated
* Addresses Bottlenecks
* Approaches Contact

### Technical Insights

**Problem**

While recent trackers cover most motions, full coverage remains costly: SuperMimic requires 19.6 GPU-hours for zero failures, whereas existing methods trained for 15 minutes still fail on 18 to 496 clips on average.

**Approach**

We present MimicNow, a humanoid motion-tracking framework that trains in 15 minutes on one consumer GPU and tracks all 129,514 BONES-SEED clips in simulation with zero failures.

**Key Innovation**

Formulates an integrated mechanism leveraging World Model, Zero-shot.

**Results**

Not specified in the available abstract.

**Applications**

Autonomous robotic manipulation, sim-to-real transfer, and agile mobile navigation systems.

**Limitations**

Not specified in the available abstract.

---

## 6. SIEVE: Schema-Adaptive Moral Evidence Selection for Large Language Models

Authors: San Kim, Jihyun Lee, Yejin Jeon, Xiaoyuan Yi, Xing Xie

Publication: 2026-12-23T17:45:10Z

Category: cs.CL, cs.AI

Relevance Score: 0.72

Paper: [arXiv:2612.39601](https://arxiv.org/abs/2612.39601v1) | [PDF](https://arxiv.org/pdf/2612.39601v1)

### Summary

Addressing critical demands in Natural Language Processing, this research investigates moral judgments of large language models (llms) depend on which moral considerations are applied to a scenario, yet prompting methods leave this choice implicit and unlearned. We propose SIEVE (Schema-Informed Evidence Valuation and Exposure), which is a framework for scenario-adaptive selection of moral evidence. Grounded in Neo-Kohlbergian theory, SIEVE generates arguments from three complementary moral schemas, and a learned gate allocates how much of each argument a frozen target LLM observes. Ablations further show that the gains stem from the direction of allocation: which moral lens is emphasized for each scenario matters more than the amount of evidence the target sees.

### Key Concepts

* Reinforcement Learning
* Ablations Gains
* Achieves Best
* Allocates Argument
* Allocation Moral
* Applied Scenario

### Technical Insights

**Problem**

Addresses foundational constraints in Natural Language Processing and existing computational workflows.

**Approach**

We propose SIEVE (Schema-Informed Evidence Valuation and Exposure), which is a framework for scenario-adaptive selection of moral evidence.

**Key Innovation**

Formulates an integrated mechanism leveraging Reinforcement Learning, Ablations Gains.

**Results**

Not specified in the available abstract.

**Applications**

Next-generation large language model workflows, retrieval-augmented intelligence, and structured document parsing.

**Limitations**

Not specified in the available abstract.

---

## 7. Video Editing is a Coding Problem: Editing Videos via 3D Scene Programs

Authors: Zhengxuan Wei, Hanzhuo Huang, Xinghui Li, Xu Guo, Xunzhi Xiang, Zixuan Duan, Yucheng Wang, Qi Fan

Publication: 2026-12-23T17:47:33Z

Category: cs.CV

Relevance Score: 0.70

Paper: [arXiv:2612.39604](https://arxiv.org/abs/2612.39604v1) | [PDF](https://arxiv.org/pdf/2612.39604v1)

### Summary

As a result, they struggle under viewpoint changes, physics-grounded edits, and multi-instruction edits, and leave errors hard to inspect or fix. We build a two-loop editing workflow driven by general coding agents. Ours ranks first among general-purpose video editors on all four public benchmarks, which test instruction following, compositional editing, reasoning, and physical consistency. Instruction-guided video editing requires modifying target content while preserving unrelated structure and motion across time. Existing methods edit directly in pixel or latent space, packing 3D geometry, physical dynamics, and multi-step planning implicitly into neural weights. In contrast, our core idea is to shift video editing from pixels to executable 3D scene code.

### Key Concepts

* Video Editing
* Agent Evaluates
* Agent Lifts
* Agent Rapidly
* Build Two-loop
* Changes Physics-grounded Edits

### Technical Insights

**Problem**

As a result, they struggle under viewpoint changes, physics-grounded edits, and multi-instruction edits, and leave errors hard to inspect or fix.

**Approach**

We build a two-loop editing workflow driven by general coding agents.

**Key Innovation**

Formulates an integrated mechanism leveraging Video Editing, Agent Evaluates.

**Results**

Not specified in the available abstract.

**Applications**

High-resolution real-time visual perception, automated 3D reconstruction, and embodied vision.

**Limitations**

Not specified in the available abstract.

---

## 8. Less Precision, Less Forgetting: How Weight Precision Shapes Skill Retention During LLM Fine-Tuning

Authors: Eran Nahum, Alaa Maalouf

Publication: 2026-12-23T17:46:12Z

Category: cs.LG, cs.CL

Relevance Score: 0.70

Paper: [arXiv:2612.39602](https://arxiv.org/abs/2612.39602v1) | [PDF](https://arxiv.org/pdf/2612.39602v1)

### Summary

Addressing critical demands in Machine Learning, this research investigates fine-tuning teaches a language model new skills, but often at the cost of forgetting old ones. Existing approaches to reduce forgetting also come at a cost: low-rank adaptation and small learning rates can limit learning, while self-distillation fine-tuning (SDFT) reportedly requires about 2.5 times the FLOPs of supervised fine-tuning (SFT). Specifically, even when using the same precision for computation, storing these quantities in bfloat16 instead of float32 consistently reduced forgetting across all the full SFT configurations we tested, by up to 16.3 points on average, without necessarily compromising accuracy on the new task. It can change the scientific conclusions we draw about how language models learn and forget.

### Key Concepts

* Achieves Higher
* Adaptation Small
* Affect Forgetting
* Algorithm Achieves
* Algorithm Reverse
* Approaches Reduce

### Technical Insights

**Problem**

Addresses foundational constraints in Machine Learning and existing computational workflows.

**Approach**

Existing approaches to reduce forgetting also come at a cost: low-rank adaptation and small learning rates can limit learning, while self-distillation fine-tuning (SDFT) reportedly requires about 2.5 times the FLOPs of supervised fine-tuning (SFT).

**Key Innovation**

Formulates an integrated mechanism leveraging Achieves Higher, Adaptation Small.

**Results**

Specifically, even when using the same precision for computation, storing these quantities in bfloat16 instead of float32 consistently reduced forgetting across all the full SFT configurations we tested, by up to 16.3 points on average, without necessarily compromising accuracy on the new task.

**Applications**

Next-generation large language model workflows, retrieval-augmented intelligence, and structured document parsing.

**Limitations**

Not specified in the available abstract.

---

## 9. Asynchronous RL Done Right: Balance the Nodes Before Bounding Staleness

Authors: Kazuki Fujii, Hayate Iso, Yueying Li, Pavani Majety, Pantea Zardoshti, Zichao Yue, Shreya Gupta, Rahul Raman, Akash Mehra, Parth Mannan, Terry Kong, Jon Barker, Vitaly Kurin, Jorge Albericio Latorre, Preyesh Dalmia, Jonathan Raiman, Saurabh Mishra, Ashwath Aithal, Mohammad Shoeybi, Bita Darvish Rouhani

Publication: 2026-12-23T17:41:03Z

Category: cs.LG, cs.DC

Relevance Score: 0.70

Paper: [arXiv:2612.39594](https://arxiv.org/abs/2612.39594v1) | [PDF](https://arxiv.org/pdf/2612.39594v1)

### Summary

Multi-turn agentic RL exhibits the same bottleneck and queueing behavior, where higher in-flight concurrency raises empty-buffer staleness. How stale data affects stability remains unclear. Prior work focuses on upper bounds such as maximum weight staleness (W_{\max}), but staleness depends on how the train:rollout node ratio balances trainer consumption and rollout generation. We recommend balancing the node ratio first, then setting W_{\max} as an upper bound on staleness. Disaggregated asynchronous RL (Async RL) assigns training and rollout to dedicated GPU nodes to reduce GPU idle time in LLM post-training. We formalize how the node ratio shifts execution between train-bound and rollout-bound regimes and determines step time and staleness via a steady-state queueing relation, validating this analysis across 59 reasoning RL runs (Qwen3-4B, Qwen3-30B-A3B) and multi-turn agentic RL.

### Key Concepts

* Balancing Node
* Multi-turn Agentic
* Node Ratio
* Throughput Times Reduces
* Tight Max
* Time LLM

### Technical Insights

**Problem**

Multi-turn agentic RL exhibits the same bottleneck and queueing behavior, where higher in-flight concurrency raises empty-buffer staleness.

**Approach**

How stale data affects stability remains unclear.

**Key Innovation**

Formulates an integrated mechanism leveraging Balancing Node, Multi-turn Agentic.

**Results**

Not specified in the available abstract.

**Applications**

Low-power edge AI devices, embedded IoT sensor networks, and distributed on-device inference.

**Limitations**

Not specified in the available abstract.

---

## 10. A harness for evaluating coding agents that build surrogate models

Authors: Maxwell Bolt, Maurice Reimer, Ilias Bilionis

Publication: 2026-12-23T18:47:43Z

Category: cs.CE, cs.LG

Relevance Score: 0.70

Paper: [arXiv:2612.39727](https://arxiv.org/abs/2612.39727v1) | [PDF](https://arxiv.org/pdf/2612.39727v1)

### Summary

Each problem is run ten times at each level, so that reliability is reported as a pass rate with a stated credibility. Approximating these simulators with machine learning surrogates pays the cost of training upfront to create an approximate model that computes a forward solve in milliseconds. Powerful reasoning large language models with coding agent software, such as Codex and Claude Code, provide the foundation to automate time-intensive scientific machine learning tasks. Under this harness we find that coding agents are ready to take over the model-building part of the scientific machine learning expert's role on most of the problems we pose.

### Key Concepts

* Coding Agent
* Machine Learning
* Scientific Machine
* Surrogate Modeling
* Surrogate Problems Range
* Surrogates Pays

### Technical Insights

**Problem**

Each problem is run ten times at each level, so that reliability is reported as a pass rate with a stated credibility.

**Approach**

Approximating these simulators with machine learning surrogates pays the cost of training upfront to create an approximate model that computes a forward solve in milliseconds.

**Key Innovation**

Formulates an integrated mechanism leveraging Coding Agent, Machine Learning.

**Results**

Not specified in the available abstract.

**Applications**

Autonomous agentic reasoning, multi-agent coordination, and decision-support platforms.

**Limitations**

Not specified in the available abstract.

---
