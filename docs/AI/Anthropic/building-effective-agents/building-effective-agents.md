# Building effective agents

## What are agents?

There is a distiction between **workflows** and **agents.**

- **Workflows** are systems where LLMs and tools are orchestrated through predefined code paths.
- **Agents**, on the other hand,  are systems where LLMs dynamically direct their own processes and tool usage, maintaining control over how they accomplish tasks.

## When (and when not) to use agents

- Find the simplest solution possible, and only increase complexity when needed. Agentic systems often trade latency and cost for better task performance, consider this tradeoff.
- With more complexity, workflows offer predicability and consistency for well-defined tasks, where agents are better for flixbility and mode-driven decision making at scale.

## When and how to use frameworks

- Frameworks make it easy to get started by simplifying standard low-level tasks like calling LLMs, defininf and parsing tools, and chaining calls together.
- If you use a framework make sure you understand the underlying code.

## Building blocks, workflows, and agents

- Common patterns for agentic systems, starting with less to more complexity as they go on.

### Building block: The augmented LLM

- The basic building block of agentic systems is an LLM enhanced with augmentations such as retrieval, tools, and memory.
- Focus on two key aspects of the implementation:
    - Tailoring these capabilities to your specific use case.
    - ensuring they provide and easy, well-documented interface for your LLM.
    - We are assuming for the rest of this document taht each LLM call ahs access to these augmented capabilities.

![The Augmented LLM](images/augmented_llm.png)

### Workflow: Prompt Chaining

- Prompt chaining decomposes a task into a sequence of steps, where each LLM call processes the output of the previous one. You can add programmatic checks (gates) on any intermediate step to ensure that the process is still on track.

![Prompt Chaining](images/prompt_chaining.png)

#### When to use this workflow

Ideal for situations where the task can be easily and cleanly decomposed into fixed subtasks. The tradeoff is higher latency for accuracy, by making each LLM call an easier task.

### Workflow: Routing

- Routing classifies an input and directs it to a specialized followup task. Allows for seperation of concerns, and building more specialized prompts. WIthout this workflow, optimizing for one kind of input can hurt performance on other inputs.

![Routing](images/routing.png)

#### When to use this workflow

Works well for complex tasks where there are distinct categories that are better handled separately, and where classification