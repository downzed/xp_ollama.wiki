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
