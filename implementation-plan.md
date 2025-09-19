# Implementation Plan: The Epic ASCII Art AI Agent

This document outlines the concrete tasks required to build the Epic ASCII Art AI Agent, as detailed in the comprehensive plan.

## Phase 1: Project Setup & Core Dependencies

The foundation of our vessel.

- [ ] **Task 1.1:** Initialize a new Python project environment.
  - Create a root directory for the project.
  - Set up a virtual environment (e.g., using `python -m venv .venv`).
- [ ] **Task 1.2:** Create a `requirements.txt` file.
- [ ] **Task 1.3:** Add and install core dependencies.
  - `langchain`
  - `langchain-openai`
  - `langgraph`
  - `python-dotenv` (for managing API keys)
  - `pyfiglet` (for the core ASCII generation)
  - `pydantic` (for data schemas)
  - `pytest` (for testing)

## Phase 2: Core Tool Implementation & Testing

Forging our primary cannons.

- [ ] **Task 2.1:** Create the directory structure.
  - `mkdir -p src/tools tests`
- [ ] **Task 2.2:** Implement the core art generation tools in `src/tools/art_tools.py`.
  - `generate_ascii_art` function.
  - `list_available_fonts` function.
- [ ] **Task 2.3:** Implement the colorization tool in `src/tools/style_tools.py`.
  - `colorize_output` function.
- [ ] **Task 2.4:** Write unit tests for the core tools in `tests/test_core_tools.py`.
  - Test `generate_ascii_art` for success and font-not-found cases.
  - Test `list_available_fonts` to ensure it returns a non-empty list.
  - Test `colorize_output` for correct ANSI code application and invalid color handling.

## Phase 3: Agent Scaffolding with LangGraph

Assembling the ship's rigging and crew.

- [ ] **Task 3.1:** Create the main agent file `src/agent.py`.
- [ ] **Task 3.2:** Define the agent's state graph in `src/agent.py`. This will manage the conversation history, tool outputs, and other context.
- [ ] **Task 3.3:** Implement the LangGraph workflow.
  - Define the nodes for the agent (e.g., `call_model`) and tools (`call_tool`).
  - Compile the graph, connecting the nodes with conditional edges that create the primary reasoning loop.

## Phase 4: "Epic" Expansion Tools & Testing

Adding the "epic" firepower.

- [ ] **Task 4.1:** Add and install expansion dependencies to `requirements.txt`.
  - `emoji`
  - `ascii-magic`
  - `Pillow` (often a dependency of image libraries)
- [ ] **Task 4.2:** Implement emoji tools in `src/tools/emoji_tools.py`.
  - `convert_emoji_to_description`
  - `map_emoji_to_emoticon`
- [ ] **Task 4.3:** Implement the image conversion tool in `src/tools/image_tools.py`.
  - `convert_image_to_ascii`
- [ ] **Task 4.4:** Write unit tests for expansion tools in `tests/test_expansion_tools.py`.

## Phase 5: Structured Output and Finalization

Securing the treasure in a proper chest.

- [ ] **Task 5.1:** Define the final output schema in `src/schemas.py`.
  - Create the `AsciiArtResponse` Pydantic model.
- [ ] **Task 5.2:** Integrate the structured output model with the agent.
  - Use the `.with_structured_output()` method on the LLM instance within the agent graph.
  - Modify the agent's final node to produce an instance of `AsciiArtResponse`.
- [ ] **Task 5.3:** Create a user-facing entry point in `main.py`.
  - This script will handle command-line input, invoke the agent, and print the final, formatted ASCII art.

## Phase 6: Evaluation and Refinement

Conducting sea trials.

- [ ] **Task 6.1:** Create an evaluation dataset (`eval_dataset.jsonl`).
  - Include prompts to test tool selection, parameter setting, multi-step logic, and error recovery.
- [ ] **Task 6.2:** Create an evaluation script (`run_evals.py`).
  - This script will iterate through the dataset, run the agent for each prompt, and log the agent's trajectory (tool calls and reasoning).
- [ ] **Task 6.3:** Analyze evaluation results and refine the agent.
  - Based on failures or suboptimal results, improve tool descriptions, agent prompts, or graph logic.
- [ ] **Task 6.4:** Write a `README.md` for the project, explaining how to set it up and run it.
