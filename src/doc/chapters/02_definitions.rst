
.. _chapter-definitions:

Definitions
===========

.. _sec-defined-elsewhere:

Terms defined elsewhere
-----------------------

This contribution uses the following terms defined elsewhere:

.. _term-ai-agent:

AI agent (also: agentic AI, agent) [b-X.dpidm-aAI]
""""""""""""""""""""""""""""""""""""""""""""""""""

An Agentic AI or AI Agent or Agent is an autonomous software entity that interprets goals,
formulates intent, and executes actions—often by invoking external tools, APIs, or other
agents—to achieve outcomes on behalf of users. Its behavior is driven by model-based
reasoning, typically relying on Large Language Models (LLMs) or other Foundation Models
(FMs) to analyze context, generate plans, and adapt its actions dynamically
[b-X.dpidm-aAI]. Crucially, because of this model-based reasoning, AI agents are
inherently non-deterministic. Unlike traditional static software clients, they
autonomously select execution paths and invoke tools that may not be fully anticipated by
the user at the time of the request. Furthermore, these entities increasingly operate
within Multi-Agent Systems (MAS), where an initial agent may autonomously spawn or
delegate sub-tasks to a swarm of downstream agents, acting as a composite and highly
dynamic execution chain.

.. _term-task:

task [b-A2A]
""""""""""""

A Task is the unit of work that an Agent Client asks an Agent Server to carry out on
behalf of its Principal. A Task is stateful, has a stable identifier (in A2A, the
task_id) and a lifecycle that the Agent Server tracks as task state, for example
submitted, working, authentication required, and completed or failed [b-A2A]. A task may
be long-running: the Agent Server may work asynchronously, stream partial results, or
pause and resume after the Agent Client has gone offline. The task, rather than any
single connection or request, is therefore the unit to which the Agent Server’s identity
requirements and the Agent Client’s proofs are bound.

.. _term-context:

context [b-A2A]
"""""""""""""""

A Context is a set of multiple related tasks and message objects, logically grouped to
provide continuity across a series of interactions [b-A2A]. A Context is anchored by a
context ID. This creates a hierarchical layer: one context may comprise several tasks,
each task can span multiple request-response exchanges that need not occur in a single
connection or session.

.. _sec-defined-here:

Terms defined in this contribution
----------------------------------

This contribution defines the following terms. The diagram below illustrates the primary
stakeholders and components that participate in the ecosystem of an AI Agent.

:todo:`Figure 1 - The AI Agent Ecosystem: the image (fig-1-ai-agent-ecosystem.png) is
published with contribution FG-TIDA-WG0-060 on the FG-TIDA Datatracker and still has to be
added to src/doc/images/ and referenced here with a figure directive.`

.. _term-action:

action
""""""

An Action is a predefined operation that an Agent uses to interact with external systems.
Agents may connect to structured or unstructured data sources, or interact with API
servers to perform transactional operations (e.g., through open banking APIs). In
multi-agent settings, an Agent may delegate parts of a Job to another Agent, which can in
turn delegate further—forming chains of collaboration, e.g., through Agent-to-Agent (A2A)
protocols.

.. _term-agent-client:

agent client
""""""""""""

An Agent Client is the agent that initiates an interaction by sending a request to
another agent to have a task carried out on its behalf. In the identity handshake defined
by this paper, the Agent Client acts as the Holder Agent: it holds an identity
credential, and when challenged it constructs and presents a verifiable proof of that
identity before its request is fulfilled.

NOTE – Within a single interaction, agents take on two complementary roles. A single
agent may act as a client in one interaction and as a server in another; in a multi-hop
MAS, an intermediate agent is typically the server for an upstream caller and the client
toward a downstream agent.

.. _term-agent-instance:

agent instance
""""""""""""""

The Agent Instance is the running instantiation of the agent.

.. _term-agent-server:

agent server
""""""""""""

An Agent Server is the agent that receives and fulfills requests from an Agent Client. In
the identity handshake, the Agent Server acts as the Verifier Agent: it declares its
identity requirements, issues an identity challenge to the Agent Client, and validates
the returned proof before performing any task.

.. _term-attester:

attester
""""""""

To be defined.

.. _term-controller:

controller (also: owner)
""""""""""""""""""""""""

To be defined.

.. _term-creator:

creator
"""""""

The Creator of an Agent is the individual, organization or third party agent that
designs and authors the original agent codebase.

The Creator advertises the Purpose of the Agent which is defined as the specialization of
the agent.

The Creator also makes design decisions about the agent’s integrations: Can the User
choose which LLM to use, or is it predefined? Which Actions, or tools, are accessible for
the Agent? What type of memory is assigned to the Agent? Etc.

The Creator may develop an Agent entirely from scratch or derive it by forking an
existing codebase. In either case, the resulting code is stored in a persistent
Repository that contains the Agent’s code, configuration, SBOM, and associated metadata.
Often, but not always, the Creator relies on a framework that facilitates the assembly
and delivery of the new agent. Some noteworthy examples include LangChain, CrewAI, Dify,
n8n, Gumloop, ElizaOS, and Neuro® AI Multi-Agent Accelerator, and more frameworks are
likely on the horizon.

.. _term-deployer:

deployer
""""""""

The Deployer is the entity, usually a platform operator, responsible for instantiating an
agent from its repository representation into a running system.

.. _term-holder-agent:

holder agent
""""""""""""

See agent client (:numref:`Clause %s <term-agent-client>`).

.. _term-intent:

intent
""""""

Following receipt of the Job, the Agent Instance relies on a Large Language Model (LLM)
and/or other Foundation Model (FM) to iteratively derive a plan of actions, or an intent,
for completing the Job. Actions may include the usage of external systems or tools (see
below). The Agent may also draw on memory. Short-term memory can be used to provide
additional context to a particular Job, e.g., cache prompt input or store previous
interactions. Long-term memory can be used to learn User preferences, and optimize the
plan of actions across multiple Jobs, e.g., ingest data via RAG.

The Job, Intent and Purpose must remain aligned. For example, if an Agent’s Purpose is to
provide personalized financial advice, then a suitable Job might be: “Based on my current
and projected income, propose a financial plan and negotiate a mortgage with my bank so I
can purchase this property.” The Intent might be: “Retrieve current income data from the
user profile, analyze affordability based on market rates, compare mortgage offers from
approved lenders, generate a repayment schedule, and prepare the negotiation messages
needed to engage with the bank’s API.”.

.. _term-job:

job
"""

See user (:numref:`Clause %s <term-user>`).

.. _term-long-term-memory:

long-term memory
""""""""""""""""

See intent (:numref:`Clause %s <term-intent>`).

.. _term-principal:

principal
"""""""""

A Principal is the party on whose behalf an agent acts: it delegates a task to the agent
and receives its outcome. A Principal is either a human user or another agent; in a
multi-hop MAS, the Principal of a downstream agent is typically the upstream agent that
delegated the sub-task to it. The Principal is distinct from the Subject who is the Legal
or Natural Person accountable for an agent, although in simple deployments the two may
coincide.

.. _term-purpose:

purpose
"""""""

See creator (:numref:`Clause %s <term-creator>`).

.. _term-repository:

repository
""""""""""

See creator (:numref:`Clause %s <term-creator>`).

.. _term-short-term-memory:

short-term memory
"""""""""""""""""

See intent (:numref:`Clause %s <term-intent>`).

.. _term-subject:

subject
"""""""

See principal (:numref:`Clause %s <term-principal>`).

.. _term-user:

user
""""

The User, either a single User or multiple Users in case of a multi-tenant Agent
Instance, instructs the Agent with a defined Job; a task or objective to be fulfilled.

.. _term-verifier-agent:

verifier agent
""""""""""""""

See agent server (:numref:`Clause %s <term-agent-server>`).
