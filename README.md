<p align="center">
  <img src="assets_/tom.png" alt="Tom loves Transformer Architecture" width="380"/>
</p>

<h1 align="center">Rajvansh Malhotra</h1>

<p align="center">
  Machine Learning Engineer &nbsp;·&nbsp; LLM Agents &nbsp;·&nbsp; GPU Performance<br>
  B.Tech Computer Engineering, NIT Kurukshetra
</p>

<p align="center">
  <a href="https://linkedin.com/in/rajvanshm1"><img src="https://img.shields.io/badge/LinkedIn-rajvanshm1-0A66C2?style=flat&logo=linkedin&logoColor=white"></a>
  <a href="mailto:2004rajvansh@gmail.com"><img src="https://img.shields.io/badge/Email-2004rajvansh%40gmail.com-D14836?style=flat&logo=gmail&logoColor=white"></a>
</p>

---

## About me

I'm a computer engineering student who loves the point where machine learning meets real systems. I enjoy training models, but I enjoy it even more when I understand why they behave the way they do, and when that understanding turns into something faster, more reliable or more useful.

Most of my work sits in three areas:
- **Language-model agents** that plan, use tools and check their own work.
- **Training methods** such as reinforcement learning, LoRA and fine-tuning that help small models do more than their size suggests.
- **GPU performance:** the kernels, memory traffic and scheduling that decide how fast all of it runs.

I like reading papers and then building the idea myself, from scratch where I can. Building it is how I really learn it.

I care about honest engineering. I measure before I claim, I report what didn't work alongside what did, and I keep projects simple enough for someone else to pick up and extend. I'm always happy to learn from people who know more than I do, and to share what I've learned along the way.

---

## Featured project: SCOOBY

**[SCOOBY: Scheduling and Code Optimization for Optimal Batch Yield](https://github.com/RajvanshMalhotra/SCOOBY)**

My final-year project, and the most ambitious thing I have built so far. Training large models on GPUs wastes much of the hardware's potential: one slow GPU holds back the whole cluster, and much of the code makes far more trips to memory than it needs to. SCOOBY tackles both problems with two cooperating AI agents.

**The kernel agent** is a 1.7-billion-parameter model that I trained with reinforcement learning (GRPO) and LoRA. It writes custom Triton GPU kernels, proves they are genuinely correct, and swaps the fastest one into a running training job.
- On the official KernelBench benchmark it solves **49%** of Level 1 problems, up from 38% for the model I started with.
- It beats PyTorch's own compiler on **9%** of problems, up from 3%.

**Teaching it to think like a compiler.** The harder Level 2 problems chain several operations together. I studied how `torch.compile` handles them and tried to teach the model the same strategy.
- Explaining the strategy in the prompt did not work: the model ignored it in 70 of 75 attempts.
- Training it on 117 verified examples did: it went from **1 to 16 of 25** problems solved.

It taught me a lesson I keep coming back to: small models learn far more from good examples than from instructions.

**The cluster agent** is a reinforcement-learning policy that watches each GPU against its own normal behaviour. Every 0.17 milliseconds it decides whether to wait out a slowdown or act on it. Under heavy faults it keeps **12.2 percentage points** more useful training throughput than the best hand-written rule.

**A verifier that keeps everything honest.** Every generated kernel is tested in isolation, on hidden inputs, for signs of shortcuts. It caught all **9 of 9** types of cheating we planted.

---

## Achievements

- **IEEE conference paper (accepted).** Battery health optimization using residual physics: combining physical models with machine learning for more accurate battery health estimates.
- **Deepfake detection paper (under review).** A detection approach based on facial geometry, using proportions such as golden ratios and eye-spacing ratios.
- **Amazon ML Challenge 2026.** All-India Rank **313**.
- **SCOOBY.** A 1.7B kernel-writing model trained end to end, evaluated on the official KernelBench harness on NVIDIA H100 GPUs.

---

## Other things I have built

**[optimum_ReAct](https://github.com/RajvanshMalhotra/optimum_ReAct).** A ReAct-style agent written from scratch, without relying on an agent framework. Building it myself gave me full control over how the agent reasons and acts, and a much deeper understanding of memory, orchestration and hierarchical planning in agents.

**LinkedIn AI agent and LIA 2.0.** An autonomous job-application agent that scales to hundreds of applications through multithreading and a custom caching layer. The second version adds Redis and task queues for reliability. It uses rubric-based checks to keep the model's answers grounded, which reduced hallucinated responses substantially. It also gave me a hands-on understanding of prompt injection and how to defend against it.

**LLM fine-tuning with QLoRA.** 4-bit quantized fine-tuning of large language models, which makes it possible to adapt capable models on modest hardware.

---

## What I'm exploring now

I'm most excited about making small models genuinely capable:
- reinforcement learning with verifiable rewards;
- agents that improve themselves safely, without fooling themselves;
- getting the most out of every GPU through better kernels and smarter scheduling.

I'm always glad to talk about any of these, and open to research collaborations and roles where I can build and keep learning.

---

## Tools I work with

**Machine learning:** PyTorch, Triton, CUDA, TensorFlow, Keras, scikit-learn, Hugging Face, MLflow, DVC<br>
**Systems and backend:** Python, FastAPI, Docker, Redis, MongoDB, MySQL, Supabase, AWS, Azure, GitHub Actions, Grafana<br>
**Languages:** Python, C++, C, Java, JavaScript, LaTeX

---

## Beyond code

Outside engineering I'm a dedicated watch enthusiast. I find the same joy in a well-made mechanical movement that I find in a well-designed system: many small parts, each doing its job precisely, adding up to something that just works.

<p align="center"><i>"किसी चीज़ को शिद्दत से चाहो तो पूरी कायनात तुम्हें उससे मिलाने में लग जाती है"</i><br>
<sub>When you truly want something, the whole universe conspires to help you achieve it.</sub></p>
