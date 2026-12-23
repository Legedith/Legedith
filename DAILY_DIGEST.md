# Robot Psychology Radar

Updated 23 December 2026, 09:10 UTC from 16 working sources.

24 high-relevance items across 5 sources. Auto-collected metadata; inclusion is not endorsement.

## Evaluation

### [How TARSBOT Is Moving Embodied AI From Demonstrations to Factory Floors](https://spectrum.ieee.org/tarsbot-embodied-ai-factory-robots)

**IEEE Spectrum Robotics** · 15 Dec · relevance 15.3

This article is brought to you by TARSBOT . For the past few years, embodied AI has often been discussed through high-profile demonstrations: humanoid robots performing on the stage, dexterous hands manipulating objects, or an embodied AI model learning household tasks. However, a more consequential transition is now underway elsewhere: on real production…

### [Possible or Permitted? How Stated Rules Shape What Language Models Count as Possible](https://arxiv.org/abs/2612.37566v1)

**arXiv — AI, language and HCI** · 22 Dec · relevance 14.7

Whether an action counts as possible depends on which facts and norms the word is evaluated against, and ordinary questions leave this choice open. We ask which reading language models adopt by default. Minimal pairs fix a physically easy action and add a sentence that makes it unusual, forbidden or seriously harmful. Two calibration questions, "physically…

### [Delete the Paper, Beat the Authors: Introducing FrontierCS 2](https://bair.berkeley.edu/blog/2026/12/03/fcs2)

**Berkeley AI Research** · 03 Dec · relevance 13.9

FrontierCS 2 is a benchmark of 48 open-ended research and development tasks in 13 areas of computer science, among them ML systems, HPC, databases, cryptography and robotics. Each task is built from a published paper: we delete the paper’s key contribution from its repository and ask an agent to write it back. The agent passes only if its version is better…

### [Fantastic ML Discoveries and Where to Find Them](https://bair.berkeley.edu/blog/2026/12/05/fantasticml)

**Berkeley AI Research** · 05 Dec · relevance 13.5

Large language models now make superhuman progress in fields where progress can be verified reliably, settling open problems in mathematics and theoretical computer science. In empirical machine learning, they have made no comparable breakthrough. The gap does not come from a lack of interest, since frontier labs track whether their models can automate AI…

### [Lightspeed: Trustworthy Feedback for Agentic Improvement Loops, Tested on CUDA Kernel Optimization](https://arxiv.org/abs/2612.37458v1)

**arXiv — AI, language and HCI** · 22 Dec · relevance 13.1

Agentic systems increasingly improve their own outputs, and in some cases their own code, by repeatedly proposing a change, evaluating it automatically, and keeping the better version. Such a loop can be no more reliable than its evaluator, because an optimizer capable of real progress is also capable of shifting its own measurement. We study this problem…

### [Multi-BF: Multi-candidate Beyond-View Vectorized Map Generation](https://arxiv.org/abs/2612.37314v1)

**arXiv — Robotics** · 22 Dec · relevance 12.8

Safe navigation for autonomous driving requires High Definition (HD) maps, representations of the environment that demand high human and data costs during their creation, maintenance and scalability. Recently, learning-based methods provide a less computationally expensive alternative, generating accurate maps through onboard sensor measurements. However,…

### [RUA-Arena: Benchmarking Recursive Self-Improvement for Robot-Use Agents](https://arxiv.org/abs/2612.37516v1)

**arXiv — Robotics** · 22 Dec · relevance 12.7

Robot-Use Agents (RUAs) pair a foundation model with a software harness of code, skills, and memory, enabling iterative self-improvement through physical trial and error. Existing robotics benchmarks mainly compare models under one fixed harness or examine self-improvement within a single system, leaving open how competing harnesses transfer beyond their…

### [Multimodal Unstructured Drive (MUDrive)](https://arxiv.org/abs/2612.37446v1)

**arXiv — Robotics** · 22 Dec · relevance 12.7

Research in autonomous driving has largely focused on structured, on-road environments in densely populated urban areas, leaving off-road autonomy comparatively underexplored despite its importance for applications such as search and rescue, agriculture, and defense. Progress in developing solutions for off-road autonomy is heavily constrained by the high…

### [Learning What to Remember: Dedicated Memory Writers for Long-Term AI Agents](https://arxiv.org/abs/2612.37536v1)

**arXiv — AI, language and HCI** · 22 Dec · relevance 12.1

Long-term memory systems depend on memory writers to extract and organize important information from interaction history, yet a general-purpose LLM guided by prompts alone struggles to simultaneously control information completeness, structural consistency, and output cost. We present MemoraX-Text-Writer-1.0 (MemoraX W1), a family of dedicated…

## Systems

### [BAIR at NeurIPS 2026](https://bair.berkeley.edu/blog/2026/12/04/bair-at-neurips-2026)

**Berkeley AI Research** · 04 Dec · relevance 26.7

The Conference on Neural Information Processing Systems (NeurIPS) takes place December 6–12, 2026, in Sydney, Australia, with satellite sites in Atlanta and Paris running December 9–13. BAIR faculty, postdocs and students will be presenting research at various sessions, including five oral presentations and 12 spotlight papers. See below for the full…

### [Finite Difference Flow Optimization: RL Post-Training for Flow-Based Image Generators](https://bair.berkeley.edu/blog/2026/12/13/fdfo)

**Berkeley AI Research** · 13 Dec · relevance 15.9

/* Figures of this post. Captions use the blog's caption format. */ .fdfo-pair { display: grid; grid-template-columns: 1fr 1fr; gap: 12px; margin: 8px 0 0; } .fdfo-pairs { display: grid; gap: 20px; margin: 18px 0 0; } .fdfo-frame { position: relative; } .fdfo-frame img, .fdfo-grid4 img { display: block; width: 100%; aspect-ratio: 1 / 1; object-fit: cover;…

### [Learning Continually from Inference Compute](https://bair.berkeley.edu/blog/2026/12/21/population-serving)

**Berkeley AI Research** · 21 Dec · relevance 15.1

Figure 1. Population serving. Left: today, every user is served the exact same model, and the compute spent serving it is not reused. Right: we propose population serving, where (1) we add a small amount of Gaussian noise to a common source model \(\theta_t\) to create a population of \(N\) perturbations and serve users a population of models instead of a…

### [Scaling Laws for Rosetta Neurons: Universality, Superposition, and Specialization](https://bair.berkeley.edu/blog/2026/12/14/rosetta-neuron-scaling)

**Berkeley AI Research** · 14 Dec · relevance 13.9

Figure 1. A neuron-level scaling law. We study how neuron populations scale using Rosetta Neurons ( Dravid*, Gandelsman* et al., 2023 ): “universal” MLP neurons that recur across different models. We identify these neurons separately within language and vision models, and observe that their population follows a sublinear power law in model size (total…

### [Agentic Robotic Ultrasound with an LLM Coding Agent](https://arxiv.org/abs/2612.37225v1)

**arXiv — Robotics** · 22 Dec · relevance 12.4

Autonomous robotic ultrasound has relied on organ-specific imitation-learning policies or predesigned scan procedures, so data collection and training, or procedure design, must be repeated whenever the target organ or examination purpose changes. This paper proposes agentic robotic ultrasound, in which a large language model (LLM) coding agent writes the…

### [Keep the Whole in Mind: Metacognition-guided Visual Evidence Selection for Edge--Cloud Inference](https://arxiv.org/abs/2612.37344v1)

**arXiv — AI, language and HCI** · 22 Dec · relevance 12.0

Edge--cloud collaborative inference supports resource-constrained devices by selecting informative visual features locally and transmitting them to a powerful cloud model for reasoning. Removing unnecessary features reduces communication overhead and cloud-side computation. However, feature selection can concentrate on a few highly attended objects or…

## Robotics

### [Ping-Pong Robot Is a Breakthrough for Humanoids](https://spectrum.ieee.org/ping-pong-humanoid-robot)

**IEEE Spectrum Robotics** · 16 Dec · relevance 14.6

The first humanoid robot that plays table tennis relying solely on onboard cameras in a breakthrough demonstration that could pave the way for massive cost reductions in humanoid robot deployments. The new capability could also vastly expand the range of environments and the scope of tasks humanoids could perform, enabling deployments in disaster zones,…

### [Video Friday: Kangaroo Hit the Beach for Some Fun in the Sun](https://spectrum.ieee.org/video-friday-pal-robotics-kangaroo)

**IEEE Spectrum Robotics** · 11 Dec · relevance 14.2

Video Friday is your weekly selection of awesome robotics videos, collected by your friends at IEEE Spectrum robotics. We also post a weekly calendar of upcoming robotics events for the next few months. Please send us your events for inclusion. ICRA 2027 : 24–28 May 2027, SEOUL RSS 2027 : 6–11 July 2027, ATHENS Enjoy today’s videos! We took Kangaroo again…

### [Keep-In-Touch (KIT): Preserving Task-Critical Contact in Humanoid Loco-Manipulation Using Generated Human Video](https://arxiv.org/abs/2612.37691v1)

**arXiv — Robotics** · 22 Dec · relevance 13.8

Recording human demonstrations for every new humanoid loco-manipulation task is costly. A video model can instead generate one from an image and an instruction. Errors in 3D reconstruction and retargeting can shift the hands away from the demonstrated contacts, leaving the policy to rediscover how to grasp each object. We present Keep-In-Touch (KIT), which…

### [Video Friday: All-Terrain Quadruped Rocks Arms](https://spectrum.ieee.org/video-friday-quadruped-robot-arms)

**IEEE Spectrum Robotics** · 18 Dec · relevance 12.4

Video Friday is your weekly selection of awesome robotics videos, collected by your friends at IEEE Spectrum robotics. We also post a weekly calendar of upcoming robotics events for the next few months. Please send us your events for inclusion. ICRA 2027 : 24–28 May 2027, SEOUL RSS 2027 : 6–11 July 2027, ATHENS Enjoy today’s videos! Meet Kyon, IIT’s new…

### [RAP: Resolution-Aware World-Model Planning via Error-Guided Early Stopping](https://arxiv.org/abs/2612.37619v1)

**arXiv — Robotics** · 22 Dec · relevance 11.3

World-model planners choose a robot's actions by refining candidate action sequences over a fixed number of search rounds, and each round evaluates every candidate with the world model. However, additional rounds can keep lowering the predicted goal cost while the executed plan gets worse. Choosing the number of rounds for a new task is difficult, because…

## Machine Behaviour

### [Digital Nudges for Secure Development: A Controlled Experiment on LLM-Assisted Coding](https://arxiv.org/abs/2612.37424v1)

**arXiv — AI, language and HCI** · 22 Dec · relevance 13.2

CONTEXT: Large Language Models (LLMs) are rapidly changing the way software systems are developed thanks to their code generation and semantic reasoning capabilities. Yet, LLM-generated code may contain security weaknesses that require close scrutiny by software developers who often lack the expertise, motivation, or awareness to address them. OBJECTIVES:…

### [LLMs as Trustors: Trustworthiness Evaluation and Task Delegation in Large Language Models](https://arxiv.org/abs/2612.37295v1)

**arXiv — AI, language and HCI** · 22 Dec · relevance 13.1

LLM-based agents increasingly act as trustors in hybrid multi-agent systems, delegating tasks to humans and other agents. According to the socio-cognitive model of trust, task delegation should depend on the trustee's competence and willingness, which form its trustworthiness, and on the adequacy of the context, which can affect delegation although it is…

### [Things I Learned - 20 Dec 2026](https://www.s-anand.net/blog/things-i-learned-20-dec-2026)

**S Anand** · 20 Dec · relevance 12.3

This week, I learned: Since my enterprise Gemini blocks the agy config for tool permissions to “always-proceed” (denied by admin), my permissions.allow list includes sudo , rm , npx , uv , docker , curl , … You know that nervous laugh that builds up before the roller-coaster is about to turn you upside down? That’s building up right now! A few hours later,…

## Safety

### [Things I Learned - 13 Dec 2026](https://www.s-anand.net/blog/things-i-learned-13-dec-2026)

**S Anand** · 13 Dec · relevance 11.1

This week, I learned: Comment from a Singapore-Indian ex-consultant banker: “Banks make implementing blockchain hard. Large incumbents have an advantage in international payments and won’t cooperate. So, replacing something like SWIFT is much harder than, say, a domestic payments system like UPI or PayNow, which are enforceable.” However, SWIFT blockchain…

<details>
<summary>Sources unavailable during this run</summary>

- **Google DeepMind:** `not well-formed (invalid token): line 1, column 0`

</details>

---

Generated by [`scripts/collect_daily.py`](./scripts/collect_daily.py) using [`data/sources.json`](./data/sources.json).
