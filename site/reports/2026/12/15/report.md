# Daily Tech Intelligence

## 15 December 2026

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

## 1. AtomHarness: Atomic-Level Harnessing for Efficient Agentic Robots

Authors: Wenrui Bao, Anh Dao, Chetan Choudhary, Huanrui Yang, Di Wu, Yuzhang Shang

Publication: 2026-12-14T18:59:36Z

Category: cs.RO, cs.AI, cs.CL

Relevance Score: 0.84

Paper: [arXiv:2612.22959](https://arxiv.org/abs/2612.22959v1) | [PDF](https://arxiv.org/pdf/2612.22959v1)

### Summary

However, this robustness comes from calling the LLM at every step, which makes them expensive and slow. Based on this finding, we propose AtomHarness, an agentic robot organized around atoms instead of per-step LLM calls. Such systems are robust where end-to-end policies are not. Without task memory or fine-tuning, AtomHarness raises the success rate of a frozen π_{0.5} by 48.0 points on LIBERO-PRO and 15.8 points on RoboTwin 2.0, and matches Harness VLA on LIBERO-PRO with one seventh of the LLM calls and about 80 times fewer input tokens. Agentic robots have rapidly gained traction in robot manipulation. An LLM agent perceives the scene through tools and controls the arm with analytic primitives, often with a frozen vision-language-action model (VLA) as one more primitive.

### Key Concepts

* Manipulation
* Agentic Robot
* According Strengths
* Actions Atoms
* Actually Needed
* Agent Invoked

### Technical Insights

**Problem**

However, this robustness comes from calling the LLM at every step, which makes them expensive and slow.

**Approach**

Based on this finding, we propose AtomHarness, an agentic robot organized around atoms instead of per-step LLM calls.

**Key Innovation**

Formulates an integrated mechanism leveraging Manipulation, Agentic Robot.

**Results**

Not specified in the available abstract.

**Applications**

Autonomous robotic manipulation, sim-to-real transfer, and agile mobile navigation systems. Next-generation large language model workflows, retrieval-augmented intelligence, and structured document parsing.

**Limitations**

Not specified in the available abstract.

---

## 2. Scaling Native Robot Control in Foundation Models from Pre-Training to Real-Time Deployment

Authors: Manyuan Zhang, Pingrui Zhang, Jinjia Lin, Guanglu Wan, Jie Hu

Publication: 2026-12-14T18:58:03Z

Category: cs.RO

Relevance Score: 0.77

Paper: [arXiv:2612.22941](https://arxiv.org/abs/2612.22941v1) | [PDF](https://arxiv.org/pdf/2612.22941v1)

### Summary

Despite 3x fewer parameters than PEAR-27B, SPAR-9B reaches 99.55% (zero-CoT Fast) and 99.15% (Think) on LIBERO, 89.71% on LIBERO-Plus, 80.25% on OOD LIBERO-Pro (+27.0 pp over pi_0.5), and 12.27% overall on full dual-arm RoboDojo with non-zero success on 24/54 tasks (2.95x PEAR-27B), while improving 16-benchmark VLM accuracy by +5.09 pp over Base. We present SPAR (Scaling Pre-training for native Agentic Robot-use), a full-pipeline training paradigm and real-time inference system spanning Continual Pre-Training (CPT), Multi-Task Multimodal Co-SFT, Multi-Turn Agentic RL, and Sub-100 ms Edge Deployment. Full-lifecycle training internalizes 3D spatial control from System 2 into System 1: zero-CoT outperforms Think mode on LIBERO and LIBERO-Pro, and runs at 92.0 ms/step (>10 Hz, 12.3x speedup) on one consumer RTX 5090D GPU.

### Key Concepts

* Accuracy Base
* Non-zero Success
* Think Libero
* Tokens Context
* Tokens Simulation
* Train Spar

### Technical Insights

**Problem**

Despite 3x fewer parameters than PEAR-27B, SPAR-9B reaches 99.55% (zero-CoT Fast) and 99.15% (Think) on LIBERO, 89.71% on LIBERO-Plus, 80.25% on OOD LIBERO-Pro (+27.0 pp over pi_0.5), and 12.27% overall on full dual-arm RoboDojo with non-zero success on 24/54 tasks (2.95x PEAR-27B), while improving 16-benchmark VLM accuracy by +5.09 pp over Base.

**Approach**

We present SPAR (Scaling Pre-training for native Agentic Robot-use), a full-pipeline training paradigm and real-time inference system spanning Continual Pre-Training (CPT), Multi-Task Multimodal Co-SFT, Multi-Turn Agentic RL, and Sub-100 ms Edge Deployment.

**Key Innovation**

Formulates an integrated mechanism leveraging Accuracy Base, Non-zero Success.

**Results**

Full-lifecycle training internalizes 3D spatial control from System 2 into System 1: zero-CoT outperforms Think mode on LIBERO and LIBERO-Pro, and runs at 92.0 ms/step (>10 Hz, 12.3x speedup) on one consumer RTX 5090D GPU.

**Applications**

Autonomous robotic manipulation, sim-to-real transfer, and agile mobile navigation systems.

**Limitations**

Not specified in the available abstract.

---

## 3. PRIORA: Integrating Multimodal Reasoning and Learned Action Priors for Generalist Robot Manipulation

Authors: Yuanzhe Ni, Zhangzheng Tu, Yao Mu

Publication: 2026-12-14T18:57:45Z

Category: cs.RO

Relevance Score: 0.77

Paper: [arXiv:2612.22936](https://arxiv.org/abs/2612.22936v1) | [PDF](https://arxiv.org/pdf/2612.22936v1)

### Summary

However, manipulation tasks often involve complex physical interactions that are difficult to specify explicitly in natural language or code. We introduce PRIORA, a RUA harness built around an MLLM. Action foundation models learn such behaviors from interaction data but may struggle with complex task reasoning and failure recovery. Across the four non-Open dimensions, mean success rates are 89.31% for PRIORA-Full and 85.42% for PRIORA-RGB, a variant designed for the RoboDojo Agent Track. Robot-use-agents (RUAs) built on multimodal large language models (MLLMs) can reason about tasks and generate control programs. PRIORA integrates multimodal reasoning and learned action priors through a shared action interface.

### Key Concepts

* Foundation Model
* Manipulation
* Action Priors
* Action Foundation
* Action Generation
* Action Interface

### Technical Insights

**Problem**

However, manipulation tasks often involve complex physical interactions that are difficult to specify explicitly in natural language or code.

**Approach**

We introduce PRIORA, a RUA harness built around an MLLM.

**Key Innovation**

Formulates an integrated mechanism leveraging Foundation Model, Manipulation.

**Results**

Not specified in the available abstract.

**Applications**

Autonomous robotic manipulation, sim-to-real transfer, and agile mobile navigation systems.

**Limitations**

Not specified in the available abstract.

---

## 4. Don't Retrain, Re-Frame: Kinematic Re-Anchoring as a Geometric Interface for Spatial Generalization of Frozen VLAs

Authors: Wenxuan Hu, Zhiguo Zeng

Publication: 2026-12-14T18:59:19Z

Category: cs.RO

Relevance Score: 0.75

Paper: [arXiv:2612.22954](https://arxiv.org/abs/2612.22954v1) | [PDF](https://arxiv.org/pdf/2612.22954v1)

### Summary

Addressing critical demands in Natural Language Processing, this research investigates dual-system robot architectures pair a slow planner (system 2) that knows what to manipulate and where it is with a fast vision-language-action (vla) policy (system 1) that knows how. We propose a geometric interface. Geometric messages are a training-free first tier for frozen VLAs, to try before step-by-step planning. Dual-system robot architectures pair a slow planner (System 2) that knows what to manipulate and where it is with a fast vision-language-action (VLA) policy (System 1) that knows how. VLAs fine-tuned from a few demonstrations fail when an object is moved from its demonstrated position, yet current interfaces carry no coordinate frame, require training the low-level policy, or take the skill away from it.

### Key Concepts

* Large Language Model
* Real Images
* True Offsets
* Try Step-by-step
* Twentieth LLM
* Two-call Harness

### Technical Insights

**Problem**

Addresses foundational constraints in Natural Language Processing and existing computational workflows.

**Approach**

We propose a geometric interface.

**Key Innovation**

Formulates an integrated mechanism leveraging Large Language Model, Real Images.

**Results**

Not specified in the available abstract.

**Applications**

Autonomous robotic manipulation, sim-to-real transfer, and agile mobile navigation systems. Next-generation large language model workflows, retrieval-augmented intelligence, and structured document parsing.

**Limitations**

Not specified in the available abstract.

---

## 5. LinkAgent 1.0: Bridging Continuous Human-Robot Interaction and Long-Horizon Embodied Task Execution

Authors: Fan Bai, Zhe Wang, Yu Gu, Wuyang Li, Junqi Yang, Shuailin Li, Yang Zeng, Linsheng Zhou, Boquan Zheng, Tianze Wang, Yanliang Wang, Xudong Li, Tianyi Zhu, Yinuo Li, Haojie Zhang, Shu Wang, Xiaoye Qu, Zhijun Tu, Zhouping Yin, Mingguo Hu, Zhenghao Yuan, Xiong Wang, Tian Wang, Yali Li, Xinghao Chen, Xiaosong Li

Publication: 2026-12-14T17:42:23Z

Category: cs.RO

Relevance Score: 0.75

Paper: [arXiv:2612.22771](https://arxiv.org/abs/2612.22771v1) | [PDF](https://arxiv.org/pdf/2612.22771v1)

### Summary

However, speaker switching and interruptions often cause requirements to be misattributed and unfinished topics to be lost, while long-horizon execution demands tracking step dependencies, adapting to mid-task changes, and verifying goal completion. To bridge this gap, we propose LinkAgent 1.0, an embodied multi-agent framework that closes the loop between user interaction and physical execution. Finally, real-robot deployments on the AgiBot A3 Ultra humanoid robot in hotel reception and guided tour scenarios demonstrate the feasibility of coordinating continuous interaction with long-horizon execution in practice. As robots are deployed at scale in real-world services, they must track evolving requirements from multiple users across interleaved topics and execute long-horizon tasks from environmental feedback.

### Key Concepts

* Long-horizon Execution
* Timing Recall
* Topics Execute
* Topics Lost
* Topics Route
* Tour Scenarios

### Technical Insights

**Problem**

However, speaker switching and interruptions often cause requirements to be misattributed and unfinished topics to be lost, while long-horizon execution demands tracking step dependencies, adapting to mid-task changes, and verifying goal completion.

**Approach**

To bridge this gap, we propose LinkAgent 1.0, an embodied multi-agent framework that closes the loop between user interaction and physical execution.

**Key Innovation**

Formulates an integrated mechanism leveraging Long-horizon Execution, Timing Recall.

**Results**

Not specified in the available abstract.

**Applications**

Autonomous robotic manipulation, sim-to-real transfer, and agile mobile navigation systems.

**Limitations**

Not specified in the available abstract.

---

## 6. ImPress: Imitation Learning from VR Human Demonstrations via Contact Pressure-Guided Retargeting

Authors: Yuemin Mao, Richard Xu, Uksang Yoo, Romina Mir, Kalie Ching, Jonathan Francis, Jeffrey Ichnowski

Publication: 2026-12-14T18:57:03Z

Category: cs.RO

Relevance Score: 0.75

Paper: [arXiv:2612.22931](https://arxiv.org/abs/2612.22931v1) | [PDF](https://arxiv.org/pdf/2612.22931v1)

### Summary

Addressing critical demands in Robotics, this research investigates dexterous manipulation depends on how the hand interacts with an object and how the object interacts with its surroundings. We present ImPress, a framework built around contact pressure for learning dexterous robot manipulation from immersive virtual reality (VR) human demonstrations. Project videos are at https://vr-impress.github.io/. Dexterous manipulation depends on how the hand interacts with an object and how the object interacts with its surroundings. Contact pressure provides a representation of these interactions and can guide their transfer from humans to robots. First, the ImPress demonstration collection pipeline lets operators demonstrate manipulation tasks directly inside a physics simulator, recording dense contact pressure fields without instrumenting the hands or objects.

### Key Concepts

* Imitation Learning
* Reinforcement Learning
* Dexterous Manipulation
* Manipulation
* Contact Pressure
* Trajectories Fine-tunes

### Technical Insights

**Problem**

Addresses foundational constraints in Robotics and existing computational workflows.

**Approach**

We present ImPress, a framework built around contact pressure for learning dexterous robot manipulation from immersive virtual reality (VR) human demonstrations.

**Key Innovation**

Formulates an integrated mechanism leveraging Imitation Learning, Reinforcement Learning.

**Results**

Not specified in the available abstract.

**Applications**

Autonomous robotic manipulation, sim-to-real transfer, and agile mobile navigation systems.

**Limitations**

Not specified in the available abstract.

---

## 7. Playing to Their Strengths: Matching Task Objectives to Humanoid Motion-Tracker Capabilities

Authors: Xialin He, Runpei Dong, Wentao Ni, Saurabh Gupta, Ruihan Yang, C. Karen Liu

Publication: 2026-12-14T18:10:43Z

Category: cs.RO

Relevance Score: 0.75

Paper: [arXiv:2612.22832](https://arxiv.org/abs/2612.22832v1) | [PDF](https://arxiv.org/pdf/2612.22832v1)

### Summary

Addressing critical demands in Robotics, this research investigates long-horizon humanoid tasks need diverse capabilities, such as accurate wrist tracking for manipulation, whole-body interaction to carry large objects, and precise foot placement on stairs. We introduce MATCHA, a scheduler that takes the best of existing trackers to finish a task as the user wants. On the real G1, MATCHA completes 28 of 30 online runs, against 14 for the hand-written switch. Long-horizon humanoid tasks need diverse capabilities, such as accurate wrist tracking for manipulation, whole-body interaction to carry large objects, and precise foot placement on stairs. Many pretrained motion trackers exist, but each excels at only some.

### Key Concepts

* Manipulation
* Hand-written Switch
* LLM Agent
* Unitree Weights
* Unused Matcha
* User Wants

### Technical Insights

**Problem**

Addresses foundational constraints in Robotics and existing computational workflows.

**Approach**

We introduce MATCHA, a scheduler that takes the best of existing trackers to finish a task as the user wants.

**Key Innovation**

Formulates an integrated mechanism leveraging Manipulation, Hand-written Switch.

**Results**

Not specified in the available abstract.

**Applications**

Autonomous robotic manipulation, sim-to-real transfer, and agile mobile navigation systems.

**Limitations**

Not specified in the available abstract.

---

## 8. Surround: Camera-Controllable 360° Video Generation from Sparse Views via Persistent 3D Conditioning

Authors: Khiem Vuong, Nikhil Keetha, Johannes Schönberger, Lorenzo Bertoni, Christian Richardt, Samuel Rota Bulò, Deva Ramanan, Srinivasa Narasimhan, Peter Kontschieder, Peter Hedman

Publication: 2026-12-14T18:55:40Z

Category: cs.CV

Relevance Score: 0.73

Paper: [arXiv:2612.22924](https://arxiv.org/abs/2612.22924v1) | [PDF](https://arxiv.org/pdf/2612.22924v1)

### Summary

Addressing critical demands in Machine Learning, this research investigates generating camera-controllable 360° video from a few perspective images enables immersive exploration of real-world scenes. We propose Surround, which generates camera-controllable 360° video from a variable number of unordered perspective images by fine-tuning a pretrained video diffusion model with minimal changes. Existing novel-view synthesis (NVS) methods often combine 3D reconstruction with video diffusion priors, but generate perspective videos with a narrow field of view. We further distill Surround into a few-step autoregressive generator that streams long 360° video at up to 6.8 frames per second. It also surpasses existing 360° generative methods in video quality and camera control, and its videos yield better 3D Gaussian Splatting reconstructions than those of perspective methods.

### Key Concepts

* Diffusion Model
* Gaussian Splatting
* Camera Control
* Camera-controllable Video
* Field View
* Nvs Methods

### Technical Insights

**Problem**

Addresses foundational constraints in Machine Learning and existing computational workflows.

**Approach**

We propose Surround, which generates camera-controllable 360° video from a variable number of unordered perspective images by fine-tuning a pretrained video diffusion model with minimal changes.

**Key Innovation**

Existing novel-view synthesis (NVS) methods often combine 3D reconstruction with video diffusion priors, but generate perspective videos with a narrow field of view.

**Results**

We further distill Surround into a few-step autoregressive generator that streams long 360° video at up to 6.8 frames per second.

**Applications**

High-resolution real-time visual perception, automated 3D reconstruction, and embodied vision.

**Limitations**

Not specified in the available abstract.

---

## 9. Track Action Model: Repurposing a 3D Point Tracker as a Generalizable Manipulation Policy

Authors: Jini Yang, Chenglin Cui, Seungryong Kim, Changjae Oh

Publication: 2026-12-14T18:58:06Z

Category: cs.CV

Relevance Score: 0.73

Paper: [arXiv:2612.22942](https://arxiv.org/abs/2612.22942v1) | [PDF](https://arxiv.org/pdf/2612.22942v1)

### Summary

Addressing critical demands in Robotics, this research investigates we present track action model (tam), which repurposes a pretrained video-diffusion 3d point tracker into a manipulation policy. We present Track Action Model (TAM), which repurposes a pretrained video-diffusion 3D point tracker into a manipulation policy. Trained only on synthetic data, TAM transfers zero-shot to real-world tasks with occlusion, distractors, and pouring, outperforming a video-generation pipeline and a simulation-trained VLM-based policy. Keeping dense track supervision during action learning improves both forecasting accuracy and task success. From a single RGB-D observation and an instruction, TAM forecasts dense 3D scene motion anchored to the initial scene, and its action head reads these motion latents at task-relevant points to predict a complete sequence of robot poses and gripper commands.

### Key Concepts

* Zero-shot
* Manipulation
* Action Head
* Action Learning
* Adapts Layouts
* Anchored Initial

### Technical Insights

**Problem**

Addresses foundational constraints in Robotics and existing computational workflows.

**Approach**

We present Track Action Model (TAM), which repurposes a pretrained video-diffusion 3D point tracker into a manipulation policy.

**Key Innovation**

Formulates an integrated mechanism leveraging Zero-shot, Manipulation.

**Results**

Not specified in the available abstract.

**Applications**

Autonomous robotic manipulation, sim-to-real transfer, and agile mobile navigation systems. High-resolution real-time visual perception, automated 3D reconstruction, and embodied vision.

**Limitations**

Not specified in the available abstract.

---

## 10. Spotlight-WAM: Interaction Grounding for Few-Shot Robot Manipulation

Authors: Shin-Fang Chng, Hanwen Yang, Zirui Wang, Huangying Zhan, Yi Xu

Publication: 2026-12-14T18:49:33Z

Category: cs.RO, cs.CV

Relevance Score: 0.73

Paper: [arXiv:2612.22905](https://arxiv.org/abs/2612.22905v1) | [PDF](https://arxiv.org/pdf/2612.22905v1)

### Summary

Adapting them to a new robot embodiment or task, however, often requires costly demonstrations. We present Spotlight-WAM, which employs interaction grounding as a prior to specify what to act on at each stage of the task. With one demonstration per task on LIBERO, we find that nearly 30% of failures in a video-pretrained WAM arise from acting on the wrong object or at the wrong stage. Moreover, the prior benefits different WAM backbones, remains effective with action-only inference, and improves out-of-distribution generalization. World-action models (WAMs), which jointly predict robot actions and future visual observations, have emerged as a promising approach to robot manipulation.

### Key Concepts

* Manipulation
* Interaction Grounding
* Achieving Highest
* Act Stage
* Acting Wrong
* Action-only Inference

### Technical Insights

**Problem**

Adapting them to a new robot embodiment or task, however, often requires costly demonstrations.

**Approach**

We present Spotlight-WAM, which employs interaction grounding as a prior to specify what to act on at each stage of the task.

**Key Innovation**

Formulates an integrated mechanism leveraging Manipulation, Interaction Grounding.

**Results**

Not specified in the available abstract.

**Applications**

Autonomous robotic manipulation, sim-to-real transfer, and agile mobile navigation systems. High-resolution real-time visual perception, automated 3D reconstruction, and embodied vision.

**Limitations**

Not specified in the available abstract.

---
