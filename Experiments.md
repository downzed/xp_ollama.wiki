## Experiments Overview

Welcome to the Experiments section of the `xp-ollama` wiki! This page serves as a central hub for documenting the various experiments conducted within the `xp-ollama` project. Each experiment aims to explore different aspects and capabilities of the Ollama library and the Rust programming language, offering insights into practical applications and innovative programming techniques. Navigate through the sections below to delve into the experiments and discover the learnings and outcomes of each.


### Experiment 1: Basic Ollama Integration

#### Objective
To integrate Ollama library with Rust for text generation based on prompts, assessing its ease of integration and response handling.

#### Setup
- Used `ollama-rs` for Ollama interaction.
- Constants for system settings and model defined in `xp_ollama/lib.rs`.

#### Procedure
1. Initialized `Ollama` with default settings for local server connection.
2. Created a generation request with a prompt about the best programming language and a default system mock.
3. Tested response generation in two modes: single (commented out) and streamed responses.

#### Findings
- **Integration**: Smooth integration of Ollama into the Rust project.
- **Functionality**: Successful implementation of both single and streamed text generation.
- **Reliability**: Streamed response generation was stable, indicating good library performance.
- **Utility**: Demonstrated the practical use of Ollama for AI-driven text generation in Rust applications.

This initial experiment confirmed the Ollama library's potential for more complex Rust-based text generation tasks.


***


### Experiment 2: Contextual Continuity in Text Generation

#### Objective
To explore contextual continuity in text generation with the Ollama library in Rust, focusing on how context from one prompt influences the response to subsequent prompts.

#### Setup
- Incorporated `ollama-rs` for interaction with the Ollama text generation library.
- Utilized `simple-fs` for file operations, specifically saving JSON data for debugging.
- Defined a model constant within `xp_ollama`.

#### Procedure
1. Established a connection to the local Ollama server with default settings.
2. Iterated over a set of prompts, including one for generating a Python function to kill a tmux session and another to rewrite this function in Rust.
3. Maintained a `GenerationContext` to pass the context from one generation request to the next, ensuring continuity.
4. For each prompt, generated responses in a streamed manner and updated the context based on the last response.
5. Saved the final context to a JSON file for debugging and analysis.

#### Findings
- **Contextual Continuity**: Successfully demonstrated how the context from one response can inform subsequent generations, showcasing the library's capability for contextual understanding and continuity.
- **File Operations**: Integrated file operations for debugging, illustrating the practical application of saving and reviewing contextual data.
- **Versatility**: Highlighted the Ollama library's versatility in handling varied prompts and maintaining context across different programming languages.
- **Debugging Support**: The ability to save context to a file proved useful for debugging and refining the generation process.

This experiment shed light on the advanced capabilities of the Ollama library, particularly in maintaining context across sequential text generation tasks, which is crucial for more complex, multi-step applications.

***

### Experiment 3: Interactive Chat with Ollama

#### Objective
To create an interactive chat interface using the Ollama library, allowing real-time conversation between a user and an AI assistant within a Rust console application.

#### Setup
- Used the `ollama-rs` crate for Ollama's chat functionalities.
- Employed asynchronous I/O from `tokio::io` for non-blocking input and output operations.

#### Procedure
1. Initialized the Ollama instance with default settings.
2. Predefined a system message to start each chat thread, simulating an initial system state.
3. Implemented an asynchronous loop to read user input from the console, using `tokio::io` for efficient async reading and writing.
4. For each user input, constructed a `ChatMessage` and appended it to the chat thread.
5. Generated AI responses using the accumulated chat thread for context, ensuring the conversation's continuity and relevance.
6. Displayed an ASCII banner at the start for a welcoming interface and prompted the user for input, with the option to exit by typing "exit".

#### Findings
- **Interactivity**: Achieved a seamless, interactive chat experience, demonstrating the Ollama library's capacity for real-time, context-aware conversation.
- **Async I/O**: The use of asynchronous I/O operations ensured the application's responsiveness, crucial for a real-time chat interface.
- **User Experience**: The addition of an ASCII banner and clear user prompts enhanced the interface's friendliness and usability.
- **Context Management**: Maintained an evolving chat context, allowing the AI to provide coherent and contextually relevant responses.

This experiment highlighted the practicality of using the Ollama library for building interactive applications, showcasing its potential for real-time AI-powered conversations in Rust-based projects.

***

### Experiment 4: Generating and Handling Embeddings (Ongoing)

#### Objective
The goal is to explore the generation and management of text embeddings using the Ollama library, focusing on their asynchronous generation, storage, and subsequent parsing in a Rust framework.

#### Setup
- Leverages `ollama-rs` for embedding generation with the Ollama library.
- Employs `simple-fs` and `tokio::fs` for asynchronous file handling.
- Utilizes constants from `xp_ollama` for model and directory configurations.

#### Procedure
1. **Initialization**: Ensures necessary directories for data storage are in place.
2. **Data Processing**: Reads and segments text from a file, preparing it for embedding generation.
3. **Embedding Generation**: Generates embeddings for each text segment asynchronously, utilizing Ollama's capabilities.
4. **Storage**: Sequentially writes each set of embeddings to binary files, indexing them for organization and accessibility.
5. **Parsing**: Implements functionality to read and decode the stored embeddings, preparing them for analysis or further processing.

#### Current Progress
- Asynchronous operations for file handling and embedding generation have been implemented, demonstrating efficiency and non-blocking I/O.
- The system currently supports the full cycle of embedding data management, from generation to storage and initial parsing.

#### Next Steps
- Enhance parsing functionality for more detailed analysis and utilization of the embeddings.
- Explore scalability and performance optimization for handling larger datasets.
- Investigate integration with downstream applications, such as machine learning models or text analysis tools.

This ongoing experiment is pivotal in understanding the practical aspects of working with text embeddings in Rust, offering insights into advanced data processing and machine learning applications.

***

### Experiment 5: Function Invocation within Model Responses (Ongoing)

#### Objective
To innovate within the Ollama-powered chat application by enabling the model to trigger internal Rust functions based on chat interactions. This aims to seamlessly blend AI-generated chat responses with functional Rust programming, creating a versatile, interactive environment where chat inputs can lead to actionable, programmatic outcomes.

#### Setup
- Incorporates the `ollama-rs` library for complex chat and generation capabilities.
- Integrates `tokio` for asynchronous operations, ensuring responsive and non-blocking user interactions.
- Structures the application to interpret specific chat inputs as commands to invoke internal Rust functions, such as mathematical operations or file manipulations.

#### Procedure
1. **Interactive Interface**: Launches with an engaging ASCII banner and a user prompt, guiding users on how to interact with the chat application.
2. **Command Parsing**: Employs a dynamic parsing mechanism to differentiate between standard chat inputs and specific commands intended to trigger internal functions.
3. **Function Mapping**: Maps certain text inputs or structured commands from the chat interface to corresponding Rust functions, enabling direct user control over application functionalities.
4. **AI-Function Integration**: Utilizes the Ollama model's responses not just for conversational purposes but also as directives for internal function calls, effectively blending AI-driven interaction with programmatic actions.
5. **Feedback Loop**: Ensures that the outcomes of function invocations are communicated back to the user through the chat interface, maintaining a coherent and interactive session.

#### Current Progress
- Established a foundational chat interface capable of handling dynamic user inputs.
- Initial implementation of command parsing to distinguish between chat interactions and function invocation commands.
- Basic integration of function calls within the chat flow, allowing users to interact with the application in a more meaningful and impactful way.

#### Next Steps
- Refine the command parsing logic to more accurately interpret and route commands for function invocation.
- Expand the range of internal functions that can be triggered through the chat, covering a broader spectrum of functionalities.
- Enhance the AI's ability to understand and process function invocation commands, making the chat interface more intuitive and powerful.

This ongoing exploration aims to transcend traditional chatbot capabilities, forging a novel interface where AI-driven chat not only informs and entertains but also acts as a conduit for executing practical, internal functions within a Rust application.