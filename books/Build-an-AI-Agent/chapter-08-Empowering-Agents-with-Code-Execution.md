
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


### Workspace: Using filesystems and the CLI

#### The Workspace Concept

	Workspace = Code Execution + File System + CLI 

If a user requests “Find all log files containing the word ‘error’ in this folder,” the
agent can generate and execute code like the following.

	error_files = []
	
	for log_file in glob.glob("**/*.log", recursive=True):
		with open(log_file, 'r') as f:
			if 'error' in f.read().lower():
				error_files.append(log_file)
				
	print(f"Found {len(error_files)} files containing 'error': {error_files}")

You could use the CLI to do the same thing more simply:

	grep -r -l "error" --include="*.log" .
	
#### Implementing workspace tools

![Workspace Tools](images/baafs-Chpt08-03-Workspace-Tools.png)

We implement bash_tool to execute CLI commands. It calls E2B’s commands.run()
method and formats the execution results into a readable format. The _format_­
command_result function separates stdout, stderr, error messages, and exit codes so
that the LLM can clearly understand the results.

	from e2b_code_interpreter import Sandbox
	
	@tool(name="bash_tool", description="Execute bash command in a sandboxed ennvironment.")
	def bash_tool(context: ExecutionContext, command: str) -> str:
	"""Execute a bash command in E2B sandbox."""
	
	if context.code_env is None:
		raise RuntimeError("No code execution environment available.")
	sandbox: Sandbox = context.code_env
	result = sandbox.commands.run(command)
	
	return _format_command_result(result)

IMPLEMENTING UPLOAD_FILE

MODIFYING THE AGENT CLASS

Workspace tools such as bash_tool and upload_file are registered explicitly when the agent needs CLI and file-transfer capabilities just like the execute_python tool.

#### Practical example: Analyzing an Excel file

	from scratch_agents import Agent, LlmClient
	from scratch_agents.tools.code_execution import bash_tool, upload_file
	
	agent = Agent(
		model=LlmClient(model="gpt-5"),
		tools=[bash_tool, upload_file],
		instructions="""You have access to a sandboxed Linux environment.
			You can upload files, run bash commands, and execute Python code.
			Use these capabilities to analyze data and solve problems.""",
			code_execution="e2b"
			)
			
	prompt = f"""The attached spreadsheet contains the sales of menu items
	for a regional fast-food chain. Which city had the greater total sales:
	Wharvton or Algrimand?
	The file is located at: ./gaia_workspace/7cc4acfa-63fd-4acc-a1a1-e8e529e0a97f.xlsx
	"""
	
	result = await agent.run(prompt, verbose=True)
	print(result.output)
	
### Agent Skills

Agents can now write and execute Python code, upload files, and run bash commands,
but the problem of tool proliferation and context costs mentioned in section 8.1.1
remains.  

A fundamental question arises: if an agent can use 100 tools, but only needs a small subset, nshould detailed definitions for all 100 tools always be in the prompt?  

To solve this problem, Anthropic introduced **agent skills** in 2025. Agent skills maximizes token efficiency by progressively disclosing tool information and solves tool-portability problems through a folder-based structure.  

#### The Agent Skills Concept


FOLDER-BASED STRUCTURE
In agent skills, each skill is organized as a single folder. Each folder must contain a
SKILL.md file, which provides the overall description of the skill. If code is required to
execute the skill, scripts are added within the folder, and their use is documented in
SKILL.md.

PROVIDING SUMMARIES WITH YAML FRONT MATTER
Each SKILL.md file begins with YAML front matter (figure 8.6). The skill’s name and
short description are written here. Only the front matter’s name and description are
included in the prompt.

![Skills YAML Front Matter](images/baafs-Chpt08-04-Skills-YAML-Front-Matter.png)


#### Progressive Tool-information Disclosure

The core mechanism of agent skills is progressively disclosing tool information. This
allows token use to be divided into three levels.


![Three Level Tool Disclosure](images/baafs-Chpt08-05-Three-level-Skill-Description.png)


- Level 1: SKILL LIST (hundreds of tokens)
  Only skill names and one-line descriptions are included in the system prompt.  

- Level 2: SKILL DETAILED DOCUMENTATION (thousands of tokens)
  When the LLM determines that a specific skill is required, it uses bash_tool to read that
  skill’s SKILL.md. Then the LLM learns the complete use of that skill. It obtains detailed
  information, including code examples, option explanations, and caveats. Thousands  of
  tokens may be added at this stage, but this approach is efficient because only the
  necessary skills are read.  
  
- Level 3: ADDITIONAL DOCUMENTS AND EXECUTION (tens of thousands of tokens)
  Complex skills can include additional documents or scripts beyond SKILL.md. If SKILL.md
  states “See ADVANCED.md for advanced usage,” the LLM reads additional documents only 
  when necessary. Also, the actual work is performed by executing Python
  scripts included in the skill.  

The core approach of agent skills is that many tokens are used only when tools are truly
needed and detailed use information is required.  


#### Implementation 

Let’s integrate agent skills into our agent framework. Figure 8.8 shows the runtime
architecture: equipped skills are listed in the agent configuration, while the full skill
directories live in the agent computer’s filesystem.  

![Agent Skills Implementation](images/baafs-Chpt08-06-Agent-Skills-Implementation.png)


SKILLINFO DATA CLASS
We define a simple data class to hold the core skill information. name and description
are summary information included in the prompt, and path is the skill folder’s path.

	from dataclasses import dataclass
	from pathlib import Path
	
	@dataclass
	class SkillInfo:
	"""Class to hold skill information."""
		name: str
		description: str
		path: Path
  
SKILL LOADER  
We implement functions to parse YAML front matter from SKILL.md files and create
SkillInfo objects. The parse_frontmatter function extracts the YAML block sur-
rounded by --- at the beginning of the Markdown file, and the load_skill function
reads SKILL.md from the skill directory and returns a SkillInfo.  
  
SYSTEM-PROMPT GENERATION  
We implement a function to add the skill list to the system prompt. It includes only
each skill’s name and description, along with guidance on how to use them.  
  
AGENT CLASS INTEGRATION  
We add a skills_path parameter to the Agent class and upload skill folders when creat-
ing the sandbox. The skill list is included when generating the system prompt.  
  
In the run() method, skill folders are uploaded after the sandbox is created. The
repository implementation uses discover_skills() to find skill folders and uploads
their files to the sandbox.  

	async def run(self, user_input: str, ...):
	if self.code_execution == "e2b" and context.code_env is None:
		context.code_env = Sandbox.create(timeout=300)
		
    # Upload skill folders to sandbox
	if self.skills_path:
		self._upload_skills_to_sandbox(context.code_env)
  
#### Practical example: PDF Merge Skill


	```python
	from pypdf import PdfWriter, PdfReader
	
	writer = PdfWriter()
	pdf_files = ["file1.pdf", "file2.pdf", "file3.pdf"]
	
	for pdf_file in pdf_files:
		reader = PdfReader(pdf_file)
		for page in reader.pages:
			writer.add_page(page)
			
	with open("merged.pdf", "wb") as output:
				writer.write(output)
	```
  
We create an agent by specifying the skill folder path:  
  
	from scratch_agents import Agent, LlmClient
	
	agent = Agent(
		model=LlmClient(model="gpt-5"),
		tools=[],
		instructions="You have access to a sandboxed Linux environment.",
		code_execution="e2b",
		skills_path="./skills"
	)
	
EXECUTION FLOW  
When a user requests “Merge report_q1.pdf, report_q2.pdf, and report_q3.pdf into
one,” the agent operates as follows:

1. Determines from the skill list in the system prompt that pdf-merge is appropriate
2. Executes cat /home/user/skills/pdf-merge/SKILL.md with bash_tool
3. Reads SKILL.md content and learns pypdf use
4. Writes and executes pdf-merge code with execute_python
5. Confirms that the result file merged.pdf is created and responds to the user

Detailed documentation for the pdf-merge skill is read only when that functionality is
needed. For other requests, the agent determines from the one-line description that
“this skill isn’t needed now” and moves on.  

#### Hierarchical tool structure

Let’s review what we’ve learned and organize the tool structure we’ve built. Agent tools
can be divided into three layers.  

LEVEL 1: CORE TOOLS
	
LEVEL 2: INSTALLABLE TOOLS (AGENT SKILLS)
	
LEVEL 3: GENERATED TOOLS

---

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
  tool-execution results that don’t require LLM judgment from the conte
