# Generative AI prompts used during development

This curated log records AI-assisted design and development, including earlier Python-monolith work and the evolution of the distributed prototype. The submission uses a Java monolith, a Python coordinator, Java and Python participants, and a Python CLI. The quoted excerpts preserve the original wording. Some entries pair a design question with a follow-up. The [workflow diagram](#development-workflow) uses the same prompt IDs.

## P01 · Assignment and repository analysis

- **Stage** · 0–1, academic and repository analysis, problem analysis
- **Purpose** · Translate the assignment into a development plan grounded in the course material.
- **Tool** · OpenAI Codex

**Prompt text** (excerpt)

> Before we begin the actual development workflow:
> 1. Inspect the complete repository structure.
> 2. Read the official project specification.
> 3. Thoroughly study all academic materials in rpc_lectures/, including diagrams, examples, definitions, and architectural illustrations.
> 4. Identify and organize the theoretical concepts taught by the professor.
> 5. Establish the relationship between these concepts and the project requirements.
> 6. Identify the prerequisite knowledge I need to acquire before beginning the project.
> 7. Propose a structured learning and development roadmap aligned with the professor's expectations.

**Result and use** · The analysis reviewed the assignment against the course material and organized the work into stages. The requirements for participant registration, job creation and start, local training, and aggregation guided the monolith design. [Current monolith design](../monolith/README.md#architecture)

## P02 · Monolithic baseline and explicit creation

- **Stage** · 1–3, requirements through monolith implementation
- **Purpose** · Resolve two requirements by confirming a working monolith and an explicit job creation step.
- **Tool** · OpenAI Codex

**Prompt text**

> answers to clarify the ambiguities in step 1, we implement the monolith and we do not leave creation unspecified

**Result and use** · The earlier Python baseline separated job creation and start. The current Java monolith follows that same lifecycle in its console and scripted demo. [Current monolith run instructions](../monolith/README.md) · [Java coordinator tests](../monolith/src/test/java/miniflower/monolith/CoordinatorTest.java)

## P03 · Initial distributed architecture

- **Stage** · 4, distributed architecture
- **Purpose** · Set the initial process and language split using the team's architecture diagram.
- **Tool** · OpenAI Codex

**Prompt text**

> for the distributed implementation we'll use Java for the coordinator and python for the participants ans the CLI look at the distributed_arch.jpeg

**Result and use** · The first distributed design assigned job lifecycle and aggregation to a Java coordinator and kept the participants and management CLI in Python. The process split and the coordinator's responsibilities carried forward into the migration in P06. [Current distributed architecture](../distributed/README.md)

## P04 · Configurable rounds and aggregation

- **Stage** · 5, Protocol Buffers and job semantics
- **Purpose** · Extend the distributed prototype with configurable round counts and the aggregation options shown in the team's diagram.
- **Tool** · OpenAI Codex

**Prompt text**

> include configurable rounds and the **Median, Min, and Max** strategies shown in the JPEG

**Result and use** · `TrainingConfig` carries the round count and strategy, and the coordinator applies Mean, Median, Min, or Max after receiving all selected participants' contributions. Each completed round provides the starting parameter for the next round. One round with Mean gives a case shared with the monolith. [Contract](../contracts/federated_learning.proto) · [Protocol semantics](../contracts/README.md#multi-round-semantics)

## P05 · Containerization before integration

- **Stage** · 6–7, packaging and integration preparation
- **Purpose** · Provide a consistent environment for building and running the independent components.
- **Tool** · OpenAI Codex

**Prompt text**

> before heading step 7, for environement issues how would u suggest containarizing this whole project to assure it running on any computer


**Result and use** · The team adopted Docker Compose to build the components, generate gRPC bindings during image builds, and run independent coordinator and participant containers. The Compose workflow was carried forward to the migrated prototype and used in the distributed demo. [Compose configuration](../compose.yaml) · [Distributed run instructions](../README.md#run-the-distributed-prototype)




