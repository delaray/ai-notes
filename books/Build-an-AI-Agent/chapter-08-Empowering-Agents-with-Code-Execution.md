
## Chapter 8: Empowering Agents with Code Execution

### This chapter covers

- Understanding the limitations of predefined tool approaches and the
  benefits  of code execution
- Connecting code-execution environments to agents
- Porting tools to sandboxes for efficient execution
- Providing complete workspaces with filesystems and the CLI
- Using agent skills for hierarchical tool management
  
  
### Giving Agents a Computer 

#### Limitations of the predefined-tool approach

LIMITED ACTION SPACE
INEFFICIENT TASK EXECUTION
TOOL PROLIFERATION AND CONTEXT COSTS

#### What code execution brings

CONTROL FLOW
DATA FLOW: STORING INTERMEDIATE RESULTS
TOOL COMPOSITION

#### The effectiveness of code-based actions

The CodeAct research published in 2024 posed an important question about how LLM agents express their actions:  
  
*“What difference would there be if we had the same LLM solve the same problem, but only varied how actions are expressed?”*  
  
The researchers had the models call tools in three formats:  
  
- JSON format—This approach, adopted by many commercial APIs, expresses actions as structured data.
- Text format—This approach, close to natural language, is easy for humans to read but difficult to parse.
- Code format (CodeAct)—This approach, which expresses actions as Python code, uses the full expressiveness of programming languages.


![CodeAct benchmarked with M3ToolEval](images/baafs-Chpt08-02-CodeAct-benchmarked-with-M3ToolEval--2024.png)


The **M3ToolEval** benchmark used in the study above, consists of 82 complex real-world tasks. It includes domains such as web browsing, financial analysis, travel planning, scientific computation, and information processing, with each task requiring combinations of
multiple tools.


### Connecting Code Environments

#### Why sandboxes are necessary

THE NEED FOR ISOLATION
A sandbox provides several layers of protection that reduce the risks of execut-
ing LLM-generated code:
- Security
- Resource management
- Recoverability

#### Introduction to E2B

SANDBOX OPTIONS
To use E2B, you must sign up for the service and get an API key. After signing up at
https://e2b.dev/sign-up, generate a new key from the API Key section of the dash-
board.

BASIC FLOW
The E2B flow is straightforward: create a sandbox, execute code, check results, and ter-
minate the sandbox. The following listing demonstrates this process.  

	from e2b_code_interpreter import Sandbox

	# Create sandbox
	sandbox = Sandbox.create()
	print(f"Sandbox ID: {sandbox.sandbox_id}")
	
	# Execute code
	code = """
	result = 2 + 3
	print(f"Calculation: 2 + 3 = {result}")
	result
	"""
	execution = sandbox.run_code(code)
	
	# Check results
	print("Output:", execution.logs.stdout)
	print("Return value:", execution.results[0].text)
	
	# Terminate sandbox
	sandbox.kill()
  
  
TIMEOUT AND ENVIRONMENT VARIABLE SETTINGS

    # 5-minute timeout, environment variable settings
	sandbox = Sandbox.create(
	timeout=300,
	envs={
	'TAVILY_API_KEY': os.getenv('TAVILY_API_KEY'),
	'MY_CONFIG': 'some_value',
	}
	)
	
	# Extend timeout if needed
	sandbox.set_timeout(600) # Extend to 10 minutes
	
STATE PERSISTENCE

ERROR HANDLING


#### Connecting the Sandbox to the Agent

We want developers to set code_execution="e2b" and have the agent create a sandbox, execute code, and clean up when it’s finished. This task requires three modifications:  

1. Extending ExecutionContext

2. Modifying the Agent class
   - Add a field to ExecutionContext to store the sandbox instance.
   - Add a parameter to the Agent constructor to accept code-execution options.
   - Implementing an execute_python tool
   - Autoregister an execute_python tool in _setup_tools method


3. Manage the sandbox lifecycle in the Agent.run() method

MAKING DESIGN DECISIONS

	
#### Testing the Code-execution Agent

	from scratch_agents import Agent, LlmClient
	
	agent = Agent(
		model=LlmClient(model="gpt-5"),
		tools=[], # No other tools
		instructions="You can execute Python code to solve problems.",
		code_execution="e2b"
		)
		
	result = await agent.run("What is the 100th Fibonacci number?", verbose=True)
	print(result.output)


### Porting Tools to Sandboxes

#### The need for tool portability

![Tool Calling vs. Code Execution](images/baafs-Chpt08-03-ToolCalling-vs-Code-Execution.png)


#### Extending FunctionTool

MODIFYING FUNCTIONTOOL
SOURCE CODE EXTRACTION METHOD

#### Implementing the Wikipedia revision tool

CHARACTERISTICS OF SANDBOX_EXECUTABLE TOOLS

#### Handling sandbox tools in the Agent

TOOL CLASSIFICATION LOGIC
REGISTERING TOOLS IN THE SANDBOX
INFORMING THE SYSTEM PROMPT ABOUT TOOLS

#### Practical testing

PROBLEM-SOLVING PROCESS
WHEN THIS APPROACH IS USEFUL


### Summary

- The predefined-tool approach has three limitations: the agent’s action space 
  is restricted to the developer-defined tool list; executing one tool per
  LLM call is inefficient; and as tools proliferate, prompt token costs
  increase while the LLM’s tool-selection accuracy decreases.

- Code execution provides three core capabilities: control flow through 
  conditionals and loops, data flow by storing intermediate results in
  variables, and tool composition by combining small functions to create
  new functionality.

- Sandboxes are isolated environments for executing LLM-generated code safely.
  They provide host-system security protection, resource management for CPU
  and memory, and recoverability when problems occur.

- Tool composition can be implemented by extracting the source code of
  user-defined tools and registering them in the sandbox. This approach 
  maximizes token efficiency in processing large amounts of data when you
  need only aggregation or summaries.

- A workspace is a complete working environment that combines code execution,
  a filesystem, and a CLI. Just as human developers write code, save files,
  and execute commands in the terminal, agents can work in the same environment.

- Agent skills is an approach that progressively discloses tool information.
  Only skill names and one-line descriptions are included in the prompt;
  actual use is learned when the LLM determines that a skill is required
  and reads the SKILL.md file.

- Agent tools can be divided into three layers: core tools, which are always
  included in the prompt (execute_python, bash_tool, and upload_file);
  installable tools, which have only summaries in the prompt and detailed
  definitions in the filesystem (agent skills); and generated tools, for which
  the LLM writes code on thespot as needed.

- The essence of the hierarchical tool structure is to offload tool definitions
  from the prompt to a workspace. From a context-engineering perspective,
  the workspace is a powerful method for removing tool information and
  tool-execution results that don’t require LLM judgment from the context.

---
