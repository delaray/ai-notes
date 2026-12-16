
## Chapter 9: Orchestrating Multi-agent Systems

### This chapter covers

- Using three collaboration patterns: Workflow, Agent as Tool, and Transfer
- Implementing composable workflows with Sequential, Parallel, and Loop
- Wrapping agents as tools with context isolation
- Transferring control between agents using a dynamically created transfer tool
- Connecting agents across networks with the A2A protocol

### Why multi-agent?

Each agent focuses on a single role. System prompts become short and clear, and each
agent receives only the tools it needs. 

![Multi-Agent system Example](images/baafs-Chpt09-01-Multi-Agent-Techniocal-Blog.png)

The Researcher focuses on searching, the Coder on writing code, the Writer on drafting content, and the Reviewer on evaluation. Consider these benefits of multi-agent systems:  
  
- **Separation of roles**: Because each agent focuses on one role, system prompts
  become short and clear. The LLM can concentrate on its assigned task without
  confusion.

- **Specialization**: You can configure optimized prompts and tools for each domain.
  The search specialist gets search tools and strategies; the coding specialist gets
  code-execution tools and guidelines.

- **Reusability**: After you build a specialist agent, you can use it across multiple sys-
  tems. A Researcher agent can be reused not just for blog writing but also for
  report generation, question-answering systems, and more.

- **Scalability**: When you need a new role, just add a new agent. You can extend the
  system without modifying existing agents.
  
  
### Three collaboration patterns

When designing a multi-agent system, there are two key questions:  
  
- Who decides the next agent?
- Is the context shared?
  
THREE COLLABORATION PATTERNS
  
- **Workflow** pattern
- **Agent as Tool** pattern
- **Transfer** pattern
  
Use Workflow for predictable pipelines, Agent as Tool when you need a coordinator who delegates, and Transfer when you want to route the user to the right expert.  

![Collaboration Pattern Comparison](images/baafs-Chpt09-02-Collaboration-Pattern-Comparison.png)

WORKFLOW  

In the Workflow pattern, the developer defines the execution flow in code.  
How to handle context is also the developer’s choice  

    # Workflow pattern: Developer defines the order
	workflow = run_sequential(agents=[
		researcher, # 1. Research
		coder,   	# 2. Write code
		writer, 	# 3. Write content
		reviewer	# 4. Review
		])

AGENT AS TOOL  

The Agent as Tool pattern wraps other agents and calls them like tools. The main agent
maintains overall control while calling specialist agents when needed.  

    # Agent as Tool pattern: Wrap agents as tools
	assistant = Agent(
		instructions="Answer user questions",
		tools=[
			AgentTool(researcher),	# Call when research is needed
			AgentTool(calculator),	# Call when calculation is needed
			]
		)

TRANSFER  
  
The Transfer pattern lets the LLM choose which agent to execute next.  
To implement this pattern, you register sub_agents with an agent.  

    # Transfer pattern: LLM selects the next agent
	router = Agent(
		name="router",
		instructions="Analyze the request and route to the appropriate expert",
		sub_agents=[code_expert, math_expert, writing_expert]
	)
	
Internally, sub_agents are converted to a transfer tool called **transfer_to_agent**. When
the LLM calls this tool, the system switches execution to that agent.  
  
The key difference from Agent as Tool is control. In Agent as Tool, the main agent
“calls” a specialist and receives results to decide the next action. In Transfer, control is
“handed over” to the specialist, which handles the task to completion.  
  
COMBINING PATTERNS
The three patterns are not mutually exclusive. Real systems often combine multiple patterns.  

### Agent workflow: Defining order in code

Three workflow patterns:

- **SequentialWorkflow**
- **ParallelWorkflow**
- **Loop­Workflow**

#### SequentialWorkflow

![Sequential Workflow](images/baafs-Chpt09-03-Sequential-Workflow.png)
  
#### ParallelWorkflow

![Sequential Workflow](images/baafs-Chpt09-04-Parallel-Workflow.png)
  
#### Loop: Iterative execution 

![Sequential Workflow](images/baafs-Chpt09-05-Loop-Workflow.png)
  

#### Composing workflows

All three workflow patterns (SequentialWorkflow, ParallelWorkflow, and Loop­Workflow)
inherit from Agent.
  
  
### Agent as Tool: Calling agents as tools

#### Making agents into tools

![Orchestrator Agent](images/baafs-Chpt09-06-Orchestrator-Agent.png)

In this structure, the tool list the LLM sees looks like this:

	{
	"tools": [
	  {"name": "web_search", "description": "Search the web", ...},
	  {"name": "calculator", "description": "Calculate expressions", ...},
	  {"name": "researcher", "description": "Research a topic", ...},
	  {"name": "coder", "description": "Write and execute code", ...}
	  ]
	}

#### Implementing AgentTool 

#### Context isolation 

Context accumulation in Sequential workflow:

![Context accumulation](images/baafs-Chpt09-07-Context-Accumulation-Sequential-Workflow.png)
  

Context isolation in AQgent as Tool:

![Context isolation](images/baafs-Chpt09-08-Context-Isolation-Agent-as-Tool.png)
  
  
This isolation has several advantages:  

- Abstraction
- Context efficiency
- Independence

#### Practical example: Researcher and coder collaboration


### Agent Transfer Pattern 

#### Differences between Agent as Tool and Transfer

There are three key differences between the two approaches:  

- Location of control
- Method of context sharing
- Conversation continuity

![Context Handling Comparison](images/baafs-Chpt09-09-Context-Handling-Comparison.png)


#### Transfer is also a Tool 

How can we implement the Transfer pattern? The core idea is simple: make the agent transfer into a tool. When the agent decides that a different specialist is needed, it calls the **transfer_to_agent** tool.  

The advantage of this approach is that it uses the existing tool system as is. Instead of creat-
ing a new mechanism, you simply add one tool called transfer_to_agent. From the LLM’s perspective, it’s no different from any other tool. To make the Transfer pattern work, we implement four main things one by one:  

- **Agent tree composition**: Define which agent can transfer to which agent.
- **Transfer tool creation**: Dynamically create the transfer_to_agent tool.
- **Transfer detection and execution**: Hand over control when the tool is called.
- **Context preservation**: Ensure that the previous conversation continues after the transfer.

![Transfer Pattern Flow](images/baafs-Chpt09-10-Transfer-Pattern-Flow.png)
  
  
#### Agent Tree

Before diving into implementation details, here’s how the entire transfer process works
end to end:  

1. A router agent receives the user’s request.

2. It examines its registered sub-agents and calls the transfer_to_agent tool to select the most appropriate specialist.

3. Control is handed over to that specialist, who inherits the full conversation context.

4. The specialist handles the task to completion and stores the result. If the specialist can’t handle a follow-up request, the request can be transferred back to the router or to a sibling agent. The agent tree defines which transfers are allowed.
  

COMPOSING THE AGENT TREE  
  
Next, we need to define relationships between agents. To determine which agent can transfer to which agent, agents must be connected in a tree structure.  

First, we extend ExecutionContext to track transfer state. We add two fields:  

- **transfer_to** stores the name of the target agent. When the transfer_to_agent tool is
  called, the target name is set in this field, and the run() method detects this to
  perform the actual transfer.
  
- **transfer_tools** caches the transfer tool for each agent. Since each agent has different
  transfer targets, we store the transfer tool for each agent using the agent name as the key.

We add three things to the Agent class:

- **sub_agents** is a list of sub-agents managed by this agent.
- **parent** is the agent that manages this agent, automatically assigned when sub_agents is set.
- **description** is a string describing what this agent does, which other agents reference
  when deciding whether to transfer.
  
In the agent tree, each agent is identified by its name.  

DETERMINING TRANSFER TARGETS  
Once the agent tree is composed, we can determine which agents each agent can trans-
fer to. The **_get_transfer_targets** method returns the list of targets the current agent
can transfer to. There are three types of transfer targets:  

- **Child agents**: A parent agent can delegate work to its sub-agents.

- **Parent agent**: A sub-agent can return to the parent when work is complete or cannot be handled.

- **Sibling agents**: Agents with the same parent can transfer directly to each other.
  However, sibling transfer is disabled if disallow_transfer_to_peers is True.
  
		def _get_transfer_targets(self) -> List["Agent"]:
		"""List of targets the current agent can transfer to."""
			targets = []
			
			# 1. Children
			targets.extend(self.sub_agents)
			
			# 2. Parent and siblings
			if self.parent:
				targets.append(self.parent)
				
			# 3. Siblings (optional)
			if not self.disallow_transfer_to_peers:
				for sibling in self.parent.sub_agents:
					if sibling.name != self.name:
						targets.append(sibling)
						
		    return targets
  
  
The strength of the Transfer pattern is that you can create various multi-agent structures simply by changing the sub_agents configuration and the scope of selectable target agents (e.g., disallow_transfer_to_peers setting).  
  
**Supervisory patterns** where one router manages multiple specialists, **hierarchical patterns** where agents delegate step by step, and **network patterns** where agents can call each other are all possible.  
  
![Agent Tree Structures](images/baafs-Chpt09-11-Agent-Tree-Structures.png)
  
  
We also need a method to find an agent by name. When the transfer tool receives an agent name, it needs to find the actual agent object. The _find_agent method handles this. The search must cover the entire tree.  

	def _find_agent(self, name: str) -> Optional["Agent"]:
	"""Search by name in the agent tree."""
    # Find root
	root = self
	while root.parent:
		root = root.parent
  
  
#### Implementing the transfer tool

The create_transfer_tool function receives a list of transferable agents and creates the transfer_to_agent tool. There are three key aspects of this function:

- It includes the list of transferable agents and each agent’s role in the tool description. This helps the LLM decide which agent to transfer to.
- It adds an enum constraint to the agent_name parameter. This forces the LLM to select only valid agent names.
- It doesn’t perform the actual transfer; it only sets the target in context .transfer_to. The actual transfer is handled in the run() method.

#### Implementing agent transfer

REGISTERING THE TRANSFER TOOL
INCLUDING THE TRANSFER TOOL IN THE LLM REQUEST
EXECUTING THE TRANSFER TOOL
DETECTING AND EXECUTING TRANSFER


### A2A: Collaborating across networks

Different situations arise in practice:

- You want to use an agent that another team already operates.
- Security requirements mandate running certain agents on separate servers.
- You need to connect with the agent services provided by partner companies.
- Agents are developed in different languages or frameworks.

**A2A** is an open protocol introduced by Google that defines how agents built with different frameworks and languages can discover each other.  

For detailed specifications and advanced features, refer to the official A2A documentation:  
  
https://a2a-protocol.org/latest/
  
  
#### The core of A2A: Agent card and task request/response

A2A follows an HTTP-based client-server model. A2A communication centers on two things:

- **agent card** (agent information)
- **task request** and **task response**

![A2A Client-Server Model](images/baafs-Chpt09-12-A2A-Client-Server-Model.png)
  
  
AGENT CARD: THE AGENT’S BUSINESS CARD  
An agent card is a JSON document where an agent introduces itself. The server provides this at
the /.well-known/agent.json path. Clients use this information to understand “what kind of agent
this is” and “where to send requests”:  

	from a2a.types import AgentCard, AgentCapabilities
	
	agent_card = AgentCard(
		name="math_expert",
		description="Specializes in mathematical calculations and equation solving",
		# Address to receive requests
		url="http://localhost:9999/",
		version="1.0.0",
		capabilities=AgentCapabilities(streaming=True),
		)
		
TASK REQUEST AND RESPONSE  
Clients send task requests to the url from the agent card, and servers execute the agent
and return results. A2A standardizes the format of these requests and responses. Ulti-
mately, A2A is HTTP  
  
  

#### Server: Exposing an agent to the network 

To make our agent callable from other systems, we need to expose it as an A2A server.
There are only two things to implement:  

1. Provide agent card—Return agent information at /.well-known/agent.json.
2. Process task requests—Receive requests, run the agent, and return responses.

#### Agentexecutor: The Core Task Request Handler

#### Client: Calling Remote Agents

REMOTEAGENT: USING REMOTE AGENTS LIKE LOCAL ONES
INTEGRATING WITH EXISTING PATTERNS


### Summary
- Single agents face limitations as responsibilities grow. Longer system prompts and more tools make it harder for the LLM to focus on what’s relevant, leading to confusion and incorrect tool selection.

- Multi-agent systems address this by assigning each agent a specialized role with focused prompts and dedicated tools. Benefits include separation of concerns, specialization, reusability, and scalability.

- Three collaboration patterns exist, distinguished by two criteria: who decides the next agent (developer or LLM) and whether context is shared or isolated.

- The Workflow pattern has the developer define execution order in code. By making workflows inherit from Agent, you can compose Sequential, Parallel, and Loop patterns freely. Sequential passes context from one agent to the next, Parallel runs agents concurrently, merges results, and Loop repeats until a stop condition is met.

- The Agent as Tool pattern wraps agents with the BaseTool interface using Agent-Tool. The orchestrator calls specialists like functions, receiving only final results while intermediate processes remain hidden. This provides abstraction and context efficiency through isolation.

- The Transfer pattern lets the LLM decide which agent should handle a request by calling a transfer_to_agent tool. Unlike Agent as Tool, control is fully handed over, and context is shared, so the transferred agent continues the conversation directly.

- The agent tree structure defines transfer relationships through sub_agents and parent references. Each agent can transfer to children, parent, and optionally siblings, with name uniqueness enforced across the tree.

- A2A (Agent-to-Agent) protocol enables agents to collaborate across network boundaries. Servers expose agents through agent cards and process task requests, while clients use RemoteAgent to call remote agents with the same interface as local ones.

- These patterns are not mutually exclusive. Real systems often combine Workflow for overall structure, Agent as Tool for specialist consultation, and Transfer for domain-based routing, with A2A enabling cross-system integration.

