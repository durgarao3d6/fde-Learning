# **AI Architecture Masterclass: LLM Benchmarking, Model Selection and Agentic AI**

**Topic:** Evaluating frontier AI models and designing intelligent, cost-effective AI systems\
**Level:** Intermediate to Advanced\
**Target audience:** AI Architects, Solution Architects, AI Engineers, Technical Leaders and AI Trainers\
**Suggested learning duration:** 2–3 hours, including practical exercises

These structured learning notes are based on the supplied transcript, expanded with architectural principles, enterprise use cases, technical explanations, practical exercises and further learning resources.

# **1. Executive summary**

The transcript explores how modern Large Language Models (LLMs) are evolving, how to compare their capabilities, and how AI architects should select the right models for real-world business applications.

It focuses on two important benchmarking platforms:

- **Artificial Analysis:** Comparing model intelligence, speed, cost and performance trade-offs.
- **METR:** Evaluating the ability of AI agents to independently complete increasingly complex and long-duration tasks.

The instructor identifies two major waves of AI capability improvement: pre-training scaling and post-training reasoning. The next major opportunity discussed is improving agent harnesses, which enable models to use tools, explore environments, verify results and solve problems independently.

The most important architectural principle from the session is:

**Do not select an AI model simply because it is at the top of a leaderboard. Select it based on measurable performance against your actual business requirements.**&#x20;

Pasted text(20261201-022124).txt



## **Key learning outcomes**

By the end of this lesson, you should be able to:

- Understand and interpret LLM benchmarks.
- Explain pre-training scaling, post-training and inference-time reasoning.
- Evaluate intelligence, latency and cost trade-offs.
- Understand and apply the Pareto frontier.
- Design a business-specific LLM evaluation framework.
- Explain METR's task-completion time horizon.
- Understand the importance of agent harness architecture.
- Design reliable, scalable and cost-optimized enterprise AI solutions.

# **2. Understanding LLM benchmarking**

## **2.1 What is an LLM benchmark?**

An LLM benchmark is a standardized evaluation designed to measure the capabilities of a language model across specific tasks.

Typical evaluation dimensions include:

| Capability             | What it measures                                |
| ---------------------- | ----------------------------------------------- |
| Reasoning              | Logical and multi-step problem-solving          |
| Mathematics            | Numerical and mathematical accuracy             |
| Coding                 | Code generation, debugging and problem-solving  |
| Knowledge              | Understanding of factual and domain information |
| Instruction following  | Ability to follow user requirements             |
| Language understanding | Comprehension and interpretation                |
| Tool usage             | Ability to interact with external systems       |
| Agentic capability     | Independent completion of multi-step tasks      |

Benchmarks provide a common reference point for comparing different models and providers.

However, a benchmark is not a complete representation of intelligence or business value.

## **2.2 Artificial Analysis**

[Artificial Analysis (@ArtificialAnlys) on X](https://images.openai.com/static-rsc-4/3uPKdw_vWMnR8ecmShGhrGsXBTfN7LKeA8p2FsKGpfsg5fpBfK7KXBaZV9dZKoswu79buY-s3dFheOf8Wa1bkY6SBl5be2130Nj9hgNDKY6qDTAg1WXRNNnzz3_iBm4Ikph_PqgElREqk2-HLi2cva0XTCr9OO8NbD3Z1D5sCjY?purpose=inline)

**Artificial Analysis**

Independent AI model benchmarking and comparison platform.

[Visit artificialanalysis.ai](https://artificialanalysis.ai/?utm_source=chatgpt.com)

Artificial Analysis helps architects compare models across several dimensions, including intelligence, inference speed and pricing.

The transcript strongly recommends using this platform as the starting point for model discovery and shortlisting.&#x20;

Pasted text(20261201-022124).txt



## **2.3 Artificial Analysis Intelligence Index**

The Intelligence Index is a composite benchmark score that combines performance across multiple evaluations.

Instead of examining every benchmark individually, architects can use the composite score to develop an initial understanding of a model's overall capabilities.

### **Composite intelligence evaluation**

Reasoning evaluations

Coding evaluations

Knowledge evaluations

Mathematical evaluations

**Composite Intelligence Index**

Standardized model comparison

**Candidate model shortlist**

Conceptual illustration, not the exact current Intelligence Index methodology.

### **Why benchmarks change over time**

As models improve, existing benchmarks become less effective at differentiating them. This phenomenon is called **benchmark saturation**.

Benchmark providers respond by introducing harder evaluations and, where possible, re-evaluating older models against newer tests to enable historical comparisons.&#x20;

Pasted text(20261201-022124).txt



### **Limitations of benchmarks**

| Limitation                  | Architectural implication                                   |
| --------------------------- | ----------------------------------------------------------- |
| Benchmark saturation        | Older tests may no longer differentiate models              |
| Training data contamination | Models may have encountered similar questions               |
| Domain mismatch             | General intelligence may not translate into domain accuracy |
| Composite scoring           | Strong aggregate performance can hide specific weaknesses   |
| Evaluation configuration    | Prompts and reasoning budgets can affect results            |
| Rapid model releases        | Rankings can quickly become outdated                        |

**Architect's takeaway:** Public benchmarks are discovery tools. Business-specific evaluations are decision tools.

# **3. Evolution of AI intelligence**

The instructor describes two major waves of innovation and anticipates continued progress through agent harness improvements.

Conceptual representation of the instructor's two S-curve hypothesis. Not historical benchmark data or a confirmed forecast.

## **3.1 Wave 1 — Pre-training scaling**

Pre-training is the process through which a language model learns patterns, relationships, language structures and knowledge from large datasets.

The first wave of capability improvements was driven primarily by increasing model parameters, training data and computational resources.

### **Chinchilla scaling laws**

The Chinchilla scaling laws describe how model size and training data should be balanced under a given computational budget.

The fundamental insight is that simply increasing the number of parameters is not sufficient. Training data must also scale appropriately.

| Scaling dimension | Purpose                          |
| ----------------- | -------------------------------- |
| Parameters        | Increase model learning capacity |
| Training tokens   | Increase exposure to information |
| Compute           | Enable larger training workloads |
| Data quality      | Improve useful learning signals  |
| Architecture      | Improve computational efficiency |

The transcript associates this first wave with the evolution of early GPT models through GPT-4o.&#x20;

Pasted text(20261201-022124).txt



## **3.2 Wave 2 — Post-training and reasoning**

The second wave is associated with models that improve their ability to reason, solve problems and generate more accurate outcomes.

| Technique                    | Purpose                                          |
| ---------------------------- | ------------------------------------------------ |
| Supervised fine-tuning (SFT) | Learn from high-quality demonstrations           |
| RLHF                         | Reinforcement learning from human feedback       |
| DPO                          | Direct preference optimization                   |
| RLVR                         | Reinforcement learning with verifiable rewards   |
| Inference-time scaling       | Allocate more computation during problem-solving |

### **RLVR — Reinforcement Learning with Verifiable Rewards**

RLVR is a training approach in which a model receives feedback based on whether its generated solution satisfies an objectively verifiable condition.

It is particularly useful for mathematics, programming, structured problem-solving and formal reasoning.

### **How RLVR works**

For example, a model generates a Python function, an automated test suite checks the function, and the training process rewards solutions that pass the tests.

The transcript identifies RLVR and reasoning as important drivers of the second wave of capability improvements.&#x20;

Pasted text(20261201-022124).txt



### **Training-time versus inference-time scaling**

| Dimension | Training-time scaling                 | Inference-time scaling                   |
| --------- | ------------------------------------- | ---------------------------------------- |
| When      | During model development              | During model execution                   |
| Objective | Improve learned capabilities          | Improve a particular response            |
| Mechanism | Data, parameters and training compute | Additional reasoning, search or sampling |
| Cost      | Model development                     | Per-request execution                    |
| Example   | Training a larger model               | Using a higher reasoning budget          |

## **3.3 Wave 3 — Agent harness engineering**

As an architectural extension of the transcript, we can describe the emerging opportunity as a third wave: **system-level intelligence**.

Rather than relying exclusively on improvements to the underlying model, architects improve the surrounding system.

This includes tool calling, planning, retrieval, memory, execution environments, verification, orchestration and feedback loops.

A capable model inside a well-designed harness can outperform a stronger standalone model on certain business tasks.

# **4. The three pillars of LLM model selection**

The transcript emphasizes three fundamental dimensions for comparing LLMs: intelligence, speed and cost.

## **4.1 Intelligence — Functional requirements**

Intelligence should be measured in terms of the model's ability to solve the intended business problem.

For an enterprise application, this could mean invoice extraction accuracy, correct customer support resolutions, successful code generation, document analysis or regulatory compliance.

## **4.2 Speed — Non-functional requirements**

Speed is not simply the number of tokens generated per second.

| Metric             | Description                                |
| ------------------ | ------------------------------------------ |
| TTFT               | Time to first token                        |
| TPS                | Output tokens per second                   |
| End-to-end latency | Total time to complete a request           |
| P95 latency        | Time within which 95% of requests complete |
| Throughput         | Requests processed per unit of time        |
| Concurrency        | Simultaneous requests supported            |

A customer-facing chatbot might require responses within seconds, whereas a background research agent could operate for several minutes.

## **4.3 Cost — Economic requirements**

The total cost of an AI application extends beyond the published model token price.

\\[ C\_{\text{total}} = C\_{\text{input}}+C\_{\text{output}}+ C\_{\text{tools}}+C\_{\text{infra}}+ C\_{\text{retries}}+C\_{\text{review}} \\]

The transcript also highlights an important misconception: **open-source or open-weight models are not necessarily free to operate.** Hosting, GPUs, electricity, infrastructure and maintenance all contribute to operational costs.&#x20;

Pasted text(20261201-022124).txt



### **Proprietary versus open-weight models**

| Dimension      | Proprietary API                   | Self-hosted open-weight model   |
| -------------- | --------------------------------- | ------------------------------- |
| Initial setup  | Usually simpler                   | More complex                    |
| Infrastructure | Provider managed                  | Organization managed            |
| Pricing        | Typically usage based             | Compute and operations          |
| Customization  | Provider dependent                | Often greater flexibility       |
| Data control   | Contract and deployment dependent | Greater direct control possible |
| Scaling        | Provider managed                  | Requires capacity planning      |
| Maintenance    | Lower operational burden          | Higher operational burden       |

Open weights and open source are not always equivalent. Architects should review the model's licensing terms before commercial deployment.

# **5. Pareto frontier — Selecting the optimal AI model**

The Pareto frontier is one of the most valuable concepts in the transcript for AI architects.

A model is Pareto optimal when no other candidate provides equal or better performance at equal or lower cost, with at least one dimension strictly improved.

## **Interactive Pareto frontier**

Illustrative models and prices for training purposes.

Pareto optimal

Dominated

Budget

Maximum budget per workload

### **$2.00**

Optimal candidate

# **Model D**

Quality score

# **89%**

Execution cost

# **$1.20**

### **Example interpretation**

| Model | Cost  | Quality | Pareto optimal? |
| ----- | ----- | ------- | --------------- |
| A     | $0.10 | 62%     | Yes             |
| B     | $0.30 | 78%     | Yes             |
| C     | $0.80 | 72%     | No              |
| D     | $1.20 | 89%     | Yes             |
| E     | $3.00 | 83%     | No              |
| F     | $5.00 | 96%     | Yes             |
| G     | $8.00 | 91%     | No              |

Model C is dominated by Model B because B is both cheaper and more accurate.

Model G is dominated by Model F for the same reason.

### **Architectural application**

In a production environment, construct your own Pareto frontier using business-task accuracy, cost per successful task and latency.

A model that appears inferior on a public leaderboard may become Pareto optimal for your specific workload.

This is precisely why the instructor recommends using the Artificial Analysis frontier for shortlisting rather than final decision-making.&#x20;

Pasted text(20261201-022124).txt



# **6. METR — Measuring agentic intelligence**

**METR** is an AI evaluation and safety research organization.

Website: [metr.org](https://metr.org/?utm_source=chatgpt.com)

While conventional benchmarks focus heavily on model performance against defined questions, METR's time-horizon evaluations explore how difficult a task an AI system can complete independently.

## **6.1 Human task-completion time horizon**

METR uses human expert task-completion time as a measure of task difficulty.

### **Understanding task difficulty**

Simple function implementation

**15 minutes**

Debugging a software component

**1 hour**

Implementing a complex feature

**4 hours**

Multi-component engineering task

**12 hours**

Illustrative human task durations, not measured METR results. Bar lengths are schematic.

If an AI agent has a 50% time horizon of 12 hours, it means that the estimated success probability is 50% for tasks that typically take human experts around 12 hours.

It does **not** mean that the AI agent itself takes 12 hours to complete the task.

The transcript explains both 50% and 80% task-completion horizons and emphasizes the importance of objectively verifiable outcomes.&#x20;

Pasted text(20261201-022124).txt



## **6.2 Artificial Analysis versus METR**

| Dimension         | Artificial Analysis            | METR time horizon                           |
| ----------------- | ------------------------------ | ------------------------------------------- |
| Primary focus     | Model comparison               | Agent task-completion capability            |
| Measurement       | Composite benchmark scores     | Human-equivalent task duration              |
| Cost              | Important comparison dimension | Not the primary horizon metric              |
| Speed             | Important comparison dimension | Not the primary horizon metric              |
| Task type         | Multiple evaluation categories | Primarily technical tasks in the transcript |
| Agent harness     | Depends on evaluation setup    | Important part of the evaluated system      |
| Architectural use | Model shortlisting             | Autonomy and agent capability assessment    |

## **6.3 Improving reliability through multiple attempts**

The transcript explains that even an agent with a 50% success rate can be useful when outcomes are verifiable and multiple attempts are possible.

Assuming independent attempts, the probability that at least one attempt succeeds is:

\\[ P(\text{success})=1-(1-p)^n \\]

Where \\(p\\) is the probability of success per attempt and \\(n\\) is the number of attempts.

## **Agent reliability simulator**

Single-attempt success rate

### **50%**

Number of attempts

### **10**

Cost per attempt ($)

At least one success

# **99.902%**

Cost of all attempts

# **$1.00**

Assumes independent attempts and a reliable verifier. Real model failures may be correlated.

For an agent with a 50% success probability:

| Attempts | Probability of at least one success |
| -------- | ----------------------------------- |
| 1        | 50%                                 |
| 2        | 75%                                 |
| 3        | 87.5%                               |
| 5        | 96.875%                             |
| 10       | 99.902%                             |

### **Important architectural caution**

Repeated execution does not automatically guarantee reliability.

Models can repeat the same mistake, verification mechanisms can be flawed, and additional attempts increase costs. Parallel execution can also introduce infrastructure constraints and unwanted side effects.

Therefore, use diverse attempts, independent verification, execution limits and human approval where appropriate.

# **7. Agent harness architecture**

## **7.1 What is an agent harness?**

An agent harness is the software infrastructure surrounding an LLM that enables it to perform tasks beyond simple text generation.

A useful distinction is:

**LLM = reasoning engine**

**Harness = execution, coordination and control infrastructure**

**AI agent = model operating within a harness**

The transcript identifies harness improvements as an important driver of increasingly autonomous AI systems.&#x20;

Pasted text(20261201-022124).txt



## **7.2 Enterprise AI agent reference architecture**

Cross-cutting services: observability, audit logging, cost tracking, privacy, monitoring and evaluation.

## **7.3 Core architectural components**

| Component         | Responsibility                                           |
| ----------------- | -------------------------------------------------------- |
| Orchestrator      | Coordinates execution and workflows                      |
| Planner           | Decomposes objectives into subtasks                      |
| Model router      | Selects an appropriate model for each task               |
| Tool calling      | Interacts with APIs and enterprise applications          |
| RAG               | Retrieves relevant external knowledge                    |
| State management  | Tracks workflow progress and context                     |
| Memory            | Retains useful information across permitted interactions |
| Sandbox           | Isolates code and tool execution                         |
| Verifier          | Evaluates correctness and completeness                   |
| Guardrails        | Enforces security and business policies                  |
| Human-in-the-loop | Provides oversight and approval                          |
| Observability     | Tracks errors, latency, tokens and costs                 |

## **7.4 Why coding agents are improving rapidly**

Software engineering tasks often provide objective feedback mechanisms, such as unit tests, compilation results, integration tests, static analysis and acceptance criteria.

In contrast, evaluating a business strategy or presentation involves subjective judgment and uncertain real-world outcomes.

| Easily verifiable tasks | Difficult-to-verify tasks |
| ----------------------- | ------------------------- |
| Code generation         | Business strategy         |
| Mathematical problems   | Creative direction        |
| SQL query execution     | Leadership decisions      |
| Data transformation     | Market predictions        |
| Schema validation       | Business idea viability   |
| Automated testing       | Presentation quality      |

The transcript argues that verifiable tasks are particularly well suited to agentic systems and predicts that less measurable tasks may improve more slowly. This is the instructor's hypothesis, not an established limit on AI capability.&#x20;

Pasted text(20261201-022124).txt



# **8. Enterprise LLM evaluation framework**

This section extends the transcript into a practical architecture methodology.

## **8.1 Model selection lifecycle**

1. **Define the business objective**

   Identify the commercial outcome, users and expected value.
2. **Define functional and non-functional requirements**

   Accuracy, security, latency, availability, compliance and budget.
3. **Create a golden evaluation dataset**

   Representative business inputs with expected outcomes and acceptance criteria.
4. **Shortlist candidate models**

   Use Artificial Analysis, provider documentation and deployment constraints.
5. **Execute controlled experiments**

   Compare candidates using consistent tasks, prompts and evaluation conditions.
6. **Build a business-specific Pareto frontier**

   Measure quality, latency and total execution cost.
7. **Deploy with guardrails**

   Introduce model routing, verification, fallback and human escalation.
8. **Continuously evaluate**

   Monitor production outcomes, regressions and new model releases.

## **8.2 Enterprise evaluation scorecard**

The following is an example weighted scoring framework.

| Evaluation criterion | Weight   | Measurement                |
| -------------------- | -------- | -------------------------- |
| Task accuracy        | 30%      | Golden dataset results     |
| Reliability          | 15%      | Consistency across runs    |
| Cost efficiency      | 15%      | Cost per successful task   |
| Latency              | 10%      | P95 end-to-end latency     |
| Security             | 10%      | Security evaluations       |
| Groundedness         | 10%      | Evidence-supported answers |
| Integration          | 5%       | Tool and API compatibility |
| Maintainability      | 5%       | Operational complexity     |
| **Total**            | **100%** |                            |

Mandatory security, compliance and privacy requirements should be treated as hard acceptance gates rather than criteria that can be compensated for by a higher intelligence score.

# **9. Practical case study — Enterprise invoice processing**

## **Business scenario**

An enterprise processes 100,000 invoices every month. It wants to automate extraction, validation and exception handling using AI.

The objective is not to deploy the smartest available LLM. The objective is to maximize accurate invoice processing while reducing operational costs.

### **Proposed solution architecture**

## **9.1 Model routing strategy**

Use an inexpensive model for routine invoices, a more capable model for complex invoices, deterministic business rules for validation and human reviewers for unresolved exceptions.

This pattern is known as **model cascading**.

## **9.2 Cost optimization simulator**

## **Enterprise model cascading calculator**

Monthly invoice volume

Economy model / invoice ($)

Premium model / invoice ($)

Escalation to premium model

**10%**



Estimated monthly model cost

Premium model only

**$5,000.00**



Model cascading

**$1,000.00**



Monthly savings

# **$4,000.00**

Annual savings

# **$48,000.00**

Cost reduction

# **80.0%**

Premium model calls

# **10,000**

Hypothetical pricing. Excludes OCR, hosting, validation, human review and other operational expenses. Assumes equivalent acceptable output quality.

With the default assumptions, the premium-only approach costs $5,000 per month, while model cascading costs $1,000 per month.

This represents a potential 80% reduction in model execution costs, provided that the resulting system meets the required accuracy and reliability thresholds.

# **10. Practical hands-on lab**

## **Lab: Build a multi-model LLM evaluation system**

**Duration:** 60–90 minutes

**Objective:** Learn how to select an appropriate LLM using measurable business outcomes instead of relying solely on public rankings.

### **Lab requirements**

| Category            | Suggested tools                          |
| ------------------- | ---------------------------------------- |
| Programming         | Python                                   |
| Model access        | Provider APIs or OpenRouter              |
| Data analysis       | Pandas                                   |
| Visualization       | Matplotlib                               |
| Evaluation          | Promptfoo, DeepEval or custom evaluators |
| Agent orchestration | LangGraph or provider agent SDKs         |
| Observability       | Langfuse or Phoenix                      |

### **Exercise 1 — Candidate model selection**

Visit [Artificial Analysis](https://artificialanalysis.ai/?utm_source=chatgpt.com) and identify four candidate models: a premium reasoning model, a fast general-purpose model, a low-cost model and an open-weight model.

Record the intelligence score, input and output prices, inference speed, context window, provider and deployment options.

### **Exercise 2 — Prepare a golden dataset**

Create 50–100 representative business tasks.

For example, use invoice extraction, customer support classification or structured document analysis.

Each test case should contain the input, expected output, evaluation method, difficulty level and business acceptance criteria.

### **Exercise 3 — Implement a benchmark runner**

The following Python starter demonstrates how to evaluate a structured extraction task across multiple models using an OpenAI-compatible endpoint.

```
import osimport jsonimport timeimport pandas as pdfrom openai import OpenAIclient = OpenAI(    api_key=os.environ["LLM_API_KEY"],    base_url=os.environ["LLM_BASE_URL"])# Replace with actual model IDs and current prices.# Prices are in USD per million tokens.MODELS = {    "model-a": {"input": 0.5, "output": 2.0},    "model-b": {"input": 2.0, "output": 8.0},    "model-c": {"input": 5.0, "output": 20.0}}TEST_CASES = [    {        "input": "Invoice INV-101. Total USD 250.",        "expected": {            "invoice_id": "INV-101",            "total": 250        }    },    {        "input": "Invoice INV-102. Total USD 750.",        "expected": {            "invoice_id": "INV-102",            "total": 750        }    }]
```

This is a teaching starter rather than a production benchmark. Replace the placeholder model identifiers and prices, use a larger test dataset, account for failed-request costs and repeat experiments before drawing conclusions.

### **Exercise 4 — Analyze results**

Create a scatter plot with cost per successful task on the x-axis and task accuracy on the y-axis. Identify the Pareto-optimal models.

### **Exercise 5 — Prepare an Architecture Decision Record (ADR)**

Document the business problem, candidate models, evaluation methodology, experimental results, selected model, rejected alternatives, trade-offs, security considerations and conditions for future reassessment.

**Expected lab deliverable:** An evidence-based model selection recommendation supported by experimental results.

# **11. AI architecture design patterns derived from the lesson**

| Design pattern                 | Purpose                        | Example                                 |
| ------------------------------ | ------------------------------ | --------------------------------------- |
| Model routing                  | Select models dynamically      | Simple versus complex queries           |
| Model cascading                | Reduce execution cost          | Economy model followed by premium model |
| Best-of-N                      | Improve probability of success | Multiple candidate code solutions       |
| Generator-verifier             | Validate generated outputs     | Code generation with unit tests         |
| Planner-executor               | Manage complex tasks           | Research and analysis agent             |
| Human-in-the-loop              | Control high-risk decisions    | Financial document approval             |
| Retrieval-augmented generation | Improve knowledge grounding    | Enterprise policy assistant             |
| Fallback model                 | Improve availability           | Alternate provider during outages       |
| Budget-aware agent             | Prevent excessive execution    | Token, time and tool-call limits        |
| Continuous evaluation          | Detect regressions             | Automated model release testing         |

These patterns are architectural extensions of the transcript's core principles.

# **12. Further learning resources**

## **12.1 Essential benchmarking platforms**

[image](https://www.google.com/s2/favicons?domain=https://artificialanalysis.ai\&sz=32)

[**Artificial Analysis**](https://artificialanalysis.ai/?utm_source=chatgpt.com)

Model intelligence, speed, pricing and Pareto frontier comparisons.

Priority: Essential · Model selection

[image](https://www.google.com/s2/favicons?domain=https://metr.org\&sz=32)

[**METR**](https://metr.org/?utm_source=chatgpt.com)

Agent capability, task-completion horizons and AI safety evaluations.

Priority: Essential · Agentic AI

[image](https://www.google.com/s2/favicons?domain=https://lmarena.ai\&sz=32)

[**LM Arena**](https://lmarena.ai/?utm_source=chatgpt.com)

Comparative model evaluation using human preferences.

Priority: Recommended · Model quality

[image](https://www.google.com/s2/favicons?domain=https://www.swebench.com\&sz=32)

[**SWE-bench**](https://www.swebench.com/?utm_source=chatgpt.com)

Evaluation of AI systems on real-world software engineering problems.

Priority: Recommended · Coding agents

## **12.2 Research papers**

| Research paper                                                                                                                 | Learning objective                                 |
| ------------------------------------------------------------------------------------------------------------------------------ | -------------------------------------------------- |
| [Training Compute-Optimal Large Language Models](https://arxiv.org/abs/2203.15556?utm_source=chatgpt.com)                      | Chinchilla scaling laws                            |
| [Scaling Laws for Neural Language Models](https://arxiv.org/abs/2001.08361?utm_source=chatgpt.com)                             | Relationships between compute, data and model size |
| [Training Language Models to Follow Instructions with Human Feedback](https://arxiv.org/abs/2203.02155?utm_source=chatgpt.com) | RLHF and instruction following                     |
| [DeepSeek-R1](https://arxiv.org/abs/2501.12948?utm_source=chatgpt.com)                                                         | Reinforcement learning and reasoning               |
| [Scaling LLM Test-Time Compute Optimally](https://arxiv.org/abs/2408.03314?utm_source=chatgpt.com)                             | Inference-time scaling                             |
| [Measuring AI Ability to Complete Long Tasks](https://arxiv.org/abs/2503.14499?utm_source=chatgpt.com)                         | METR time-horizon methodology                      |
| [ReAct: Synergizing Reasoning and Acting in Language Models](https://arxiv.org/abs/2210.03629?utm_source=chatgpt.com)          | Reasoning and tool execution                       |
| [SWE-bench](https://arxiv.org/abs/2310.06770?utm_source=chatgpt.com)                                                           | Software engineering evaluations                   |

## **12.3 Agent engineering and architecture**

| Resource                                                                                                                     | Focus                                           |
| ---------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------- |
| [Anthropic — Building Effective Agents](https://www.anthropic.com/research/building-effective-agents?utm_source=chatgpt.com) | Agent workflows and architectural patterns      |
| [OpenAI Cookbook](https://cookbook.openai.com/?utm_source=chatgpt.com)                                                       | Practical LLM engineering examples              |
| [OpenAI Agents SDK](https://openai.github.io/openai-agents-python/?utm_source=chatgpt.com)                                   | Agent orchestration, tools and tracing          |
| [LangGraph](https://github.com/langchain-ai/langgraph?utm_source=chatgpt.com)                                                | Stateful agent workflows                        |
| [Model Context Protocol](https://modelcontextprotocol.io/?utm_source=chatgpt.com)                                            | Standardized integration with tools and context |
| [Hugging Face Learn](https://huggingface.co/learn?utm_source=chatgpt.com)                                                    | Models, transformers and AI agents              |
| [Full Stack Deep Learning](https://fullstackdeeplearning.com/?utm_source=chatgpt.com)                                        | Production AI engineering                       |

## **12.4 Evaluation, observability and security**

| Resource                                                                                                          | Purpose                                      |
| ----------------------------------------------------------------------------------------------------------------- | -------------------------------------------- |
| [Promptfoo](https://www.promptfoo.dev/?utm_source=chatgpt.com)                                                    | Model comparison, evaluation and red teaming |
| [DeepEval](https://github.com/confident-ai/deepeval?utm_source=chatgpt.com)                                       | LLM evaluation framework                     |
| [Ragas](https://docs.ragas.io/?utm_source=chatgpt.com)                                                            | RAG evaluation                               |
| [Langfuse](https://langfuse.com/?utm_source=chatgpt.com)                                                          | LLM tracing and observability                |
| [Arize Phoenix](https://github.com/Arize-ai/phoenix?utm_source=chatgpt.com)                                       | AI observability and evaluation              |
| [OWASP GenAI Security Project](https://genai.owasp.org/?utm_source=chatgpt.com)                                   | LLM and agent security                       |
| [NIST AI Risk Management Framework](https://www.nist.gov/itl/ai-risk-management-framework?utm_source=chatgpt.com) | Enterprise AI governance                     |

# **13. Recommended four-week learning roadmap**

## **Learning progress**

## **0/20**

**Week 1 — LLM fundamentals and benchmarking**

Understand pre-training and post-training

Study Chinchilla scaling laws

Explore Artificial Analysis

Compare five candidate models

Create a model comparison scorecard

**Week 2 — Evaluation and cost optimization**

Build a golden evaluation dataset

Implement a multi-model benchmark runner

Measure accuracy, latency and cost

Construct a Pareto frontier

Implement model cascading

**Week 3 — Agentic AI and harness engineering**

Study METR time-horizon evaluations

Implement tool calling

Build a planner-executor workflow

Implement automated verification

Add retries, state and execution budgets

**Week 4 — Enterprise AI architecture**

Implement security and guardrails

Add observability and cost tracking

Implement human-in-the-loop approval

Conduct end-to-end evaluation

Prepare an architecture decision record

**Capstone project:** Design and implement a multi-model enterprise AI agent with model routing, automated evaluation, cost optimization, verification, observability and human oversight.

# **14. Knowledge assessment**

Use these questions for classroom training, interview preparation or self-assessment.

## **Masterclass quiz**

0 of 8 answered

**1. What is the primary purpose of public LLM benchmarks?**

Make final production model decisions

Shortlist and compare candidate models

Eliminate business-specific testing

**2. What does RLVR stand for?**

Reinforcement Learning with Verifiable Rewards

Recursive Learning with Variable Reasoning

Retrieval Learning with Verified Responses

**3. When is a model Pareto dominated?**

When it is not open source

When another model is cheaper and more accurate

When it has fewer parameters

**4. What does a METR 50% time horizon of 12 hours mean?**

The AI must execute for 12 hours

The AI always saves 12 hours

An estimated 50% success rate on tasks taking human experts about 12 hours

**5. What is the success probability of ten independent attempts with 50% success each?**

50%

95%

Approximately 99.9%

**6. What is an agent harness?**

Only the underlying LLM

The infrastructure enabling reasoning, tool execution and verification

A model training dataset

**7. Why are coding tasks especially suitable for agentic systems?**

They often have objectively verifiable outcomes

They never require human oversight

They have no execution costs

**8. Which metric is particularly useful for enterprise model selection?**

Number of model parameters alone

Leaderboard position alone

Cost per successful business task

Your score

# **0/8**

Reset quiz

# **15. Final revision notes — AI architect's cheat sheet**

| Concept                | Remember                                             |
| ---------------------- | ---------------------------------------------------- |
| Artificial Analysis    | Compare and shortlist models                         |
| Intelligence Index     | Composite indication of capability                   |
| Benchmark saturation   | Tests become too easy to differentiate models        |
| Chinchilla             | Balance model size and training data                 |
| RLVR                   | Learn from objectively verifiable rewards            |
| Inference-time scaling | Allocate more computation during execution           |
| Pareto frontier        | Identify optimal quality-cost trade-offs             |
| METR                   | Measure human-equivalent task difficulty             |
| Time horizon           | Task duration associated with a success probability  |
| Agent harness          | Infrastructure surrounding the model                 |
| Model cascading        | Use economical models before escalating              |
| Verification           | Determine whether the task was completed correctly   |
| Golden dataset         | Representative business evaluation cases             |
| LLMOps                 | Deploy, monitor and continuously evaluate AI systems |
| Business value         | The ultimate measure of architectural success        |

## **Key lessons to carry into real-world AI architecture**

1. The most intelligent model is not necessarily the most appropriate model.
2. Public benchmarks should guide experimentation, not replace it.
3. Optimize for business outcomes rather than token prices alone.
4. Agent harness engineering can be as important as model selection.
5. Verifiable tasks enable powerful automated feedback loops.
6. Enterprise AI systems must balance accuracy, reliability, cost, latency, security and governance.
7. Model selection is a continuous engineering process, not a one-time decision.

**Source and preparation note:** I have treated the transcript as the primary learning material and expanded it into an intermediate-to-advanced AI architecture training module. The architecture diagrams, invoice-processing case study, calculators, code, scorecard, exercises and learning roadmap are additional instructional material I developed. The transcript's September 2026 model rankings and future growth predictions have not been independently verified, and the further learning links have not been live-checked. Use the benchmarking platforms for current model rankings and prices.

**The central takeaway:** The future of AI engineering is not simply about choosing increasingly powerful LLMs. It is about architecting intelligent systems that reliably achieve measurable business outcomes at an acceptable cost.
