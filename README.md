# 🦙 Amazon Ergo 1.0 — Agentic Engineering Lab

<p align="center">   <strong>Experiment. Understand. Build.</strong><br/>   Exploring agentic software engineering patterns with Python and Google Colab. </p>

<p align="center">   <img src="https://img.shields.io/badge/Python-3.10%2B-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python"/>   <img src="https://img.shields.io/badge/Google-Colab-F9AB00?style=for-the-badge&logo=googlecolab&logoColor=white" alt="Google Colab"/>   <img src="https://img.shields.io/badge/AI-Agentic%20Engineering-40CFC3?style=for-the-badge" alt="Agentic Engineering"/>   <img src="https://img.shields.io/badge/AWS-Amazon%20Bedrock-FF9900?style=for-the-badge&logo=amazonaws&logoColor=white" alt="AWS Bedrock"/>   <img src="https://img.shields.io/badge/Status-Educational%20Lab-2EA44F?style=for-the-badge" alt="Educational Lab"/>   <img src="https://img.shields.io/badge/License-MIT-blue?style=for-the-badge" alt="MIT License"/> </p>

<p align="center">   <a href="https://github.com/Orliluq/amazon_ergo_1_0_lab">     <img src="https://img.shields.io/badge/GitHub-Repository-181717?style=flat&logo=github" alt="GitHub Repository"/>   </a>   <a href="https://colab.research.google.com/">     <img src="https://img.shields.io/badge/Open%20in-Google%20Colab-F9AB00?style=flat&logo=googlecolab&logoColor=white" alt="Google Colab"/>   </a> </p>

---

## 🌌 About the project

**Amazon Ergo 1.0 — Agentic Engineering Lab** is a hands-on educational project designed to explore the engineering patterns behind AI-powered software agents.

The goal is to move beyond the theoretical explanation of agentic systems and experiment with the components that make them work:

- 🧠 Planning and action selection.
- 🛠️ Tool calling and tool execution.
- 📂 File inspection and modification.
- 🔄 State management and execution loops.
- 🧪 Automated testing and verification.
- 🔐 Tool permissions and execution boundaries.
- 💰 Token consumption and task-level cost estimation.
- 🏗️ The transition from deterministic orchestration to model-driven planning.

The project uses **Python and Google Colab** to build reproducible experiments that can run without requiring a GPU, an AWS account, or remote model inference.

> **Important:** This repository is an educational simulation of agentic engineering patterns. It is not an implementation of Amazon Ergo 1.0, does not run Ergo inference, and does not measure Ergo's reasoning capabilities or performance.

The experiments provide a practical foundation for understanding how an application could integrate a real model such as Amazon Ergo when authorized model access and infrastructure are available.

---

## 🎯 What are we trying to understand?

A traditional software function generally follows a predefined execution path.

An agentic system introduces another layer: it can use a model to interpret a goal, select actions, interact with tools, observe results, and decide what to do next.

A simplified agentic workflow looks like this:

```mermaid
flowchart TD
    A["🎯 User Task"] --> B["🧠 Planner"]
    B --> C["🛠️ Select Tool"]
    C --> D["🔐 Validate Permissions"]
    D --> E["⚙️ Execute Action"]
    E --> F["👀 Observe Result"]
    F --> G{"✅ Task Completed?"}
    G -->|No| B
    G -->|Yes| H["📋 Final Verification"]
    H --> I["🏁 Result"]
```

This repository focuses on understanding that architecture through small, controlled experiments.

### The central idea

**A model is only one component of an agentic application.**

The surrounding engineering is equally important:

- The execution environment.
- The tools exposed to the model.
- The validation layer.
- The state and observation mechanisms.
- The verification strategy.
- The security boundaries.
- The cost and performance monitoring.

That is the engineering we want to explore. 🦙

---

## 🧪 Labs included

### 🛠️ LAB 01 — Simulating a Software Engineering Agent

<details> <summary><strong>🔎 Explore the experiment</strong></summary>

#### Objective

Build a small deterministic agent workflow that receives a programming task, inspects a source file, executes tests, applies a correction, and verifies the result.

#### Scenario

We start with a Python function that calculates discounts:

```python
def apply_discount(price: float, percent: float) -> float:
    return price - price * percent
```

The implementation contains an intentional bug: the percentage is not converted from a whole number to a decimal fraction.

For example, applying a 20% discount to 100 should return 80, but the initial implementation produces an incorrect result.

We also introduce unit tests to validate:

- A 20% discount.
- A 10% discount.
- A zero-percent discount.
- An invalid percentage greater than 100.

#### Architecture

The experiment creates a temporary workspace and exposes a limited collection of tools.

| Component              | Responsibility                        |
| ---------------------- | ------------------------------------- |
| `WORKSPACE`            | Temporary project directory           |
| `read_file()`          | Reads a source file                   |
| `write_file()`         | Updates a source file                 |
| `run_tests()`          | Executes unit tests                   |
| `TOOLS`                | Registry of permitted tools           |
| `state`                | Stores execution observations         |
| `choose_next_action()` | Selects the next deterministic action |

#### Execution flow

```mermaid
sequenceDiagram
    participant P as Planner
    participant T as Tool Registry
    participant F as File System
    participant U as Unit Tests

    P->>T: read_file(discount.py)
    T->>F: Read source code
    F-->>P: Initial implementation

    P->>T: run_tests()
    T->>U: Execute tests
    U-->>P: FAIL - Initial bug

    P->>T: write_file(discount.py)
    T->>F: Apply corrected implementation

    P->>T: run_tests()
    T->>U: Execute tests again
    U-->>P: PASS - All tests successful
```

#### What does this demonstrate?

The experiment illustrates a basic agentic execution loop:

1. Receive a task.
2. Inspect the environment.
3. Select an available tool.
4. Execute an action.
5. Observe the result.
6. Update the execution state.
7. Verify completion.

**A critical distinction:** the planner in this lab is deterministic. Its actions are explicitly defined in Python. No LLM generates the plan, interprets the task, or autonomously discovers the correction.

The code modification and test execution are real operations inside the temporary workspace, but the decision-making process is simulated.

</details>

### 💰 LAB 02 — Estimating the Cost of an Agentic Task

<details>
<summary><strong>🔎 Explore the experiment</strong></summary>

#### Objective

Understand why evaluating an agentic model requires considering the total cost of a task rather than looking only at the price of an individual inference.

A single task may involve multiple model interactions:

- Understanding the request.
- Planning an action.
- Calling a tool.
- Interpreting the tool response.
- Revising the plan.
- Verifying the final result.

The experiment implements a Python cost estimator that considers:

- Input tokens.
- Output tokens.
- Cached input tokens.
- Configurable pricing profiles.

#### Illustrative pricing configuration

```python
PRICES = {
    "global": {
        "input": 1.00,
        "output": 3.00,
        "cached": 0.03
    },
    "us": {
        "input": 1.10,
        "output": 3.30,
        "cached": 0.033
    }
}
```

These values are configurable reference assumptions for the exercise. They should not be interpreted as a current official price quotation for Amazon Ergo 1.0.

#### Simulated task

| Call | Input tokens | Output tokens | Cached input |
| ---- | -----------: | ------------: | -----------: |
| 1    |       30,000 |         4,000 |            0 |
| 2    |       30,000 |         4,000 |       25,000 |
| 3    |       20,000 |         6,000 |       10,000 |

The estimator separates regular input consumption from cached input consumption and adds the output cost for every interaction.

With the illustrative `global` profile above:

| Component | Estimated cost |
| --------- | -------------: |
| Call 1    |       $0.04200 |
| Call 2    |       $0.01275 |
| Call 3    |       $0.02830 |
| **Total** |   **$0.08305** |

#### What does this demonstrate?

A task with multiple interactions has a combined cost that may differ significantly from the cost of a single inference.

Caching can reduce the cost of repeated input context, but it does not eliminate the cost of output generation or other infrastructure.

The estimator can be extended to include:

- Number of retries.
- Additional model calls.
- Tool execution costs.
- Context caching operations.
- Execution time.
- Regional pricing.
- Task completion rate.
- Cost per successfully completed task.

**The important metric is not simply the price per token. It is the cost of successfully completing the task.**

</details>

---

## 🧱 Architecture and technical components

The experiments are intentionally small, but they introduce several architectural concepts used in more advanced agentic applications.

| Concept          | Implementation in this lab  | Why it matters                   |
| ---------------- | --------------------------- | -------------------------------- |
| Workspace        | Python temporary directory  | Isolates the experiment's files  |
| Tool registry    | Python dictionary           | Defines available capabilities   |
| Tool execution   | Python functions            | Connects decisions to actions    |
| State management | Python dictionary           | Preserves execution observations |
| Planner          | Deterministic Python policy | Selects the next action          |
| Feedback loop    | Tool results                | Provides observations            |
| Verification     | `unittest`                  | Checks the final result          |
| Cost estimation  | Python functions            | Estimates multi-call consumption |

### 🔄 The agent execution cycle

```mermaid
flowchart LR
    A["🎯 Goal"] --> B["🧠 Plan"]
    B --> C["🛠️ Tool Selection"]
    C --> D["🔐 Validation"]
    D --> E["⚙️ Action"]
    E --> F["👀 Observation"]
    F --> G["📊 State Update"]
    G --> H{"Done?"}
    H -->|No| B
    H -->|Yes| I["🧪 Verification"]
```

### 🔐 Security considerations

Even a small agentic workflow needs boundaries.

This project introduces basic controls such as:

- An explicit registry of allowed tools.
- Workspace-relative file operations.
- Path validation.
- Limited execution time for tests.
- Controlled tool arguments.

These mechanisms are educational examples, not production-grade sandboxing.

A production implementation should additionally consider:

- Process and container isolation.
- Least-privilege permissions.
- Resource and execution limits.
- Strict input and output validation.
- Audit logging.
- Secret management.
- Human approval for sensitive actions.
- Protection against prompt injection and malicious tool outputs.

---

## 🧠 From deterministic planning to a real model

One of the most important architectural decisions in this project is keeping the planner separate from the tool execution layer.

Today, the planner is implemented with explicit Python rules.

In a real model-driven application, the planner could be replaced with an LLM capable of interpreting the task and selecting tools dynamically.

The architecture would evolve as follows:

```mermaid
flowchart TD
    A["🎯 User Task"] --> B["🧠 Real Model<br/>Amazon Ergo"]
    B --> C["📦 Structured Tool Request"]
    C --> D["🔐 Application Validation"]
    D --> E["🛠️ Tool Execution"]
    E --> F["📨 Tool Observation"]
    F --> B
    B --> G["🏁 Final Response"]
```

### What would change?

| Current experiment        | Real model integration         |
| ------------------------- | ------------------------------ |
| Hard-coded planning rules | Model-generated decisions      |
| Predefined tool sequence  | Dynamic tool selection         |
| Deterministic responses   | Model-generated responses      |
| Local Python execution    | Controlled application runtime |
| Simulated decision-making | Actual model inference         |

### What should remain under application control?

Even when a model makes decisions, the application should retain responsibility for:

- Validating tool names and arguments.
- Enforcing permissions.
- Controlling execution.
- Handling errors and timeouts.
- Recording observations.
- Verifying results.
- Managing sensitive operations.

The model can propose an action. The application must decide whether that action is valid and authorized.

### Future integration path

When authorized access to Amazon Ergo and the required inference infrastructure is available, the deterministic planner can be replaced with a real model integration.

That would require implementing the appropriate model invocation or tool-calling interface, handling structured requests and responses, and validating the resulting behavior.

This repository does not currently perform that integration.

---

## ⚙️ Technology stack

<p align="center">
  <img src="https://skillicons.dev/icons?i=python,github" alt="Technology stack"/>
</p>

| Technology           | Usage                                     |
| -------------------- | ----------------------------------------- |
| Python               | Core implementation and experiments       |
| Google Colab         | Interactive notebook environment          |
| `pathlib`            | Workspace and file management             |
| `tempfile`           | Temporary execution workspace             |
| `subprocess`         | Running unit tests                        |
| `unittest`           | Automated verification                    |
| `textwrap`           | Managing multiline source code            |
| Mermaid              | Architecture and workflow diagrams        |
| AWS / Amazon Bedrock | Context for future real-model integration |

### Dependencies

The core experiments use Python standard-library modules.

No external Python packages are required for the basic deterministic labs.

---

## 🚀 Getting started

You can explore the repository directly or run the notebook in Google Colab.

### Option 1 — Google Colab

1. Open [Google Colab](https://colab.research.google.com/).

2. Select **File → Open notebook**.

3. Choose the **GitHub** tab.

4. Enter the repository URL:

   `https://github.com/Orliluq/amazon_ergo_1_0_lab`

5. Select the notebook available in the repository.

6. Execute the cells using **Runtime → Run all**.

The experiments run in the Colab Python runtime.

### Option 2 — Run locally

Clone the repository:

```bash
git clone https://github.com/Orliluq/amazon_ergo_1_0_lab.git
```

Move into the project directory:

```bash
cd amazon_ergo_1_0_lab
```

If the repository includes a notebook, install Jupyter:

```bash
python -m pip install notebook
```

Launch the notebook interface:

```bash
jupyter notebook
```

Open the project's `.ipynb` file and execute the cells.

> 💡 The notebook uses a temporary workspace for LAB 01. Files created during that experiment are not intended to be permanent project artifacts.

---

## 📊 What you will learn

After completing the experiments, you should be able to explain:

- [x] What a tool registry does.
- [x] How an execution loop works.
- [x] Why agents need state and observations.
- [x] How a task can involve multiple tool calls.
- [x] Why testing and verification matter.
- [x] Why model decisions must be separated from tool execution.
- [x] Why deterministic simulations are not equivalent to model inference.
- [x] How input, output, and cached tokens influence estimated cost.
- [x] Why security controls belong in the application layer.
- [x] What would need to change to integrate a real model.

---

## ⚠️ Scope, limitations and responsible use

This project is an educational laboratory.

It is important to distinguish what is actually implemented from what is discussed as a future integration.

| Capability                               | Current status    |
| ---------------------------------------- | ----------------- |
| Python-based agent workflow simulation   | ✅ Implemented     |
| Local file inspection                    | ✅ Implemented     |
| Local file modification                  | ✅ Implemented     |
| Unit test execution                      | ✅ Implemented     |
| Deterministic action selection           | ✅ Implemented     |
| Token cost estimation                    | ✅ Implemented     |
| Real Amazon Ergo inference               | ❌ Not implemented |
| Real model-driven tool calling           | ❌ Not implemented |
| Ergo benchmark or performance evaluation | ❌ Not implemented |
| Production sandboxing                    | ❌ Not implemented |

The cost estimator uses configurable illustrative values. Always verify current official model and service pricing before using any estimate for architectural or financial decisions.

The repository should not be used as a production agent runtime without additional security, reliability, and operational engineering.

---

## 🔭 Roadmap

The project can evolve as we move from conceptual experiments toward more realistic agentic systems.

- [x] Build a deterministic software engineering agent simulation.
- [x] Implement a controlled tool registry.
- [x] Demonstrate file modification and test verification.
- [x] Create a multi-call cost estimator.
- [x] Document the architecture and execution flow.
- [ ] Expand the evaluation scenarios.
- [ ] Add configurable retry and failure strategies.
- [ ] Improve observability and execution tracing.
- [ ] Integrate a real model when authorized infrastructure becomes available.
- [ ] Compare deterministic and model-driven planning.
- [ ] Evaluate task success, latency, token consumption, and cost.

---

## 📚 References and further exploration

- [Amazon Web Services](https://aws.amazon.com/)
- [Amazon Bedrock](https://aws.amazon.com/bedrock/)
- [Amazon Bedrock Pricing](https://aws.amazon.com/bedrock/pricing/)
- [Google Colab](https://colab.research.google.com/)
- [Python Documentation](https://docs.python.org/3/)
- [Python `unittest`](https://docs.python.org/3/library/unittest.html)
- [GitHub Repository](https://github.com/Orliluq/amazon_ergo_1_0_lab)

---

## 🦙 About the author

<p align="center">
  <strong>Built with curiosity, code and a little bit of alpaca energy. 🦙</strong>
</p>

Hi! I'm **Orli Dum** 👋🏻

I'm a Full Stack Developer, Tech Content Creator, Systems Engineering student, and technology community builder.

I enjoy exploring the intersection of:

- ☁️ Cloud Computing
- 🤖 Artificial Intelligence and Machine Learning
- 💻 Software Engineering
- 🧠 Agentic AI
- 🛠️ Developer Tools
- 🌎 Technology Communities and Knowledge Sharing

I believe technology becomes more meaningful when we experiment, document what we learn, and share knowledge with others.

**Code with heart — Create with soul.**

🌐 **Connect with me:**

- 💼 [LinkedIn](https://www.linkedin.com/in/orlibetdungonzalez/)
- 🐙 [GitHub](https://github.com/Orliluq)
- 🌍 [Portfolio](https://orlidun.vercel.app)
- ✍️ [Substack](https://orlidun.substack.com)
- 🦙 [Dev.to](https://dev.to/orli)

<p align="center">
  <strong>Construimos. Aprendemos. Compartimos.</strong><br/>
  <strong>#PorUnMillónDeAmigos 💛</strong>
</p>

---

## 📄 License

This project is distributed under the **MIT License**.

You are free to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the software, subject to the conditions of the license.

See the [`LICENSE`](LICENSE) file for the complete license text.

---

<p align="center">
  Made with 💛, Python and curiosity by <strong>Orli Dum</strong> 🦙
</p>

<p align="center">
  <em>Learn. Experiment. Build. Share.</em>
</p>
