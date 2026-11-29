# Daily Tech Intelligence

## 29 November 2026

### Today's Overview

10 research papers analyzed.

Topics:

* Artificial Intelligence
* Computer Vision
* Machine Learning

![Daily Research Infographic](infographic.png)

### Visual Intelligence Templates

* **Template 3: Gen-Z Spotlight Broadside (Primary)**: [View High-Res](infographic_spotlight.png)
* **Template 2: Modern Tech Studio**: [View High-Res](infographic_modern.png)
* **Template 1: Editorial Research Journal**: [View High-Res](infographic_editorial.png)

---

## 1. Interpretable and Accurate Hybrid Decision Trees with Selective Case-Based Splits

Authors: Cristiano Landi, Alessio Cascione, Riccardo Guidotti

Publication: 2026-11-25T18:45:35Z

Category: cs.LG, cs.AI

Relevance Score: 0.55

Paper: [arXiv:2611.34887](https://arxiv.org/abs/2611.34887v1) | [PDF](https://arxiv.org/pdf/2611.34887v1)

### Summary

However, no single method has emerged as universally superior. In this work, we present two key contributions to the construction of greedy decision trees. Second, we introduce a novel type of split that leverages a selective case-based approach: when a split is needed, our method searches for the most informative subset of features to define the split, effectively balancing the specificity of case-based methods with the simplicity of feature-based ones. Experiments on a diverse set of tabular datasets show that our method outperforms standard decision trees and achieves performance on par with ensemble methods, while producing shallow trees that retain or even improve predictive accuracy.

### Key Concepts

* Case-based Splits
* Decision Trees
* Aiming Guide
* Approaches Single
* Axis-parallel Oblique
* Case-based Methods

### Technical Insights

**Problem**

However, no single method has emerged as universally superior.

**Approach**

In this work, we present two key contributions to the construction of greedy decision trees.

**Key Innovation**

Second, we introduce a novel type of split that leverages a selective case-based approach: when a split is needed, our method searches for the most informative subset of features to define the split, effectively balancing the specificity of case-based methods with the simplicity of feature-based ones.

**Results**

Experiments on a diverse set of tabular datasets show that our method outperforms standard decision trees and achieves performance on par with ensemble methods, while producing shallow trees that retain or even improve predictive accuracy.

**Applications**

Autonomous agentic reasoning, multi-agent coordination, and decision-support platforms.

**Limitations**

Not specified in the available abstract.

---

## 2. Put the World Back: Timestamps Matter in Time Series Reasoning

Authors: Tingrui Huang, Yuanyuan Deng, Qingren Yao, Joaquin Vanschoren, Mykola Pechenizkiy, Songgaojun Deng

Publication: 2026-11-25T18:23:07Z

Category: cs.LG

Relevance Score: 0.55

Paper: [arXiv:2611.34848](https://arxiv.org/abs/2611.34848v1) | [PDF](https://arxiv.org/pdf/2611.34848v1)

### Summary

However, current evaluations often give models events in chronological order and already matched to the time series. However, current evaluations often give models events in chronological order and already matched to the time series. This makes it unclear whether models use timestamps to connect events with observations or simply take shortcuts. We release our code, model outputs, and trajectory labels at https://github.com/tingrui-huang/timestamps-matter. Large language models (LLMs) are increasingly applied to time series reasoning. To expose this ambiguity, we reformulate time series reasoning from a world-to-series projection perspective, viewing timestamps as explicit indices that connect numerical observations and external events to shared world states.

### Key Concepts

* Series Reasoning
* Time Series
* Barely Need
* Correlational Shortcuts
* Event-series Alignment
* Timestamps Make Explicit

### Technical Insights

**Problem**

However, current evaluations often give models events in chronological order and already matched to the time series.

**Approach**

However, current evaluations often give models events in chronological order and already matched to the time series.

**Key Innovation**

Formulates an integrated mechanism leveraging Series Reasoning, Time Series.

**Results**

Not specified in the available abstract.

**Applications**

Autonomous agentic reasoning, multi-agent coordination, and decision-support platforms.

**Limitations**

Not specified in the available abstract.

---

## 3. Gradient TD(λ) for Non-Linear Function Approximation

Authors: Sujeet Lahane

Publication: 2026-11-25T18:08:06Z

Category: cs.LG

Relevance Score: 0.55

Paper: [arXiv:2611.34826](https://arxiv.org/abs/2611.34826v1) | [PDF](https://arxiv.org/pdf/2611.34826v1)

### Summary

Many methods use semi-gradient TD, which may diverge, or develop algorithms with mean-squared Bellman or TD-error objectives that are difficult to analyze. Here, we extend the same to non-linear function approximation, which is desirable since many strong modern function approximators are complex and non-linear. Gradient TD algorithms overcome these challenges by using projection of the value function and present convergent off-policy algorithms. Alternatively, we continue working with the projected Bellman error. Temporal difference (TD) learning is central to reinforcement learning. However, the algorithm for λ-return was limited to linear function approximation. Recent works have derived similar algorithms with a generalized projected Bellman error objective.

### Key Concepts

* Reinforcement Learning
* Function Approximation
* Algorithm Return
* Algorithms Algorithm
* Algorithms Generalized
* Algorithms Mean-squared

### Technical Insights

**Problem**

Many methods use semi-gradient TD, which may diverge, or develop algorithms with mean-squared Bellman or TD-error objectives that are difficult to analyze.

**Approach**

Here, we extend the same to non-linear function approximation, which is desirable since many strong modern function approximators are complex and non-linear.

**Key Innovation**

Formulates an integrated mechanism leveraging Reinforcement Learning, Function Approximation.

**Results**

Not specified in the available abstract.

**Applications**

Autonomous agentic reasoning, multi-agent coordination, and decision-support platforms.

**Limitations**

Not specified in the available abstract.

---

## 4. HOG-WAM: Improving Visual Robustness through Future Gradient Prediction

Authors: Boxuan Dong, Yupeng Qian, Ying Wu, Heshuai Li, Junhao Tan, Zhenxiong Tan, Weijia Wu, Weihao Yu

Publication: 2026-11-25T17:59:24Z

Category: cs.CV, cs.AI, cs.RO

Relevance Score: 0.55

Paper: [arXiv:2611.34811](https://arxiv.org/abs/2611.34811v1) | [PDF](https://arxiv.org/pdf/2611.34811v1)

### Summary

Addressing critical demands in Machine Learning, this research investigates world-action models jointly predict future observations and actions, yet visual corruption can disrupt the resulting policies. We introduce HOG-WAM, which adds future Histograms of Oriented Gradients (HOG) as structural supervision derived directly from demonstration images. An auxiliary HOG diffusion transformer (DiT) module reads RGB features through asymmetric attention, allowing its objective to shape the visual representation used for control. Code is available at https://github.com/iPPLab/HOG-WAM. World-action models jointly predict future observations and actions, yet visual corruption can disrupt the resulting policies. The module is used only during training and removed at inference, preserving FastWAM's RGB-to-action architecture.

### Key Concepts

* Ablation Favors
* Absolute Gains
* Achieves Highest
* Actions Visual
* Asymmetric Attention
* Auxiliary Hog

### Technical Insights

**Problem**

Addresses foundational constraints in Machine Learning and existing computational workflows.

**Approach**

We introduce HOG-WAM, which adds future Histograms of Oriented Gradients (HOG) as structural supervision derived directly from demonstration images.

**Key Innovation**

Formulates an integrated mechanism leveraging Ablation Favors, Absolute Gains.

**Results**

Not specified in the available abstract.

**Applications**

Autonomous robotic manipulation, sim-to-real transfer, and agile mobile navigation systems. High-resolution real-time visual perception, automated 3D reconstruction, and embodied vision.

**Limitations**

Not specified in the available abstract.

---

## 5. DynMF2: Rigid Motion Factorization by Expectation-Maximization for Monocular 4D Reconstruction and Motion Segmentation

Authors: Agelos Kratimenos, Yile Hua, Kostas Daniilidis

Publication: 2026-11-25T18:59:14Z

Category: cs.CV

Relevance Score: 0.55

Paper: [arXiv:2611.34931](https://arxiv.org/abs/2611.34931v1) | [PDF](https://arxiv.org/pdf/2611.34931v1)

### Summary

Its motions segment the moving parts of MOVi-F and iTACO scenes competitively, although DynMF2 is never trained to segment. We constrain the reconstruction with the structure of the motion itself. Without masks, DynMF2 clearly outperforms the mask-based baselines in view synthesis on iPhone and NVIDIA and in 3D tracking on iPhone. What moves in a scene is not decided in advance: it emerges from the rigid motions themselves. A single casual video leaves a moving scene under-determined: a point seen once from each place can slide toward or away from the camera and still match every frame. Building on DynMF, we model a scene's motion as a handful of SE(3) trajectories, each rigid, and let every point follow one of them alone, never a blend.

### Key Concepts

* Adds Trajectories
* Advance Emerges
* Assigned E-step
* Away Camera
* Background Motions
* Background Simply

### Technical Insights

**Problem**

Its motions segment the moving parts of MOVi-F and iTACO scenes competitively, although DynMF2 is never trained to segment.

**Approach**

We constrain the reconstruction with the structure of the motion itself.

**Key Innovation**

Formulates an integrated mechanism leveraging Adds Trajectories, Advance Emerges.

**Results**

Without masks, DynMF2 clearly outperforms the mask-based baselines in view synthesis on iPhone and NVIDIA and in 3D tracking on iPhone.

**Applications**

High-resolution real-time visual perception, automated 3D reconstruction, and embodied vision.

**Limitations**

Not specified in the available abstract.

---

## 6. TIDE-Flow: Fine-Grained Temporal Evidence and Structured Displacement Matching for Spike Optical Flow

Authors: Hanwen Liang, Wenxuan Liu, Wenxin Huang, Jingling Yuan, Zhaofei Yu, Xian Zhong, Tiejun Huang

Publication: 2026-11-25T18:26:42Z

Category: cs.CV

Relevance Score: 0.55

Paper: [arXiv:2611.34854](https://arxiv.org/abs/2611.34854v1) | [PDF](https://arxiv.org/pdf/2611.34854v1)

### Summary

However, their binary streams encode accumulated illumination rather than instantaneous intensity, making reliable motion estimation challenging. To address these challenges, we propose TIDE-Flow, a spike-based optical flow estimation framework that jointly exploits Temporal Integration Evidence (TIE) and Displacement Evidence Encoding (DEE). Extensive experiments demonstrate the effectiveness of TIDE-Flow, with controlled ablations validating the contributions of temporal and displacement evidence modeling. Spike cameras capture high-speed motion through an integrate-and-fire mechanism, providing fine-grained temporal observations without exposure blur. Existing spike-based methods exploit temporal aggregation to construct motion representations, but this process may weaken fine-grained firing patterns. Meanwhile, correlation-based estimators often rely on learned matching features without explicitly characterizing the spatial distribution and ambiguity of candidate displacements.

### Key Concepts

* Ablations Validating
* Accumulated Illumination
* Address Challenges
* Aggregation Construct
* Ambiguity Candidate
* Binary Streams

### Technical Insights

**Problem**

However, their binary streams encode accumulated illumination rather than instantaneous intensity, making reliable motion estimation challenging.

**Approach**

To address these challenges, we propose TIDE-Flow, a spike-based optical flow estimation framework that jointly exploits Temporal Integration Evidence (TIE) and Displacement Evidence Encoding (DEE).

**Key Innovation**

Formulates an integrated mechanism leveraging Ablations Validating, Accumulated Illumination.

**Results**

Extensive experiments demonstrate the effectiveness of TIDE-Flow, with controlled ablations validating the contributions of temporal and displacement evidence modeling.

**Applications**

High-resolution real-time visual perception, automated 3D reconstruction, and embodied vision.

**Limitations**

Not specified in the available abstract.

---

## 7. Beyond Feature Fusion: Sensor-Grounded Semantic-Spiking Learning for Robust Object Detection

Authors: Hanwen Liang, Wenxuan Liu, Wenxin Huang, Jingling Yuan, Zhaofei Yu, Xian Zhong, Tiejun Huang

Publication: 2026-11-25T18:10:24Z

Category: cs.CV

Relevance Score: 0.55

Paper: [arXiv:2611.34828](https://arxiv.org/abs/2611.34828v1) | [PDF](https://arxiv.org/pdf/2611.34828v1)

### Summary

Addressing critical demands in Computer Vision, this research investigates underexposure weakens object details, and overexposure obscures boundaries. We propose SPIRE, a sensor-grounded semantic-spiking framework for illumination-robust object detection from a single spike stream. On simulated VOC and COCO, SPIRE-D outperforms the strongest baseline by 4.00-5.50 AP50 points across the four under- and overexposure settings. SPIRE-D also uses 50.4% fewer MACs than SPFD. Underexposure weakens object details, and overexposure obscures boundaries. Spike cameras encode light into high-frequency binary streams. Long-window spike counts give stable appearance cues, while short observations reveal changes in firing rates from sparse measurements. SPIRE builds an appearance view from the full packet through detection-oriented illumination adaptation and constructs a sequence of cumulative views from progressively longer prefixes.

### Key Concepts

* Accumulate Selected
* Achieves Spire-d
* Adaptation Constructs
* Ann Features
* Ann-predicted Contrasts
* Appearance Cues

### Technical Insights

**Problem**

Addresses foundational constraints in Computer Vision and existing computational workflows.

**Approach**

We propose SPIRE, a sensor-grounded semantic-spiking framework for illumination-robust object detection from a single spike stream.

**Key Innovation**

Formulates an integrated mechanism leveraging Accumulate Selected, Achieves Spire-d.

**Results**

On simulated VOC and COCO, SPIRE-D outperforms the strongest baseline by 4.00-5.50 AP50 points across the four under- and overexposure settings.

**Applications**

High-resolution real-time visual perception, automated 3D reconstruction, and embodied vision.

**Limitations**

Not specified in the available abstract.

---

## 8. WorldExpand: Building Coherent 3D Worlds via Sparse Joint Panoramic Expansion

Authors: Yuyang Yin, Chenjie Cao, Xuhui Zuo, Yuning Gong, Pengfei Wang, Junta Wu, Zhenwei Wang, Yao Zhao, Tengfei Wang, Yunchao Wei, Chunchao Guo

Publication: 2026-11-25T17:58:06Z

Category: cs.CV

Relevance Score: 0.55

Paper: [arXiv:2611.34810](https://arxiv.org/abs/2611.34810v1) | [PDF](https://arxiv.org/pdf/2611.34810v1)

### Summary

Addressing critical demands in Computer Vision, this research investigates constructing complete 3d worlds from a single panorama is challenging because large portions of the scene remain unobserved. We present WorldExpand, which formulates single-panorama world expansion as the generation of sparse, complementary, and high-resolution panoramic observations. Experiments show that WorldExpand recovers content behind occluders and around distant corners, improves both novel-view synthesis and downstream 3D reconstruction metrics across various datasets, and generalizes robustly to diverse in-the-wild scenes. WorldExpand runs significantly faster than the state-of-the-art panoramic-video method while producing higher-resolution observations with stronger cross-view consistency. Constructing complete 3D worlds from a single panorama is challenging because large portions of the scene remain unobserved.

### Key Concepts

* Accumulate Errors
* Addresses Key
* Attention Schedule
* Attention Sensitive
* Budget Informative
* Build Explicit

### Technical Insights

**Problem**

Addresses foundational constraints in Computer Vision and existing computational workflows.

**Approach**

We present WorldExpand, which formulates single-panorama world expansion as the generation of sparse, complementary, and high-resolution panoramic observations.

**Key Innovation**

Experiments show that WorldExpand recovers content behind occluders and around distant corners, improves both novel-view synthesis and downstream 3D reconstruction metrics across various datasets, and generalizes robustly to diverse in-the-wild scenes.

**Results**

Not specified in the available abstract.

**Applications**

High-resolution real-time visual perception, automated 3D reconstruction, and embodied vision.

**Limitations**

Not specified in the available abstract.

---

## 9. Proverbs As A Window On Collective Prescriptions

Authors: Tomás Lejarraga, Dirk U. Wulff, Ralph Hertwig

Publication: 2026-11-25T18:12:23Z

Category: cs.CL, cs.CY

Relevance Score: 0.53

Paper: [arXiv:2611.34832](https://arxiv.org/abs/2611.34832v1) | [PDF](https://arxiv.org/pdf/2611.34832v1)

### Summary

Addressing critical demands in Artificial Intelligence, this research investigates proverbs, as repositories of traditional wisdom, have informed human reasoning for millennia. We introduce a computational framework to analyze nearly 50,000 English-language proverbs. This analysis provides a quantitative map of the collective prescriptions in a culture's proverbial wisdom, revealing a core of prudent, honest, and forward-looking guidance alongside varied advice where circumstances dictate the best course of action. Proverbs, as repositories of traditional wisdom, have informed human reasoning for millennia. Yet the collective prescriptions they encode have remained largely unquantified. Using large language models, validated against human judgments, we map the topical landscape of proverbs, assess their prescriptive power, and quantify their recommendations on key dimensions of human judgment and behavior.

### Key Concepts

* Collective Prescriptions
* Action Proverbs
* Advice Circumstances
* Advice Single
* Alongside Varied
* Analyze Nearly

### Technical Insights

**Problem**

Addresses foundational constraints in Artificial Intelligence and existing computational workflows.

**Approach**

We introduce a computational framework to analyze nearly 50,000 English-language proverbs.

**Key Innovation**

Formulates an integrated mechanism leveraging Collective Prescriptions, Action Proverbs.

**Results**

Not specified in the available abstract.

**Applications**

Next-generation large language model workflows, retrieval-augmented intelligence, and structured document parsing.

**Limitations**

Not specified in the available abstract.

---

## 10. A Mesh for Every Moment

Authors: Roy Or-El, Jeong Joon Park, Ira Kemelmacher-Shlizerman

Publication: 2026-11-25T18:59:45Z

Category: cs.CV, cs.GR

Relevance Score: 0.53

Paper: [arXiv:2611.34939](https://arxiv.org/abs/2611.34939v1) | [PDF](https://arxiv.org/pdf/2611.34939v1)

### Summary

Although common in real captures, large and fast motion poses a challenge that dynamic Gaussian splatting methods usually overlook. We present MEMO (a Mesh for Every MOment), a method that reconstructs the geometry of complete dynamic scenes, captured by multiple synchronized cameras, and extracts a mesh at every frame. MEMO reconstructs the most accurate geometry among state-of-the-art methods, and remains competitive in novel-view synthesis and training time. At the core of MEMO is a per-Gaussian motion model inspired by Gaussian processes, which represents each Gaussian's position and rotation over time as a combination of temporal Gaussian kernels. Project page: https://memo-4d.github.io

### Key Concepts

* Gaussian Splatting
* Account Design
* Accurate Geometry
* Animated Scenes
* Cameras Extracts
* Captured Multiple

### Technical Insights

**Problem**

Although common in real captures, large and fast motion poses a challenge that dynamic Gaussian splatting methods usually overlook.

**Approach**

We present MEMO (a Mesh for Every MOment), a method that reconstructs the geometry of complete dynamic scenes, captured by multiple synchronized cameras, and extracts a mesh at every frame.

**Key Innovation**

MEMO reconstructs the most accurate geometry among state-of-the-art methods, and remains competitive in novel-view synthesis and training time.

**Results**

Not specified in the available abstract.

**Applications**

High-resolution real-time visual perception, automated 3D reconstruction, and embodied vision.

**Limitations**

Not specified in the available abstract.

---
