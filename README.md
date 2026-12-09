<p align="center">
  <img src="assets_/tom.png" alt="Tom loves Transformer Architecture" width="380"/>
</p>

<h1 align="center">Rajvansh Malhotra</h1>

<p align="center">
  Machine Learning Engineer &nbsp;·&nbsp; LLM Agents &nbsp;·&nbsp; GPU Performance<br>
  B.Tech Computer Engineering, NIT Kurukshetra (2023 – 2027)
</p>

<p align="center">
  <a href="https://linkedin.com/in/rajvanshm1"><img src="https://img.shields.io/badge/LinkedIn-rajvanshm1-0A66C2?style=flat&logo=linkedin&logoColor=white"></a>
  <a href="mailto:2004rajvansh@gmail.com"><img src="https://img.shields.io/badge/Email-2004rajvansh%40gmail.com-D14836?style=flat&logo=gmail&logoColor=white"></a>
</p>

---

## About me

I'm a computer engineering student who loves the point where machine learning meets real systems. I enjoy training models, and I enjoy it even more when I understand why they behave the way they do, and when that understanding turns into something faster, more reliable or more useful to real people.

My work spans:
- **LLM agents and retrieval systems:** ReAct agents, RAG pipelines, LLM evaluation.
- **Model training:** reinforcement learning, LoRA fine-tuning, physics-informed networks.
- **Performance:** GPU kernels, scheduling, and shaving seconds off production pipelines.

I like reading a paper and then building the idea myself, from scratch where I can. I care about honest engineering: I measure before I claim, I report what didn't work alongside what did, and I build things other people can pick up and extend.

---

## Featured project: SCOOBY

**[SCOOBY: Scheduling and Code Optimization for Optimal Batch Yield](https://github.com/RajvanshMalhotra/SCOOBY)**. A self-healing, self-improving system for training large models. My B.Tech final-year project (2026).

Training on GPUs wastes much of the hardware's potential: one slow or failing GPU holds back the whole cluster, and much of the code moves far more data through memory than it needs to. SCOOBY tackles both problems with two cooperating AI agents.

**Cluster agent.** A PPO reinforcement-learning agent that judges every GPU against its own normal speed. It decides in **0.17 ms** whether to wait, rebalance work, remove a machine, or bring it back.
- In a live distributed-training test under GPU overload, it kept **78%** of training speed, compared with 54% with no agent.
- In simulation under heavy faults it beats the best hand-written rule by up to **12.2 points** of goodput.

**Kernel agent.** A 1.7B-parameter model I trained with reinforcement learning (GRPO) and LoRA. It writes Triton GPU kernels and hot-swaps the fastest verified one into a running training job.
- On the official KernelBench benchmark it solves **49%** of Level 1 problems, up from 38%.
- It beats `torch.compile` on **9%** of problems, up from 3%.
- **It learned a compiler's strategy from examples.** Explaining the strategy in the prompt failed: the model ignored it in 70 of 75 attempts. Training it on 117 verified examples took the harder fused problems from **1 to 16 of 25**.

**Strict kernel checker.** It tests every kernel on hidden inputs, unseen shapes, and both training and evaluation modes. Across 5,857 kernels it caught **2.7%** that standard checks wrongly passed.

**Recursive self-improvement.** A pipeline in which the model retrains on its own checker-verified kernels, behind a statistical gate. It is evaluated through pre-registered experiments with significance tests.

---

## Projects

### [Sam](https://github.com/RajvanshMalhotra/sam): Hinglish voice co-driver, winner of the Gnani.ai hackathon
- **A voice-first co-passenger for Indian roads.** Say "Hey Sam" and it navigates, finds dhabas along the route ahead, plays music, orders groceries on the way home, and calls for help if you crash. All of it in Hindi, English or anything in between.
- **The voice pipeline.** Gnani Vachana speech-to-text, tuned for Hinglish, and Gnani text-to-speech with consent-based voice cloning. The reasoning model is Gnani's 30B Evon, which I self-host on vLLM on an H100, with a small classifier that hints which tool to use.
- **Memory.** It remembers songs, places, visits and preferences, so "wahi wala gaana" plays the song from yesterday's drive.
- **Safety.** Crash detection with an SOS flow (an SMS with your location and nearby hospitals, a call, and a call-112 announcement). A Guardian mode quiets Sam's chatter at speed and suggests breaks.
- **Built end to end:** a Kotlin Android app (phone, car stereo and Android Auto) and a FastAPI server that orchestrates the tools, with whole-conversation evals against the real model.

### [The Agent Exchange](https://github.com/RajvanshMalhotra/razorpay): agentic commerce on Razorpay, built solo
- **An AI agent for every merchant.** Each Razorpay merchant gets an agent that finds trading partners, negotiates prices, settles on real Razorpay payments and keeps the books.
- **Explainable, bounded money movement.** Every payment passes a policy gate that records its ruling **before** any money moves, with per-payment and unknown-counterparty caps.
- **Self-repairing books.** An accountant agent reconciles against Razorpay. When the books drift from Razorpay, it freezes only the affected merchant, repairs the record using Razorpay's own IDs, and resumes trading.
- **Recorded run:** 32 merchant agents, 67 negotiations, and ₹1,39,884 committed on Razorpay test-mode orders. The gate ruled 49 payments allowed and 25 refused; 17 of 21 drifts were repaired with no human involved. 708 tests.

### [Gotham Orbital](https://github.com/RajvanshMalhotra/optimum_ReAct): agentic satellite intelligence platform
- **Agents and memory.** A multi-agent platform I designed and built from scratch on my own ReAct framework. It runs **3 concurrent LLM agents** over a hybrid memory layer that combines BM25 search, embeddings and a knowledge graph.
- **Production backend.** Deployed on **AWS EC2** with Docker and GitHub Actions CI/CD, with concurrency limits and automatic retries for resilience. The frontend is in [Gotham-frontend](https://github.com/RajvanshMalhotra/Gotham-frontend).

### [BLR Parking Intelligence](https://github.com/RajvanshMalhotra/rag-it-all-/tree/main/blr-parking-rag): Flipkart Gridlock Hackathon
- **Hotspots and patrols.** An AI system over **298,443** GPS parking-violation records in Bengaluru. It ranks hotspots by urgency, predicts how congestion spreads, and plans a 5-stop patrol route.
- **Grounded answers.** A RAG pipeline on Qwen3-8B answers questions. Every answer is fact-checked asynchronously by three judge models, with no added wait for the user, and rejected answers feed a loop that improves future prompts.
- **Unbiased ranking.** The LightGBM LambdaRank model is trained on hotspot growth rate, grounded in traffic-flow theory, instead of heuristic scores.

### [Yojana AI](https://github.com/RajvanshMalhotra/yojana_ai): bilingual government-scheme discovery
- **A Hindi/English voice assistant** that helps citizens find government schemes they qualify for.
- **Faster responses.** Profiling the three slowest steps and moving lightweight tasks to a faster model (Groq Llama 3.1 8B) cut response time from **33 s to under 5 s**.
- **Faster speech.** Streaming the spoken reply sentence by sentence, while the answer is still being generated, cut the perceived audio delay from **20 s to about 2 s**.

### [Battery Health Optimization](https://github.com/RajvanshMalhotra/battery-management-): published in IEEE Xplore
- **The model.** A physics-informed neural network (PyTorch) that estimates battery charge and health in real time, with the battery's physics equations built into the training loss. It reaches **R² = 0.997**.
- **On-device deployment.** It runs on a low-cost **ESP32** as a C++ TinyML engine, so no cloud connection is needed.

### [Amazon ML Challenge 2026](https://github.com/RajvanshMalhotra/winning_ml_challenge_sol): business entity resolution, All-India Rank 313
- **The task.** Matching noisy business records across three independent sources that share no common IDs.
- **The result.** A final leaderboard score of **0.987** macro F0.5.

---

## Experience

**AI/ML Intern, Samvedya AI**, in collaboration with AIIMS Delhi (Mar – May 2025)
- **Visual-abstract tool.** Shipped, in 3 weeks, an MVP that converts PNG designs into SVG using vision-model analysis and chained LLM calls. It speeds up visual-abstract creation for clinical research.
- **Clinical Q&A.** Built a RAG pipeline for grounded question answering over clinical visual abstracts. It reached **80% answer accuracy** in deployment at AIIMS Delhi.

**Machine Learning Research Intern, NIT Kurukshetra** (Jun – Dec 2024)
- **Deepfake detection.** Raised accuracy from **60% to 82%** by extracting VGG19 features, selecting the top 1,000 with a Random Forest, and moving to a Vision Transformer.
- **Facial geometry.** Added facial-geometry features with OpenCV and trained a custom neural network on them, reaching state-of-the-art accuracy on the dataset. The paper is under review.

---

## Achievements

- **Winner, Gnani.ai hackathon**, with Sam, a Hinglish voice co-driver.
- **Amazon ML Challenge 2026:** All-India Rank **313**, up from Rank 2313 in 2025.
- **Top 50** in the Rumik Hackathon.
- **IEEE Xplore publication** on physics-informed battery health estimation.
- **300+** problems solved on LeetCode and other platforms.
- **Taekwondo:** 3 gold medals and 1 silver.

---

## Tools I work with

**Languages:** Python, C/C++, SQL<br>
**LLMs:** fine-tuning (LoRA, QLoRA), RAG and retrieval, ReAct agents, LLM evaluation (LLM-as-a-judge), prompt engineering<br>
**Machine learning:** PyTorch, Triton, TensorFlow, scikit-learn, LightGBM, OpenCV, Pandas, Matplotlib<br>
**Systems:** FastAPI, Docker, AWS EC2, GitHub Actions, MLflow, Git

---

## Beyond code

Outside engineering I'm a dedicated watch enthusiast and a martial artist. I find the same joy in a well-made mechanical movement that I find in a well-designed system: many small parts, each doing its job precisely, adding up to something that just works.

<p align="center"><i>"किसी चीज़ को शिद्दत से चाहो तो पूरी कायनात तुम्हें उससे मिलाने में लग जाती है"</i><br>
<sub>When you truly want something, the whole universe conspires to help you achieve it.</sub></p>
