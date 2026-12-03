AI Agents Workshop – Days 1 to 6

Introduction

An AI Agent is a system that uses an AI model to understand user requests and perform tasks. It can use instructions, tools, memory and workflows to complete tasks.

This README covers the basic concepts learned during the seven days of the AI Agents workshop.

Day 1 – Introduction to LLM and API

1. What is an LLM?

LLM stands for Large Language Model.

It is an AI model that understands and generates human language.

Example: ChatGPT can answer questions, explain topics and generate text.

2. What is an API?

API stands for Application Programming Interface.

It allows two software applications to communicate with each other.

Example: Python can send a question to an AI model through an API and receive its response.

3. What is an API Key?

An API key is a secret key used to access an API.

It should be kept private and should not be shared publicly.

4. Basic API Working

Python sends a request to the AI model.

The model processes the request.

The model sends a response.

Python displays the response.

Day 2 – Prompts, Memory and Python Basics

1. Messages and Roles

Messages are used to communicate with an AI model.

The three main roles are:

System: Gives instructions to the model.

User: Sends questions or requests.

Assistant: Gives the model's response.

2. System Prompt

A system prompt gives instructions to the AI model about how it should behave.

A good system prompt contains:

Role – Who the assistant is.

Facts – Information it should know.

Rules – Things it should follow.

Format – How it should respond.

3. Few-Shot Examples

Few-shot prompting means giving examples to the AI model so it understands the expected response.

4. JSON

JSON stands for JavaScript Object Notation.

It is a format used to store and exchange data.

Example:

{
  "name": "Ravi",
  "item": "Plum Cake",
  "quantity": 2
}

5. Memory

Memory helps an AI chatbot remember previous messages.

For example, if a customer tells the chatbot their name, it can use that information in the next response.

6. Python Dictionaries

A dictionary stores data in key-value pairs.

Example:

menu = {
    "plum cake": 500,
    "cupcake": 80
}

7. Functions

A function is a reusable block of Python code that performs a particular task.

8. Type Hints

Type hints indicate the expected data type of a function's inputs and return value.

9. Decorators

A decorator adds extra behaviour to an existing function without changing its main code.

10. Exception Handling

try and except are used to handle errors and prevent a program from stopping unexpectedly.

Day 3 – First AI Agent and LangChain

1. Traditional Software

Traditional software follows fixed instructions written by a programmer.

Example: A calculator that adds two numbers.

2. Generative AI

Generative AI creates new content based on a user's request.

Example: Generating an advertisement or writing an email.

3. Agentic AI

Agentic AI can understand a goal, decide which steps are needed and take actions using tools.

Example: An agent that checks product prices and saves a customer order.

4. What is an AI Agent?

An AI Agent is a system that uses an LLM to understand requests, decide what to do and perform tasks.

The four basic parts of an agent are:

Brain: LLM that understands and makes decisions.

Instructions: System prompt that guides the agent.

Tools: Python functions that perform tasks.

Memory: Information from previous interactions.

5. What is LangChain?

LangChain is a Python framework that helps developers build applications using language models.

It provides ready-made components for prompts, models, tools and agents.

6. What is a Prompt Template?

A prompt template is a reusable prompt with placeholders that can be filled with different information.

7. What is a Chain?

A chain connects different components so that the output of one step becomes the input of the next step.

8. When Should We Use an Agent?

Use normal Python code when the steps are fixed.

Use one LLM call when we need to generate or understand text.

Use an agent when it needs to decide steps and use tools.

Day 4 – Tools and Structured Output

1. What are Tools?

Tools are Python functions that an AI Agent can use to perform tasks.

Examples:

Checking product prices.

Checking opening hours.

Saving customer orders.

2. Function Calling

Function calling allows an AI model to request a particular function when it needs to perform a task.

Working:

User sends a request.

The model selects a suitable tool.

Python executes the function.

The result returns to the model.

The model gives the final response.

3. Writing Good Tools

A good tool should have:

A clear function name.

Correct input types.

A useful description or docstring.

4. Pydantic

Pydantic is a Python library used to define and validate data.

It checks whether the data contains the correct fields and values.

Example: Checking customer name, product, quantity and date before saving an order.

5. API Rate Limits

API rate limits control how many requests can be sent within a particular time.

Error 429 – Too Many Requests means the API has received too many requests.

6. Google Sheets

Google Sheets can be used to store information collected by an AI Agent.

Example: Saving customer orders as rows in a Google Sheet.

Day 5 – Memory and RAG

1. Types of Memory

The workshop covers three kinds of information:

Conversation Memory: Stores the current conversation history.

Customer Memory: Stores useful information about a customer for future interactions.

Knowledge Memory: Stores business information that the agent can search when needed.

2. What is RAG?

RAG stands for Retrieval-Augmented Generation.

It helps an AI Agent find relevant information from external documents before generating an answer.

Example: A customer asks about a bakery's delivery policy. The agent searches the stored information and answers using the relevant details.

3. Chunking

Chunking means dividing large documents into smaller pieces of text.

It makes searching easier and helps retrieve relevant information.

4. Embeddings

Embeddings are numerical representations of text.

They help computers find text with similar meanings.

5. Vector Database

A vector database stores embeddings and helps retrieve information based on similarity.

Example: ChromaDB.

6. RAG Working Steps

Collect documents.

Divide documents into chunks.

Convert chunks into embeddings.

Store them in a vector database.

Retrieve relevant information for a question.

Generate an answer using the retrieved information.

7. Difference Between Memory and RAG

Memory helps the agent remember conversation or customer information.

RAG helps the agent search external documents and knowledge.

Day 6 – Workflows, Planning and LangGraph

1. What is a Workflow?

A workflow is a sequence of steps followed to complete a task.

Example:

Customer Request → Check Details → Process Order → Give Response.

2. Difference Between Workflow and Agent

Workflow: Follows a predefined sequence of steps.

Agent: Decides which actions or tools are needed based on the request.

3. Planning Techniques

Chain of Thought (CoT): A technique in which the model works through a problem in smaller reasoning steps.

ReAct: Stands for Reasoning and Acting. The agent uses reasoning and actions to complete a task.

Plan-and-Execute: The system creates a plan first and then executes the steps.

4. Router

A router identifies the type of user request and sends it to the correct handler.

Example:

Order request → Order handler.

General question → FAQ handler.

5. What is LangGraph?

LangGraph is a framework used to build and control stateful AI workflows and multi-agent systems.

6. Important LangGraph Terms

State: Stores information shared between workflow steps.

Node: A single step or function in a workflow.

Edge: Connects nodes and defines what happens next.

Conditional Edge: Selects the next node based on a condition.

START: Starting point of the workflow.

END: Ending point of the workflow.

7. Agents Inside a Workflow

A workflow can contain multiple agents.

The workflow decides where the request should go, and each agent performs its assigned task
