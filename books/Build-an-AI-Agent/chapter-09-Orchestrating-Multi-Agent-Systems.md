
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

