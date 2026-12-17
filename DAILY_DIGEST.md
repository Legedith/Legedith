# Robot Psychology Radar

Updated 17 December 2026, 08:54 UTC from 16 working sources.

24 high-relevance items across 6 sources. Auto-collected metadata; inclusion is not endorsement.

## Evaluation

### [How TARSBOT Is Moving Embodied AI From Demonstrations to Factory Floors](https://spectrum.ieee.org/tarsbot-embodied-ai-factory-robots)

**IEEE Spectrum Robotics** · 15 Dec · relevance 16.8

This article is brought to you by TARSBOT . For the past few years, embodied AI has often been discussed through high-profile demonstrations: humanoid robots performing on the stage, dexterous hands manipulating objects, or an embodied AI model learning household tasks. However, a more consequential transition is now underway elsewhere: on real production…

### [Correlation Is Not Agreement: Rethinking World Models as Robot Policy Evaluators](https://arxiv.org/abs/2612.26425v1)

**arXiv — Robotics** · 16 Dec · relevance 15.9

Action-conditioned world models are increasingly used to evaluate robot policies without real rollouts, and recent systems report near-perfect correlation between imagined and real success rates. Yet prior work scores open-loop replay by video fidelity and closed-loop rollouts by aggregate correlation, leaving unclear whether individual verdicts agree with…

### [Learn Your Geometry: Camera Geometry-Aware Multi-View Transformers for View-Robust Robot Imitation Policies](https://arxiv.org/abs/2612.26913v1)

**arXiv — Robotics** · 16 Dec · relevance 15.3

Vision-based robot imitation policies are often sensitive to changes in camera configuration, limiting generalization beyond the viewpoints observed during training. Existing approaches either rely on the policy to infer geometry from visual observations or incorporate camera calibration through absolute geometric encodings. However, how camera geometry…

### [Conformal Prediction Under Calibration Data Leakage in Language Models](https://arxiv.org/abs/2612.27189v1)

**arXiv — AI, language and HCI** · 16 Dec · relevance 15.0

Conformal prediction is increasingly used to quantify uncertainty in language models. Its reliability, however, can be compromised when examples used for calibration have already been encountered during fine-tuning. The extent to which such exposure affects prediction coverage remains poorly understood. We investigate this problem through controlled…

### [Fantastic ML Discoveries and Where to Find Them](https://bair.berkeley.edu/blog/2026/12/05/fantasticml)

**Berkeley AI Research** · 05 Dec · relevance 14.6

Large language models now make superhuman progress in fields where progress can be verified reliably, settling open problems in mathematics and theoretical computer science. In empirical machine learning, they have made no comparable breakthrough. The gap does not come from a lack of interest, since frontier labs track whether their models can automate AI…

### [Delete the Paper, Beat the Authors: Introducing FrontierCS 2](https://bair.berkeley.edu/blog/2026/12/03/fcs2)

**Berkeley AI Research** · 03 Dec · relevance 14.4

FrontierCS 2 is a benchmark of 48 open-ended research and development tasks in 13 areas of computer science, among them ML systems, HPC, databases, cryptography and robotics. Each task is built from a published paper: we delete the paper’s key contribution from its repository and ask an agent to write it back. The agent passes only if its version is better…

### [BAIR at CDC 2026](https://bair.berkeley.edu/blog/2026/12/14/bair-at-cdc-2026)

**Berkeley AI Research** · 14 Dec · relevance 13.1

The 65th IEEE Conference on Decision and Control (CDC) takes place December 15–18, 2026, at the Hilton Hawaiian Village in Honolulu, Hawaiʻi, preceded by workshops on December 14. Berkeley researchers are presenting 30 papers on topics including safe learning, predictive control, robotics, and multi-agent systems. Browse the day-by-day schedule below for…

### [Prediction-Powered Corpus Mining: Coverage-Valid Statistics from Scarce Labels](https://arxiv.org/abs/2612.27149v1)

**arXiv — AI, language and HCI** · 16 Dec · relevance 12.2

Medical researchers rely heavily on case reports for tracking rare diseases. These documents are the richest resources for applications such as finding early drug side effects, yet manual annotation of free-text reports is too expensive for large-scale statistical analysis. While LLMs can scale this process up, they make imperfect classifications that bias…

## Systems

### [BAIR at NeurIPS 2026](https://bair.berkeley.edu/blog/2026/12/04/bair-at-neurips-2026)

**Berkeley AI Research** · 04 Dec · relevance 27.5

The Conference on Neural Information Processing Systems (NeurIPS) takes place December 6–12, 2026, in Sydney, Australia, with satellite sites in Atlanta and Paris running December 9–13. BAIR faculty, postdocs and students will be presenting research at various sessions, including five oral presentations and 12 spotlight papers. See below for the full…

### [Finite Difference Flow Optimization: RL Post-Training for Flow-Based Image Generators](https://bair.berkeley.edu/blog/2026/12/13/fdfo)

**Berkeley AI Research** · 13 Dec · relevance 17.4

/* Figures of this post. Captions use the blog's caption format. */ .fdfo-pair { display: grid; grid-template-columns: 1fr 1fr; gap: 12px; margin: 8px 0 0; } .fdfo-pairs { display: grid; gap: 20px; margin: 18px 0 0; } .fdfo-frame { position: relative; } .fdfo-frame img, .fdfo-grid4 img { display: block; width: 100%; aspect-ratio: 1 / 1; object-fit: cover;…

### [Scaling Laws for Rosetta Neurons: Universality, Superposition, and Specialization](https://bair.berkeley.edu/blog/2026/12/14/rosetta-neuron-scaling)

**Berkeley AI Research** · 14 Dec · relevance 15.4

Figure 1. A neuron-level scaling law. We study how neuron populations scale using Rosetta Neurons ( Dravid*, Gandelsman* et al., 2023 ): “universal” MLP neurons that recur across different models. We identify these neurons separately within language and vision models, and observe that their population follows a sublinear power law in model size (total…

### [CoLa-WAM: Learning Compact Task-Aware Latents for Real-Time World Action Models](https://arxiv.org/abs/2612.26488v1)

**arXiv — Robotics** · 16 Dec · relevance 14.8

World action models (WAMs) improve robotic action generation by jointly modeling future observations and actions, enabling policies to anticipate the consequences of their actions and act more robustly. Pixel-space WAMs, however, incur high inference latency by synthesizing future frames, hindering real-time control. Recent latent-space WAMs avoid…

### [Leaping Beyond the Teacher via Reinforced On-Policy Distillation for Robotic Manipulation](https://arxiv.org/abs/2612.26675v1)

**arXiv — Robotics** · 16 Dec · relevance 14.8

In vision-language-action (VLA) post-training, reinforcement learning (RL) with sparse rewards can penalize valid intermediate actions in failed trajectories, slowing early convergence. On-policy distillation (OPD) provides dense teacher guidance but does not directly optimize task success and can constrain later improvements. We propose Reinforced…

### [EgoReal: Scaling Egocentric 3D Human Pose Estimation in the Wild](https://arxiv.org/abs/2612.26540v1)

**arXiv — Robotics** · 16 Dec · relevance 13.5

Recovering the wearer's 3D body from everyday egocentric video requires supervision that is difficult to acquire outside capture studios. Short stereo baselines and severe occlusion make 2D observations incomplete and unstable. We present EgoReal, combining a supervision pipeline, a dataset and a model for 3D human pose recovery from one fisheye stereo…

### [You Only Denoise Once: $L_1$ Fine-Tuning for One-Step Action Prediction in World Action Models](https://arxiv.org/abs/2612.27170v1)

**arXiv — Robotics** · 16 Dec · relevance 13.1

Recent advances in world action models (WAMs) have reduced the time spent on future imagination at inference. Yet many of these methods still retain iterative action denoising, which is becoming a major bottleneck of WAMs' inference efficiency. Simply reducing action denoising to one step can substantially degrade task success. We introduce L1FT…

### [Mind and Hand: Unifying Visual Imagination and Tool Use for Visual Reasoning](https://arxiv.org/abs/2612.27115v1)

**arXiv — AI, language and HCI** · 16 Dec · relevance 12.2

Visual reasoning often benefits from intermediate visual steps. Multimodal models can obtain them through one of two routes: generating images themselves (visual imagination) or calling external programs that return images (visual tool use). However, existing visual reasoning models typically rely on a single route, which has two drawbacks. No route works…

## Robotics

### [Ping-Pong Robot Is a Breakthrough for Humanoids](https://spectrum.ieee.org/ping-pong-humanoid-robot)

**IEEE Spectrum Robotics** · 16 Dec · relevance 16.1

The first humanoid robot that plays table tennis relying solely on onboard cameras in a breakthrough demonstration that could pave the way for massive cost reductions in humanoid robot deployments. The new capability could also vastly expand the range of environments and the scope of tasks humanoids could perform, enabling deployments in disaster zones,…

### [Video Friday: Drone Squeezes Itself to Fit Through Tight Spaces](https://spectrum.ieee.org/video-friday-morphing-robots-quadrotor)

**IEEE Spectrum Robotics** · 20 Nov · relevance 16.1

Video Friday is your weekly selection of awesome robotics videos, collected by your friends at IEEE Spectrum robotics. We also post a weekly calendar of upcoming robotics events for the next few months. Please send us your events for inclusion. Humanoids 2026 : 6–9 December 2026, SANTA CLARA, CA Enjoy today’s videos! Drones navigating cluttered spaces…

### [Video Friday: Kangaroo Hit the Beach for Some Fun in the Sun](https://spectrum.ieee.org/video-friday-pal-robotics-kangaroo)

**IEEE Spectrum Robotics** · 11 Dec · relevance 15.8

Video Friday is your weekly selection of awesome robotics videos, collected by your friends at IEEE Spectrum robotics. We also post a weekly calendar of upcoming robotics events for the next few months. Please send us your events for inclusion. ICRA 2027 : 24–28 May 2007, SEOUL RSS 2027 : 6–11 July 2027, ATHENS Enjoy today’s videos! We took Kangaroo again…

## Safety

### [Confidently Noncompliant: Limits of Uncertainty-Based Monitoring for Delegated LLM Agents](https://arxiv.org/abs/2612.26947v1)

**arXiv — AI, language and HCI** · 16 Dec · relevance 15.4

Delegated LLM agents act for a principal, yet text written by third parties, such as a product listing, can redirect them. Monitors that flag suspicious steps for human audit are a basic safeguard, and model uncertainty is often proposed as a cheap signal for them. We test whether semantic entropy at a worker step flags deviations from the principal's…

### [Things I Learned - 13 Dec 2026](https://www.s-anand.net/blog/things-i-learned-13-dec-2026)

**S Anand** · 13 Dec · relevance 12.6

This week, I learned: Comment from a Singapore-Indian ex-consultant banker: “Banks make implementing blockchain hard. Large incumbents have an advantage in international payments and won’t cooperate. So, replacing something like SWIFT is much harder than, say, a domestic payments system like UPI or PayNow, which are enforceable.” However, SWIFT blockchain…

### [External sandboxes for coding agents](https://simonwillison.net/2026/Nov/17/external-sandboxes-for-coding-agents)

**Simon Willison — LLMs** · 17 Nov · relevance 12.5

External sandboxes for coding agents I've been exploring new ways to sandbox code that is executed by agents, with a focus on making it safer to try out local models without worrying that a mistake or prompt injection attack might cause them to take damaging actions on a machine. I worked on this project with Prime Radiant , the AI research lab behind…

## Machine Behaviour

### [Object-side Representation Engineering: Social Representations and their Function in Large Language Models](https://arxiv.org/abs/2612.27167v1)

**arXiv — AI, language and HCI** · 16 Dec · relevance 11.9

Large language models increasingly interact with humans and other AI agents, raising concerns for multi-agent safety. Yet little is known about how they internally represent their social counterparts and how such representations shape their behavior. We study social representations: a model's internal social impressions of other entities. We introduce…

## Multilingual

### [SPAL-EU: Measuring Multilingual Alignment with Minimal Pairs in Twelve European Languages](https://arxiv.org/abs/2612.27083v1)

**arXiv — AI, language and HCI** · 16 Dec · relevance 12.2

Safety evaluations of large language models (LLMs) typically measure one failure at a time. Over-refusal (OR) benchmarks count refusals of harmless requests, while harm benchmarks count answers to harmful ones (under-refusal, UR). We introduce SPAL-EU, a benchmark of 7,901 synthetic minimal pairs, LLM-generated and automatically verified in twelve European…

<details>
<summary>Sources unavailable during this run</summary>

- **Google DeepMind:** `not well-formed (invalid token): line 1, column 0`

</details>

---

Generated by [`scripts/collect_daily.py`](./scripts/collect_daily.py) using [`data/sources.json`](./data/sources.json).
