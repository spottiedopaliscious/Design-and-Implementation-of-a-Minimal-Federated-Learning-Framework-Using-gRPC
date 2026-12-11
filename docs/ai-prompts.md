# Generative AI prompts used during development

This curated log documents the Python monolith and the distributed prototype with a Python coordinator, a Java participant, a Python participant, and a Python CLI. The quoted prompts preserve the original wording. Some entries pair a design question with the follow-up that authorized the work. The workflow diagram uses the same prompt IDs. [Development workflow](diagrams/6-development-workflow.drawio)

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

**Result and use** · The analysis reviewed the assignment against the course material and organized the work into stages. The requirements for participant registration, job creation and start, local training, and aggregation guided the monolith design. [Project assignment](rpc_lectures/project_assignement.pdf) · [Monolithic design](architecture/monolith.md)

## P02 · Monolithic baseline and explicit creation

- **Stage** · 1–3, requirements through monolith implementation
- **Purpose** · Resolve two requirements by confirming a working monolith and an explicit job creation step.
- **Tool** · OpenAI Codex

**Prompt text**

> answers to clarify the ambiguities in step 1, we implement the monolith and we do not leave creation unspecified

**Result and use** · The Python monolith implements `create` and `start` as separate commands. Its one-round mean aggregation provides a reference case for the distributed demo. A unit test checks that creation and start remain separate. [Monolith run instructions](../README.md#run-the-monolith) · [Monolith tests](../monolith/test_monolith.py)

## P03 · Initial distributed architecture

- **Stage** · 4, distributed architecture
- **Purpose** · Set the initial process and language split using the team's architecture diagram.
- **Tool** · OpenAI Codex

**Prompt text**

> for the distributed implementation we'll use Java for the coordinator and python for the participants ans the CLI look at the distributed_arch.jpeg

**Result and use** · The first distributed design assigned job lifecycle and aggregation to a Java coordinator and kept the participants and management CLI in Python. The process split and the coordinator's responsibilities carried forward into the migration in P06. [Current distributed architecture](architecture/distributed.md)

## P04 · Configurable rounds and aggregation

- **Stage** · 5, Protocol Buffers and job semantics
- **Purpose** · Extend the distributed prototype with configurable round counts and the aggregation options shown in the team's diagram.
- **Tool** · OpenAI Codex

**Prompt text**

> include configurable rounds and the **Median, Min, and Max** strategies shown in the JPEG

**Result and use** · `TrainingConfig` carries the round count and strategy, and the coordinator applies Mean, Median, Min, or Max after receiving all selected participants' contributions. Each completed round provides the starting parameter for the next round. One round with Mean gives a case shared with the monolith. [Contract](../contracts/federated_learning.proto) · [Protocol semantics](protocol/federated-learning.md#multi-round-semantics)

## P05 · Containerization before integration

- **Stage** · 6–7, packaging and integration preparation
- **Purpose** · Provide a consistent environment for building and running the independent components.
- **Tool** · OpenAI Codex

**Prompt text**

> before heading step 7, for environement issues how would u suggest containarizing this whole project to assure it running on any computer

**Follow-up prompt**

> okay containarize before hitting stage 7

**Result and use** · The team adopted Docker Compose to build the components, generate gRPC bindings during image builds, and run independent coordinator and participant containers. The Compose workflow was carried forward to the migrated prototype and used in the distributed demo. [Compose configuration](../compose.yaml) · [Distributed run instructions](../README.md#run-the-distributed-version-wsl--docker-compose)

## P06 · Python coordinator and mixed-language workers

- **Stage** · 6, distributed implementation after the initial prototype
- **Purpose** · Move the coordinator to Python, run one Java and one Python participant, and keep the CLI in Python.
- **Tool** · OpenAI Codex

**Prompt text**

> i wanna change the language of the coordinator to python. and later my team mates will changes the participants languages one will be java and one in python the cli stays in python, before doing it what should we change ?

**Follow-up prompt**

> okay implement the full migration and explain what you did and how it works

**Result and use** · The coordinator moved to Python AsyncIO, participant A moved to Java, and participant B and the CLI stayed in Python. Both worker implementations use the same service contract. These roles form the final demo configuration. [Coordinator](../distributed/coordinator/coordinator.py) · [Java participant](../distributed/participants/java/src/main/java/org/example/federatedlearning/participant/ParticipantMain.java) · [Python participant](../distributed/participants/participant.py)

## P07 · Comments explaining the shared contract

- **Stage** · 6, implementation documentation and contract review
- **Purpose** · Explain the shared interface where the team reads and uses it.
- **Tool** · OpenAI Codex

**Prompt text**

> lets start start with the protofile i wanna understand what it does how it works and i want you to answer that through code comments int the proto fiel

**Result and use** · Comments in the contract identify the coordinator service, the CLI operations, the participant task stream, and the messages exchanged across processes. The contract is also the reference for mapping the monolith's main data structures to the wire messages. [Contract](../contracts/federated_learning.proto) · [Data correspondence](protocol/federated-learning.md#data-diagram)

## P08 · Distributed demo rehearsal

- **Stage** · 7, integration and demo preparation
- **Purpose** · Prepare a short explanation for each command in the live demo.
- **Tool** · OpenAI Codex

**Prompt text**

> now, lets say i will have to do the demo in front of my professor, and i have to explain to him the whole project by explaining what each line is really doing and how does it fit into the big pic of this project. write me a small consice paragraph for each command ill excecute to rehearse it before the live demo

**Result and use** · The rehearsal notes walk through container startup, registration, job creation and start, status, and logs. They connect the CLI output to the worker streams and coordinator aggregation. The recording shows the Java worker return 10, the Python worker return 30, and the coordinator report a global value of 20. [Run commands](../README.md#run-the-distributed-version-wsl--docker-compose)
