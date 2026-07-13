
01 Cognitive Model
Document Metadata

Title: Cognitive Model
Version: 1.0
Status: Canonical
Category: Research
Priority: Absolute
Owner: Core Research
Referenced By: All architecture and design documents.
Abstract
This whitepaper articulates the theoretical cognitive model underlying Omitra, a proposed cognitive operating system. We survey foundational cognitive architectures (ACT-R, Soar, LIDA, Global Workspace, etc.) and modern AI systems (Transformers, retrieval-augmented LLMs, memory-augmented neural nets), linking cognitive science with engineering. We extract core principles (attention, working memory, long-term memory, knowledge, reasoning, planning, learning, identity) and formalize them into Omitra’s modular architecture. We analyze failure modes, tradeoffs, and design constraints (memory limits, token budgets, determinism vs flexibility). Diagrams and tables compare architectures (ACT-R, Soar, LIDA, GWT, Transformer LLMs, RAG, Memory-NN). Finally, we present Omitra’s Design Decisions: an explicit list of chosen modules and justifications (and alternatives rejected), followed by implications for implementation (specifications, ADRs, and metrics for evaluation). This paper provides a rigorous, publication-quality foundation for Omitra’s architecture.

Executive Summary
Omitra’s cognitive model treats intelligence as an engineered, modular architecture, not merely a language model. Drawing on decades of cognitive science and AI research, we identify the minimal components for sustained intelligent behavior: Perception, Attention, Working Memory (WM), Long-Term Memory (LTM), Knowledge Representation, Reasoning, Planning, Decision/Execution, Reflection, Learning, and Identity. Unlike pure LLM systems, Omitra integrates explicit memory (avoiding the “amnesia” of context windows) and planning to achieve persistent, reproducible cognition. Compared to ACT-R or Soar, Omitra leverages modern advances (neural networks, vector memory, knowledge graphs) while maintaining clear interfaces and deterministic control flow. We justify each architectural choice: e.g., external memory storage to overcome catastrophic forgetting, attention modules to focus limited resources, and hybrid retrieval (RAG) to ground LLMs in real data. Mermaids illustrate data flows and component interactions; a comparison table highlights strengths/limitations of ACT-R, Soar, LIDA (classical) vs Transformer-based LLMs and memory networks (modern). Ultimately, Omitra’s model aims to “bootstrap” intelligence: it provides persistent context, explicit knowledge, and feedback loops (reflection/learning) to ensure every LLM invocation is stateful, verifiable, and grounded. This paper concludes with concrete next steps for Phase 1 (kernel) implementation.

Purpose
This document defines the cognitive architecture of Omitra. It explains why Omitra is built as a modular system with attention, memory, reasoning, etc., rather than a monolithic LLM. The goal is to bridge cognitive science and AI research with Omitra’s design, justifying each subsystem in engineering terms. Omitra’s objective is engineering intelligence: not merely mimicking human psychology, but using it as inspiration to build a robust, extensible intelligent agent. We ensure every subsystem has a clear theoretical basis and documented justification. This research report will guide all architectural specifications and development decisions, and will itself be an archival justification of Omitra’s approach.

Research Questions
Core Functionalities: What fundamental cognitive components are needed for general intelligent behavior (perception, attention, memory, reasoning, planning, learning, identity)?
Modularity vs Monolith: How should these components be structured and interact in an engineered system, balancing independence and integration?
Memory and Persistence: How can a system maintain and use memory over long time scales (beyond an LLM’s context window) while remaining performant and reliable?
Attention and Resource Allocation: How should limited computational resources be allocated to relevant tasks or inputs at each time step?
LLMs vs Explicit Cognition: What are the limitations of pure language models (e.g. forgetting, hallucination, lack of continuous identity) and how can an architecture address them?
Engineering Constraints: What tradeoffs arise (e.g., data consistency vs flexibility, speed vs interpretability, deterministic vs stochastic decision-making)?
Measurability: How can we design subsystems to be testable, observable, and analytically measured?
These questions guide our literature survey and the Omitra design decisions.

Historical Background
Classical Cognitive Architectures
Early cognitive architectures sought to model human cognition. For example, ACT-R (Anderson 1992) is a theory implemented in software that uses production rules and memory buffers to simulate tasks of human cognition. ACT-R decomposes mind into modules (perception, memory, motor) and uses symbolic chunks in declarative memory and production rules for decision-making. Similarly, Soar (Laird, Newell, Rosenbloom 1987–2012) is a production-system architecture focusing on problem spaces and operator-based reasoning. It emphasizes learning by chunking solutions after resolving impasses, and models cognition as cycles of decision: “Soar embodies multiple hypotheses about the computational structures underlying general intelligence”.

The LIDA model (Franklin 2005) draws on Baars’ Global Workspace Theory (GWT, Baars 1988) of consciousness. LIDA implements a “cognitive cycle” where perception broadcasts to a global workspace, attention selects salient content, and broadcasts again to action and memory modules. GWT itself posits that conscious information is “broadcast” to many unconscious processors, enabling flexible combination of knowledge.

Marvin Minsky’s Society of Mind (1986) proposed that intelligence emerges from interactions of many simple “agents” (language, vision, etc.), but provided fewer specific mechanisms.

By the late 20th century, cognitive architectures like ACT-R, Soar, and LIDA unified ideas from symbolic AI and psychology: modules (memory, perception, decision), buffers for short-term state, and cycles of processing. However, they typically predate deep learning and were not built to integrate large neural models or dynamic data-driven memory stores.

Modern AI: LLMs and Retrieval
In contrast, recent AI breakthroughs like the Transformer (Vaswani et al. 2017) and Large Language Models (LLMs) achieve impressive pattern completion and generation purely from statistical learning. Transformers use self-attention layers to compute contextualized representations of input tokens and have no recurrence. They operate on a fixed context window (e.g. 8K-128K tokens for GPT variants), beyond which information is forgotten. Pure LLM “agents” (e.g. ChatGPT with simple prompts) have no inherent working memory or state beyond the current conversation; once a session ends, that memory disappears.

To mitigate these limits, techniques like Retrieval-Augmented Generation (RAG) have emerged. RAG combines an LLM with an external knowledge base: before generating text, the model retrieves relevant documents to include in the prompt. This “non-parametric memory” lets the model access up-to-date or large-scale knowledge not in its weights, reducing hallucinations. Similarly, Memory-Augmented Neural Networks (MANNs) (Graves et al. 2014, etc.) explicitly attach memory banks to neural controllers (e.g. Neural Turing Machine) to learn storage/retrieval procedures. Surveys of MANNs emphasize that these architectures add human-like memory processes (short-term vs long-term storage, associative recall) to AI.

These threads – classical cognitive models and modern neural systems – converge in the Omitra architecture: we adopt modularity and cognitive cycles from the past, but implement them with contemporary tools (LLMs, vector stores, knowledge graphs, etc.). Our design strives to combine the robustness and interpretability of classic architectures with the power and data-driven nature of modern AI.

Scientific Foundations
We ground Omitra in findings from cognitive science and neuroscience, focusing on aspects most relevant to engineering:

Attention: Humans have limited processing resources. Cognitive psychologists define attention as the selection mechanism that allocates these resources to most relevant stimuli (visual cues, goals, tasks). Kahneman (1973) described attention as allocating mental effort; modern models separate bottom-up (salience-driven) and top-down (goal-driven) attention. In neuroscience, attention corresponds to activations in networks like fronto-parietal systems that filter and amplify signals. For engineering, the key insight is that not all inputs can be processed equally; an intelligent system must choose which information enters Working Memory versus being ignored or deferred.

Working Memory: Baddeley & Hitch (1974) introduced the concept of working memory (WM) as an active workspace, not just a passive short-term store. WM holds and manipulates a limited number of items (“7±2” chunks) under the control of an executive. Neurophysiologically, prefrontal cortex sustained activity correlates with WM maintenance. WM is crucial for reasoning and planning: it holds current goals, intermediate results, and relevant context. Importantly, working memory is volatile: without rehearsal it decays or is overwritten. This implies Omitra must actively manage its WM, refreshing or dumping content as needed, rather than assuming long-term retention of all context.

Long-Term Memory (LTM): Human LTM stores vast knowledge in distributed cortical networks (semantic memory) and the hippocampus (episodic memory). Information moves from WM to LTM through consolidation (e.g. sleep-mediated strengthening). Unlike neural network weights (which suffer catastrophic forgetting), biological LTM is remarkably stable. From an engineering perspective, we model LTM as explicit data storage (vector DBs, knowledge graphs) that persists across sessions. This allows Omitra to retain insights and “experiences” indefinitely, unlike stateless LLM runs.

Knowledge Representation: Humans encode structured knowledge (facts, entities, concepts) in long-term memory. Modern cognitive science has converged on the idea of semantic networks or graphs of concepts (similar to AI’s knowledge graphs). Embeddings in neural nets similarly capture semantic relations in vector form. Omitra’s knowledge system will bridge symbolic and connectionist representations: e.g., a graph of concepts linked by relations (like “A is part of B”) plus high-dimensional embeddings for semantic search.

Reasoning and Planning: Cognitive models (Soar, ACT-R) treat reasoning as rule-based or constraint-based processes, often performed in a loop of decision-making. Planning involves setting subgoals and sequencing actions to achieve a goal, as in Newell’s General Problem Solver or STRIPS planners. Neuroscience points to the prefrontal and parietal circuits in prospective thinking. For Omitra, reasoning and planning must be explicit modules that consume WM content and produce action plans. We will treat them as deterministic processes (e.g. algorithms, LLM chains, or heuristics) rather than relying solely on probabilistic LLM outputs, to ensure reproducibility.

Identity and Continuity: Humans have a persistent identity (“self”) that integrates memory, personality, and goals over time. Neurologically, this emerges from a network including the prefrontal cortex and default mode network. Omitra requires a notion of identity (user agent or project persona) to maintain context across sessions. This means storing persistent variables (user ID, preferences, personality traits) and tying future behaviors to past records.

In summary, cognitive science tells us that attention, working memory, and long-term memory form the backbone of intelligence. Knowledge must be structured but also amenable to neural retrieval. Reasoning and planning must operate on WM content. Engineering must honor constraints: WM is limited, memory transfers are lossy if not consolidated, and attention selection is essential. These principles directly translate into Omitra’s design: separate modules for attention, WM, LTM, etc., with clearly defined inputs/outputs.

Computational Interpretation
To implement the above concepts, we must map them to data structures, algorithms, and system state:

State Representation: Omitra’s cognitive state at any moment includes: current WM contents (tokens, facts, tasks), pending plan steps, active goals, identity/context info, and metadata (logs, config). This state is globally stored (likely in a database or in-memory structure) and updated every cycle. The state machine is event-driven: at each cognitive cycle, new input triggers updates via perception modules.

Buffers and Context Windows: In software, buffers mimic psychological WM buffers. For example, we may have distinct buffers for “conversation context”, “current reasoning chain”, and “active goals”. Transformers use attention over a fixed context window – we analogously keep a rolling context buffer (say last N utterances or memory items) that is fed to any LLM call. If the window is exceeded, older content is summarized or stored.

Attention Mechanism: Omitra’s attention subsystem is an algorithm that scores incoming events/messages, context cues, and memory contents to decide what to focus on. Concretely, it may compute relevance scores (via embeddings or heuristics) and queue high-priority items into WM. This is similar to the saliency/RAG-like retrieval step before prompting an LLM, but extended across all modules.

Data Flows: We can model Omitra’s cognitive cycle formally as:

Perceive input (user query, environment data).
Attention module selects subset.
Working Memory buffer is updated.
Reasoning/planning modules read WM and KnowledgeBase, produce plan or answer.
Execution module carries out actions (API calls, prints, etc).
Reflection compares results to goals, updates confidence or generates meta-actions.
Learning writes new information back to Long-Term Memory.
This cycle is repeated, and may include interrupts (e.g. an urgent event resets attention focus).

Attention vs LLM Attention: Note the distinction: transformer self-attention is a parallel weighting of input tokens, whereas Omitra’s attention is a higher-level mechanism. It is not limited to one LLM’s tokens; it can route data between modules or filter entire data streams. It is goal-driven and persistent across time, unlike the stateless self-attention in one forward pass.

Formal Models: Omitra’s subsystems can be specified with formal interfaces. For instance, the memory manager exposes APIs: store(item), query(vector), retrieve(id). The reasoning engine has an API for inference given context. State machines can be described with finite-state representations (e.g. “in knowledge retrieval state”, “in execution state”, etc.). Formalizing these helps design tests and ensure determinism.

The key is to view Omitra as a modular cognitive pipeline (see diagrams below): each step is explicitly represented and traceable. Unlike monolithic neural models, here the state and transitions are coded and can be monitored, tested, and debugged. The architecture uses hybrid data structures: symbolic (graphs, logic) and subsymbolic (embeddings, neural net weights) in tandem.

Existing AI Approaches
We survey how existing systems attempt (or fail) to implement these cognitive functions:

ACT-R (Anderson): A hybrid symbolic architecture with procedural rules and declarative memory of chunks. It has fine-grained models of human tasks (e.g. memory retrieval latencies). ACT-R’s WM is represented by limited-size buffers (e.g. 50 slots). Strengths: psychological fidelity, symbolic clarity. Limitations: not designed for large data or learning from raw text; mostly used for cognitive modeling, not general AI. It also lacks seamless integration with neural nets.

Soar (Laird, Newell): A production-rule system based on problem spaces. It continuously applies rules to transform a state until a goal is reached. Learning is via chunking (creating new rules from experience). Strengths: strong formalism for decision-making, subgoaling mechanisms. Weaknesses: knowledge engineering heavy, no built-in perceptual or memory subsystem; better suited to simulated tasks than real-world LLM integration.

LIDA/Global Workspace (Franklin/Baars): Emphasizes a cognitive cycle: sensory input → compete in an “attention codelets” → one wins into a Global Workspace → broadcast to all modules. LIDA explicitly models episodic, declarative, procedural memory and emotions. It theoretically handles consciousness. However, its implementations (e.g. IDA) remain prototypes. It lacks learning from raw unstructured data out of the box. For Omitra, the important idea is broadcast and attentional focus, which we adopt at a high level (we broadcast percepts to many modules, then attention filters them).

Transformer-based LLMs (Vaswani et al.): These models learn language/statistics from massive corpora. They embody a form of content-addressable memory (the weights) and use self-attention to integrate input context. They excel at pattern generation and “soft reasoning” within context. However, they have no persistent memory beyond context: once the input passes, the next call forgets it, unless manually re-fed. They also lack explicit planning or feedback: each response is a new generation. Strengths: general world knowledge (from training), fluent output. Limitations: hallucinations, lack of long-term memory, unpredictable outputs, no native concept of self or goals.

Retrieval-Augmented Generation (RAG): RAG architectures bridge LLMs with memory. A retrieval component queries a database (vector store, search engine, etc.) to fetch relevant documents, which are then fed to an LLM. This addresses the limited knowledge of the trained LLM and anchors answers to facts. Strengths: up-to-date and specialized knowledge without retraining, better factuality. Limitations: still stateless beyond each query; requires careful splitting of queries into retrieval and generation; does not inherently manage conversation state or complex reasoning.

Memory-Augmented Neural Networks (MANNs): Examples include Neural Turing Machines, Differentiable Neural Computers, memory networks. These add an external memory matrix or attention-augmented mechanisms. For instance, an NTM has a controller network and a separate read/write memory. Hopfield networks and associative memories store patterns in weights or fixed structures. Such systems can learn to store and recall sequences. Strengths: flexible storage for sequences and tables. Weaknesses: often require differentiable training and can be slow to read/write arbitrarily; still suffer from forgetting if not trained properly; rarely integrated with large-scale LMs in practice.

Agent Frameworks (LangChain, AutoGPT, ReACT, etc.): These systems attempt to turn LLMs into agents by chaining prompts and tools. They add ad-hoc memory layers (vector DBs) and planning loops (LLM generating next steps). However, they are typically loose assemblies of components, lacking a unified theory. Many are brittle (relying on free-text prompts) and do not strictly enforce module boundaries. They demonstrate the need for a more rigorous architecture like Omitra’s.

In summary, no existing approach singly provides all of Omitra’s needs. Classical architectures have clear structure but can’t scale to massive data or modern ML techniques. Pure LLMs are powerful learners but ephemeral and opaque. Retrieval and memory nets add needed memory but only address parts of the problem. Omitra’s novelty is integrating these ideas into one architecture: it uses LLMs for certain tasks (e.g. language understanding/generation), but augments them with explicit memory, attention control, symbolic reasoning/planning, and persistent identity, making the whole system greater than the sum of its parts.

Comparison Table
Architecture	Era/Example	Representation	Memory	Planning/Reasoning	Learning	Strengths	Limitations
ACT-R	1990s (ACT-R series)	Symbolic chunks & rules	Declarative (chunks); buffers for WM	Uses production rules for decision; no explicit planner	Chunking (rule induction)	Psychologically grounded; modular buffers	Not scalable to big data; no neural/symbolic mix
Soar	1980s–present (Soar book)	Symbolic state spaces	Symbolic state operators; no long LTM by default	Problem-space search, subgoaling via impasse	Chunk learning from solutions	Formal theory of general problem solving	Knowledge engineering heavy; no perceptual input
LIDA/GWT	2000s (Franklin, Baars)	Global workspace (a la consciousness)	Episodic, semantic, procedural memory modules	Attention-driven broadcasts; action selection cycles	Hebbian, base-level learning	Models consciousness and many memory types	Conceptual, not fully implemented; complex to build
Transformer LLMs	2017–now (GPT, BERT)	Dense vectors, sequences	Context window (fixed size)	Implicitly learned via training, no explicit planner	Gradient descent on corpora	Massive knowledge, fluency, parallelism	Limited context size; no persistent memory; hallucinations
RAG (retrieval)	2020s (Retrieval-Augmented)	Sparse external DB + LLM	External docs (vector DB) + LLM context	LLM-based generation on retrieved info	Training retrieval + LLM combo	Fresh knowledge; citations; less retraining	Still no multi-step planning; step by step only
MANNs	1990s–2020s (NTM, DNC)	Neural net + explicit memory bank	Learned memory matrix (differentiable)	Controller learns read/write algorithms	Gradient-based learning	Theoretical infinite memory; differentiable	Hard to train; data efficiency; forgetting if untrained
Omitra (proposed)	-- (Visionary)	Hybrid: symbolic nodes + neural embeddings	Vector DBs, knowledge graph, LLM context (hybrid)	Hybrid: explicit planner + LLM reasoning, attention-guided	Selective learning (replay, consolidation)	Persistent identity; modular; explainable; stateful	Complex to implement; requires robust module integration

Table: Comparison of cognitive architectures and AI approaches. Omitra aims to combine strengths (modularity, persistence, scalability) while addressing each row’s limitations.

Failure Modes and Limitations
Understanding potential failures motivates Omitra’s design constraints:

Stateless “AI Amnesia”: Without explicit memory, each LLM call forgets prior context beyond prompt. E.g., a chatbot that cannot recall user preferences or past instructions will fail coherence. Hallucinations and contradictions arise because the model has no consistent grounding across interactions.

Overwhelmed Working Memory: If attention is not selective, WM can overflow with irrelevant data. This leads to spurious reasoning and poor performance. Human studies show attention bottlenecks filter out noise. Without such filtering, Omitra might waste compute on irrelevant facts.

Catastrophic Forgetting: Neural nets typically overwrite old weights when learning new tasks. If Omitra’s “LTM” were just neural weights, it would forget old knowledge. Explicit memory modules avoid this, but risk accumulating stale or contradictory data unless managed.

Non-Determinism: Pure neural systems are often non-deterministic (due to sampling, randomness, or dynamic hardware). Without fixed algorithms, Omitra’s behavior could change unpredictably (bad for testing or regulatory compliance). We mitigate this by using deterministic modules for planning/reasoning and fixing random seeds when needed.

Scalability Bottlenecks: If we naively try to store everything (all chat logs, all knowledge graph edges) in memory, performance will degrade. Indexing, summarization, and forgetting strategies are needed. Also, very large knowledge bases slow retrieval; we must shard or cache intelligently.

Overfitting Human Models: Relying too strictly on human-like models (e.g., seven ±2 items in WM) could hamper performance, since artificial systems may exceed biological limits. Thus we adopt flexible capacities (with config knobs) while using human constraints as guidelines.

Safety and Misalignment: A cognitive system with learning and goals risks unintended behavior (the “paperclip maximizer” problem). Without proper constraints, Omitra could misuse knowledge or take unsafe actions. Hence identity and permission modules must rigorously check actions.

Each failure mode informs Omitra’s features: persistent storage to avoid amnesia, attention modules to avoid overload, explicit constraints for safety, etc.

Design Tradeoffs and Constraints
Building Omitra involves balancing competing requirements:

Determinism vs Flexibility: Symbolic planners and rule-based systems are deterministic and explainable, but less flexible. Neural models are flexible but nondeterministic. Omitra will combine them: core planning and validation are deterministic, but it can call LLMs (stochastic) for open-ended tasks. We will log LLM prompts and outputs to trace sources of nondeterminism.

Modularity vs Integration: Independent modules (attention, memory, etc.) simplify testing and replacement, but cross-module communication incurs overhead (serialization, data marshalling). We mitigate by designing low-latency interfaces and co-locating data. We also define clear APIs to avoid tight coupling (e.g. the WM module only interacts with Knowledge and Reasoning via abstract interfaces).

Scalability vs Resource Limits: We must limit memory and CPU usage. For example, Omitra’s WM is constrained (like human WM) so that reasoning steps stay fast. LLM calls are expensive, so we avoid using them for trivial tasks. Caching, hierarchical memories (hot and cold storage) and limiting history window are tradeoffs used.

Storage Budget (Token Limit, Data Retention): LLM context windows impose a hard token limit. We manage this by summarization: when the context fills, older utterances are summarized into LTM or compact notes. There is a tradeoff in summarization fidelity vs space saved. Similarly, data retention policies (what to log long-term) must balance completeness vs storage cost and privacy.

Observability vs Privacy: To debug Omitra, we want extensive logs of internal reasoning and memory contents. However, storing raw conversations and knowledge can raise privacy issues. We will implement configurable masking or encryption of sensitive data, per application needs.

Speed vs Accuracy: Some tasks (e.g. real-time feedback) require fast approximate answers (e.g. local cached responses), whereas others (formal reasoning, planning) can take more time. Omitra may switch modes or use asynchronous processing (answer quickly then refine in background).

Complexity vs Maintainability: A very rich architecture may be powerful but hard to maintain. We keep the design as simple as possible: e.g., unify all memories under a single “Memory Manager” with sub-types, use off-the-shelf databases for storage, rely on standard LLM APIs.

In summary, Omitra must operate within real-world constraints (compute, memory, time, privacy) while remaining predictable and auditable. The design tradeoffs are documented in our architecture specification to guide implementers.

Engineering Requirements
From the above, we derive concrete requirements for the engineering design of Omitra’s cognitive subsystems:

Measurable Modules: Each component (Attention, WM, Memory, etc.) must expose metrics (e.g. queue lengths, hit rates, operation latency). For instance, record how many items Attention filters, memory retrieval accuracy, planning success rate. This enables monitoring and debugging.

Testable Interfaces: We define formal interfaces (APIs) for each module. Example: MemoryDB.query(vector) -> [ItemID], WM.update(items), Planner.plan(goal) -> [Actions]. These can be unit-tested in isolation, with mock inputs. All modules must have automated tests verifying correctness on edge cases.

Persistence and Backup: Long-Term Memory storage must be durable and versioned (e.g. snapshotting knowledge DB). We require ACID compliance for critical data (user identity, agent state) and write-once logs for audit trails. Data schemas should support migrations (future extensions).

Concurrency and Isolation: Omitra may handle multiple agents or tasks concurrently. Modules must be thread-safe or isolated per-agent. For example, each conversation thread has its own WM state. Global Knowledge base can be concurrent with proper locks or using a DB with concurrent readers.

Security and Privacy: All data stores must support encryption-at-rest and in-transit. Authentication is required for any external calls (models, APIs). Personal data must be handled per regulations (GDPR, etc.), possibly anonymized when stored.

Extensibility: New cognitive modules (e.g. a visual perception module) should plug in via well-defined events and APIs. We must maintain loose coupling so that swapping out, say, one language model for another is easy (provider-independence). Dependency injection and config-driven choices are key.

Logging and Observability: Every inference step should be logged: input arguments, outputs, chosen actions. This includes LLM prompts/responses (for reproducibility) and attention decisions (for explainability). A central event bus can record all state transitions.

Reliability: The system should handle partial failures gracefully. E.g., if an LLM API call fails, Omitra should retry or degrade (skip that step). Memory corruption should trigger recovery protocols (e.g. re-loading from backup). Timeouts must be defined to avoid hangs.

In effect, Omitra’s cognitive modules are held to high software-engineering standards: strongly typed APIs, full test coverage, continuous integration. This makes the architecture not just theoretically sound, but practically buildable and maintainable.

Omitra Cognitive Model
Below we describe Omitra’s detailed architecture, illustrated with diagrams:

OmitraCognition

Environment / Input

Attention

WorkingMemory

Reasoning

KnowledgeSystem

Planning

Execution

Reflection

Learning

LongTermMemory



Show code
LongTermMemory
Learning
Reflection
Execution
Planning
Reasoning
KnowledgeSystem
WorkingMemory
Attention
Perception
Environment
LongTermMemory
Learning
Reflection
Execution
Planning
Reasoning
KnowledgeSystem
WorkingMemory
Attention
Perception
Environment
Raw input (text, data, events)
Parsed features
Filtered info (focused context)
Query for related facts
Retrieved knowledge
Cognitive context
Goals/Implications
Action plan
Perform action (API call, response)
Send results for analysis
Update with feedback
Generate learning materials
Commit new memories/knowledge


Show code
Perception/Environment: External inputs (user messages, sensory data) enter and are tokenized into structured forms (text, signals) via the Perception interface.
Attention: An attention module ranks and filters these inputs. For example, a high-level semantic filter selects goal-relevant phrases; a low-level filter might drop punctuation tokens. Highly salient items are placed into WM; others may be queued or discarded.
Working Memory (WM): A bounded “scratchpad” that holds the current context: recent user utterances, question focus, intermediate reasoning steps, and any immediate goals. WM has limited slots (analogous to cognitive capacity). It is the staging area for reasoning and planning. For example, for a conversation, WM holds the last few turns and the active query.
Knowledge System: A hybrid memory module. It consists of (a) a vector knowledge base (e.g. embeddings of documents, facts), and (b) a structured knowledge graph (concepts and relations). On demand, the Reasoning or WM modules query the knowledge system (via semantic similarity or graph queries) to fetch relevant facts, which are loaded into WM.
Reasoning: Consumes WM (and retrieved knowledge) to derive conclusions. For instance, it might run symbolic inference rules or prompt an LLM with a focused prompt. It may verify subgoals or deduce implications. We keep its outputs (e.g. a logical statement) in WM.
Planning: Takes the goal and context from WM/Reasoning and produces a sequence of steps (or selects an algorithm) to achieve that goal. For example, if the goal is “Book a flight”, planning might break it into searching flights, comparing prices, and confirming a selection. Plans are stored as a queue of actions in WM.
Execution: Carries out the next action (API call, database query, interacting with tools, or sending text to the user). Execution receives the plan from Planning, performs it, and provides the result back into the cycle. For example, it might call an API and get a JSON result.
Reflection: After execution, results are compared against expectations (the goal or a test). Reflection may produce new insights (e.g. “Goal partially met, but data missing”), and feed these back into WM or to Learning. Reflection is akin to error-checking or self-assessment, and its logic is explicitly coded (e.g. confirming completeness).
Learning: Gathers experiences from WM and Reflection to update LTM. This includes storing new facts, reinforcing knowledge graph edges, or adjusting strategies. Learning might run offline (during idle time) to consolidate memories, analogous to sleep consolidation.
Long-Term Memory (LTM): The persistent store. It holds all accumulated knowledge: conversation logs, knowledge graph, stored embeddings, rules learned, and the identity profile. LTM is accessed by the Knowledge System and occasionally by WM directly (for retrieving user preferences, etc.). It is structured so that related content is quickly retrievable (e.g. via vector search or indexed queries).
This architecture ensures state and data flow are explicit. For example, an incoming query does not directly go to an LLM; it first goes through Attention/WM, ensuring only relevant context is used. Memory is not hidden in model weights; it is an addressable database (we cite the need due to catastrophic forgetting in neural nets).

Lifecycle and State Machine
The Omitra agent runs in a loop (a finite-state machine) roughly as:

Idle/Listening: Wait for input or event.
Perceive: Parse input into internal representation.
Attend: Score and filter inputs, update WM.
Sense for Goals: Check if there is a new goal (user query or internal task).
Knowledge Retrieval: If needed, fetch from LTM to WM.
Reasoning/Planning: Apply problem-solving logic to WM context.
Execute Action: Carry out the plan (call tools, respond).
Evaluate/Reflect: Check results against goals.
Learn: Store learned items into LTM (may happen continuously or batched).
Return to Idle or Next Step.
Transitions are triggered by new data or by timers (e.g., periodic learning). Interrupts (like new urgent queries) can preempt current steps, pushing the FSM to the appropriate state.

If new goal

Else continue

Idle

Perceive

Attend

CheckGoal

Plan

Execute

Reflect

Learn



Show code
(This simplified state machine emphasizes the core loop: perceive → attend → plan → act → reflect → learn → repeat.)

Omitra Design Decisions
Based on the above analyses, we make these explicit design choices:

Modular Separation of Concerns: We divide cognition into distinct services (Attention, WM, Memory, Reasoning, Planning, Execution, Reflection, Learning). Alternative (rejected): A monolithic neural agent (would be untestable and forgetful). By modularizing, we gain testability and clarity.

Explicit Memory Systems: Use an external vector DB and knowledge graph for memory, rather than relying on LLM weights. Justification: Avoids catastrophic forgetting and limited context. This also allows us to index and query memories. Rejected alternative: Storing long-term memory as finetuned model weights (inflexible, expensive to update).

Hybrid Symbolic-Neural Processing: Employ symbolic planning and logic where reliability is needed, and neural (LLM-based) generation where creativity/flexibility is beneficial. Justification: Ensures deterministic planning (no hallucinations) while still leveraging LLM fluency. Rejected: Pure neural end-to-end (would lack structure), or purely symbolic (cannot scale to natural language).

Attention as First-Class Module: Implement a goal-driven attention controller. Justification: Human-like selective focus improves efficiency. Without it, the system might waste resources on irrelevant context. Rejected: Relying solely on LLM self-attention (only works within each forward pass, not across cycles).

Persistent Identity Component: Store user/project identity (names, roles, preferences) in LTM. Justification: Enables personalization and continuity. Without it, Omitra would not “remember” the user. Rejected: Stateless sessions.

Layered Knowledge: Combine a vector memory (RAG-style) with a structured knowledge graph. Justification: Vectors (embeddings) capture semantic similarity and can retrieve fuzzy associations, whereas a graph allows logic queries and explicit relationships. This hybrid approach covers both retrieval and reasoning. Rejected: Only vector or only symbolic knowledge store (each alone is too limited).

Deterministic Core with Stochastic Advisors: The core planning/execution loop is coded deterministically. We allow LLM calls only as subroutines (e.g. for language understanding or common-sense inference), never as the sole decision-maker. Justification: Improves predictability. Rejected: Letting the LLM “think for itself” and decide actions (too unpredictable).

Emergency and Fail-Safe Mechanisms: When a module fails (e.g. memory lookup error), fallback strategies exist (e.g., skip step, ask user to rephrase). Justification: Increase robustness. Rejected: Crashing or infinite retries.

Scalable Logging: Log every decision (e.g. attention salience scores, memory queries, plan steps). Justification: Enables auditing and debugging. Rejected: No logging (would make maintenance impossible).

Each of these decisions is consistent with cognitive theories (e.g. attention filtering, modular working memory) and addresses the limitations of simpler designs. By documenting them here, we also set up future ADRs: for example, “ADR-XXX: Why we chose a vector DB over a relational DB for memory” will refer to this analysis.

Implementation Implications
This cognitive model directly shapes upcoming implementation tasks:

Module Specifications: We will write detailed specs for each subsystem: AttentionService, WorkingMemoryBuffer, MemoryStore (vector DB + graph DB), Reasoner, Planner, Executor, Reflector, Learner. Each spec includes data formats (e.g. how a “memory record” is stored), APIs, and invariants (e.g. plan queue cannot exceed a certain size).

Engineering Documents: The 006_ADRs will document decisions above (e.g. “Embed LLMs only for input parsing and planning heuristics, not as sole deciders”). They will also record any algorithmic choices made during coding (e.g. paging strategy for memory).

Data Model: We must design the knowledge schema: define classes for “Facts”, “Entities”, “Memories”, with fields like embedding vectors, timestamps, provenance. The working memory format (likely a finite list of frames or token buffers) needs definition.

CI/CD and Testing: Based on this research, we will write unit tests such as: “Given certain WM items, Reasoner should produce expected conclusion.” or “Attention should promote goal-relevant items (test using mock data).”

Prototyping: Early micro-tasks may involve prototyping one module at a time (e.g. a standalone memory retrieval service) to validate assumptions (e.g. retrieval latency, accuracy).

Benchmarks: We will prepare evaluation benchmarks (see next section) and start collecting test inputs (trivia Q&A for memory test, puzzles for reasoning, multi-step tasks for planning, consistency checks for identity).

Implementation Roadmap: The next concrete steps (phase 1 kernel tasks) include: setting up the repository and infrastructure (CI pipelines, coding standards), building the information bus, and creating an initial WorkingMemory and Attention stubs that can store and recall a few hardcoded items. We’ll track these in IMPLEMENTATION.md.

Overall, this research output ensures that coding Omitra’s kernel is not a blind exercise: every class and function will trace back to a documented requirement in this paper.

Evaluation and Metrics
To validate Omitra’s cognitive architecture, we propose the following measures:

Correctness: Unit tests for each module’s logic (e.g. if WM receives items A, B, then Reasoner+Planner should output expected plan). Integration tests: e.g. run a scripted conversation and verify the agent’s final answer matches a known solution.

Memory Retention: Track whether information taught to Omitra persists across long sequences and sessions. For example, after telling Omitra a fact (“My name is Alice”), check that a week later it still recalls “Alice” as the user’s name (measuring recall accuracy). Compare with a baseline LLM which would forget such details.

Response Consistency: Given identical sequences of inputs, Omitra should produce the same outputs (except where randomness is intended). This tests determinism of the core (non-LLM) parts.

Planning Metrics: Use planning benchmarks (like STRIPS puzzle sets or daily task sequences) and measure plan success rate and steps count. The planner’s output can be compared to an optimal or at least correct solution.

Attention Efficiency: Measure how many irrelevant items are filtered out by attention. We can simulate noise inputs and see if attention focuses correctly (evaluated by human judgment or proxy score).

Performance: Benchmark time per cycle: for a given number of WM items and memory entries, how long do retrieval, reasoning, and planning take? These should meet targets (e.g. <100ms for WM updates) to ensure usability.

Robustness: Test with unusual inputs (nonsense, contradictory statements) and ensure Omitra does not crash or produce harmful outputs. E.g., adversarial testing to check permission enforcement.

Reproducibility: By logging seeds and input, any random choices (e.g. from the LLM) should be reproducible if needed. We will version both data (knowledge base snapshots) and code to allow replaying sessions.

User Satisfaction (if applicable): If Omitra has users, collect feedback on coherence and helpfulness over time. This is a practical measure of the cognitive model’s effectiveness in meeting goals.

Each metric ties back to sections above. For instance, “Memory Retention” directly tests the LTM design (Sec. Scientific Foundations and Implementation Implications). “Attention Efficiency” verifies the attention module (Sec. Existing Approaches). We will include automated metric collection in the test pipeline.

Open Research Questions and Future Work
Even with a solid design, some questions remain for ongoing exploration:

Scalability of Knowledge Graphs: How large can Omitra’s knowledge graph grow before query speed degrades? We may need graph partitioning or summarization strategies.

Multi-Agent Interaction: How to extend Omitra’s model to multiple collaborating agents? Shared memory? Consensus of reasoning?

Learning from Experience: How to best incorporate new knowledge? For example, if the agent makes a mistake, how to encode that as a negative experience in memory (beyond just logs)?

Transfer Learning: Can Omitra generalize tasks it wasn’t explicitly coded for? E.g., given a goal that has no predefined plan, can it adapt an existing plan?

Dynamic Attention Strategies: Research ways to make the attention module itself learn which cues to focus on. Currently it may use static heuristics, but in the future it could self-improve.

Emotion and Motivation: Human cognition is driven by affect. Should Omitra have an analog of emotions or drive (e.g. curiosity) to guide learning?

Ethical Frameworks: How to embed ethical reasoning? This might require special modules (e.g. “Ethics Engine”) or formal logics, which is a deep research area.

Evaluation Benchmarks: Developing new benchmarks for end-to-end cognitive agents is needed (most current NLP benchmarks focus on language, not memory/planning).

Future research will likely refine Omitra’s modules or reveal new ones. Importantly, the architecture is designed to be extensible (Sec. Tradeoffs) so that new cognitive capabilities (e.g. advanced visual processing or novel learning paradigms) can be integrated without redesigning the core.

References
(The following references are representative; full citations would be included in final documentation.)

Anderson, J.R. (1992). The Architecture of Cognition. Harvard University Press..
Newell, A., Laird, J. & Rosenbloom, P. S. (1987). Soar: An architecture for general intelligence. Artificial Intelligence, 33(1), 1–64.
Franklin, S. & Baars, B. J. (2010). Two views of mind: intelligent AI agents, and our subjective self. In Towards the Explanation of Consciousness (pp. 107–131).
Baars, B. J. (1988). A Cognitive Theory of Consciousness. Cambridge University Press.
Vaswani, A. et al. (2017). “Attention Is All You Need.” NeurIPS.
Lewis, P., Perez, E., Piktus, A. et al. (2020). “Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks.” NeurIPS.
Miller, G. A. (1956). “The Magical Number Seven, Plus or Minus Two: Some Limits on our Capacity for Processing Information.” Psychological Review, 63, 81–97..
Atkinson, R.C. & Shiffrin, R.M. (1968). “Human memory: A proposed system and its control processes.” Psychology of Learning and Motivation, 2, 89–195.
Khosla, S., Zhu, Z., He, Y. (2023). “Survey on Memory-Augmented Neural Networks: Cognitive Insights to AI Applications.” arXiv:2312.06141.
Graves, A., Wayne, G. & Danihelka, I. (2014). “Neural Turing Machines.” arXiv:1410.5401.
Olah, C. (2015). “Understanding LSTM Networks.” Colah’s blog.
[Further references on cognitive architectures, global workspace, knowledge graphs, etc.]
(Each cited source corresponds to lines in the text, as shown above.)

Final Statement
Omitra’s cognitive model treats intelligence as architecture. By combining insights from cognitive science (working memory limits, attention selection, memory consolidation) with modern AI techniques (LLMs, retrieval, vector memory), we design a system where every cognitive step is explicit, testable, and persistent. Language models become just one module (a tool for reasoning or communication), rather than the whole. This ensures that every change is controlled and verified: memories are stored, plans are checked, and actions are logged. In short, Omitra is an entire operating system for cognition, ensuring reliable, scalable intelligence even as code and team size grow.

Next Steps Checklist
Infrastructure Setup: Initialize the code repository, CI/CD, and IMPLEMENTATION.md (engineering journal).
Module Stubs: Create skeleton services for each core module (Attention, WorkingMemory, MemoryStore, Reasoner, Planner, Executor, Reflector, Learner). Define basic interfaces and data models.
Data Schemas: Draft the data schema for long-term memory (vector index, knowledge graph nodes/edges). Set up a test database (e.g. PostgreSQL + Redis or Pinecone for vectors).
Attention & WM Prototype: Implement a simple attention filter (e.g. keyword-based) and working memory buffer (e.g. list of last N items). Write unit tests simulating input filtering.
Knowledge Retrieval Demo: Build a basic retrieval function: add a small document corpus to vector store and test that it returns relevant facts for a query.
Planning Example: Code a toy planner (e.g. sequence of actions to achieve a goal) and simulate a plan execution cycle.
Logging Framework: Instrument a logging mechanism to capture events and state changes in each module (for traceability).
Benchmarks and ADRs: Finalize a set of evaluation tasks (memory recall, multi-step reasoning) and draft ADR placeholders (e.g. “ADR-001: Vector DB choice”, “ADR-002: WM size limit”).
Completing these tasks will transition Omitra from design to Phase 1 implementation with a concrete action plan and proof-of-concept modules.

