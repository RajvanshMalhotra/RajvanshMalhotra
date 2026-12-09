<p align="center">
  <img src="assets_/tom.png" alt="Tom loves Transformer Architecture" width="420"/>
</p>

<h1 align="center">Hi, I'm Rajvansh 👋</h1>

<p align="center">
  <b>ML engineer · LLM agents · GPU performance</b><br>
  Computer Engineering, NIT Kurukshetra<br>
  <i>I train models, build agents, and make GPUs stop slacking off.</i>
</p>

<p align="center">
  <a href="https://linkedin.com/in/rajvanshm1"><img src="https://img.shields.io/badge/LinkedIn-rajvanshm1-0A66C2?style=flat&logo=linkedin&logoColor=white"></a>
  <a href="mailto:2004rajvansh@gmail.com"><img src="https://img.shields.io/badge/Email-2004rajvansh%40gmail.com-D14836?style=flat&logo=gmail&logoColor=white"></a>
  <img src="https://komarev.com/ghpvc/?username=RajvanshMalhotra&style=flat&label=profile%20views">
</p>

---

## 🔦 Featured: [SCOOBY](https://github.com/RajvanshMalhotra/SCOOBY)

**Scheduling and Code Optimization for Optimal Batch Yield.** Two AI agents that keep GPU training jobs fast. My final-year project, built end to end.

- ⚡ **Kernel agent.** A 1.7B model I trained (GRPO + LoRA) writes Triton GPU kernels, checks they are genuine, and hot-swaps them into a running training job.
  - **49%** of KernelBench Level 1 correct, up from 38%.
  - **9%** of problems faster than `torch.compile`, up from 3%.
- 🧠 **Taught it to think like a compiler.** Telling the model the strategy failed: it ignored the rule 70 of 75 times. Showing it 117 verified examples took fused problems from **1 → 16 of 25**.
- 🧭 **Cluster agent.** An RL policy that decides, in 0.17 ms, whether to wait out a slow GPU or act on it. It gains **+12.2** goodput points over the best hand-written rule under heavy faults.
- 🛡️ **Anti-cheat verifier.** LLM-written kernels can't fool it: it caught **9 of 9** planted cheat types.

All benchmark numbers come from the official KernelBench harness on an H100.

---

## 🏆 Highlights

| Achievement | Details |
|---|---|
| 📄 **IEEE conference paper (accepted)** | Battery health optimization with residual physics |
| 📄 **Deepfake detection paper (in review)** | Detection from facial geometry: golden ratios and eye-spacing ratios |
| 🥇 **Amazon ML Challenge 2025** | All-India Rank 2313 |
| ⚡ **SCOOBY** | Self-trained 1.7B kernel-writing model; KernelBench L1 49%, L2 1 → 16/25 |

## 🛠️ Things I've built

- **[SCOOBY](https://github.com/RajvanshMalhotra/SCOOBY):** GPU cluster and kernel optimisation agents (above).
- **[optimum_ReAct](https://github.com/RajvanshMalhotra/optimum_ReAct):** a ReAct agent written from scratch, with no framework hiding the interesting parts. It experiments with memory, orchestration and hierarchical thoughts.
- **LinkedIn AI agent → LIA 2.0:**
  - A job-application agent that scales to hundreds of jobs with multithreading and custom caching.
  - v2 adds Redis and task queues.
  - Rubric-based checks cut hallucinated answers sharply.
  - Lesson learned the fun way: prompt injection is real.
- **QLoRA fine-tuning:** 4-bit quantized LLM fine-tuning. The use case was creative; the engineering was serious.

## 🔭 Currently

Making small models punch above their weight: RL for code generation, verifiable rewards, self-improving agents, and getting more FLOPs out of every GPU.

## 💻 Toolbox

**ML / LLMs:** ![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat&logo=pytorch&logoColor=white) ![Triton](https://img.shields.io/badge/Triton-GPU%20kernels-76B900?style=flat) ![CUDA](https://img.shields.io/badge/CUDA-76B900?style=flat&logo=nvidia&logoColor=white) ![TensorFlow](https://img.shields.io/badge/TensorFlow-FF6F00?style=flat&logo=tensorflow&logoColor=white) ![Keras](https://img.shields.io/badge/Keras-D00000?style=flat&logo=keras&logoColor=white) ![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat&logo=scikit-learn&logoColor=white) ![MLflow](https://img.shields.io/badge/MLflow-0194E2?style=flat&logo=mlflow&logoColor=white) ![DVC](https://img.shields.io/badge/DVC-945DD6?style=flat&logo=dvc&logoColor=white)

**Backend / infra:** ![Python](https://img.shields.io/badge/Python-3670A0?style=flat&logo=python&logoColor=ffdd54) ![FastAPI](https://img.shields.io/badge/FastAPI-005571?style=flat&logo=fastapi) ![Docker](https://img.shields.io/badge/Docker-0db7ed?style=flat&logo=docker&logoColor=white) ![AWS](https://img.shields.io/badge/AWS-FF9900?style=flat&logo=amazon-aws&logoColor=white) ![Azure](https://img.shields.io/badge/Azure-0072C6?style=flat&logo=microsoftazure&logoColor=white) ![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat&logo=redis&logoColor=white) ![MongoDB](https://img.shields.io/badge/MongoDB-4ea94b?style=flat&logo=mongodb&logoColor=white) ![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat&logo=mysql&logoColor=white) ![Supabase](https://img.shields.io/badge/Supabase-3ECF8E?style=flat&logo=supabase&logoColor=white) ![Grafana](https://img.shields.io/badge/Grafana-F46800?style=flat&logo=grafana&logoColor=white) ![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2671E5?style=flat&logo=githubactions&logoColor=white)

**Languages:** ![Python](https://img.shields.io/badge/Python-3670A0?style=flat&logo=python&logoColor=ffdd54) ![C++](https://img.shields.io/badge/C++-00599C?style=flat&logo=c%2B%2B&logoColor=white) ![C](https://img.shields.io/badge/C-00599C?style=flat&logo=c&logoColor=white) ![Java](https://img.shields.io/badge/Java-ED8B00?style=flat&logo=openjdk&logoColor=white) ![JavaScript](https://img.shields.io/badge/JavaScript-323330?style=flat&logo=javascript&logoColor=F7DF1E) ![LaTeX](https://img.shields.io/badge/LaTeX-008080?style=flat&logo=latex&logoColor=white)

## 📊 Stats

<p>
  <img src="https://nirzak-streak-stats.vercel.app/?user=rajvanshmalhotra&theme=github_dark&hide_border=true" height="165">
  <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=rajvanshmalhotra&theme=github_dark&hide_border=true&layout=compact" height="165">
</p>

## ⌚ Off the clock

A watch nerd, from the dial colour to the movement. Basically Sheldon, but for watches and ML. Most of my best ideas show up around 3 AM, powered by caffeine.

---

<p align="center"><i>"किसी चीज़ को शिद्दत से चाहो तो पूरी कायनात तुम्हें उससे मिलाने में लग जाती है"</i></p>
