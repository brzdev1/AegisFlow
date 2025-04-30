# AegisFlow

**The decentralized framework for orchestrating secure data pipelines and testing autonomous AI agents.**

AegisFlow is a cutting-edge framework designed to provide a secure and automated environment for managing complex data workflows and orchestrating the behavior and testing of autonomous AI agents. By leveraging decentralized principles and detailed modularity, AegisFlow ensures data pipelines are secure, verifiable, and the generated AI agents operate within defined boundaries and adhere to strict orchestration rules.

## Features

*   **Secure Data Pipeline Orchestration:** Provides the framework necessary to define, process, and handle sensitive data through secure, auditable pipelines.
*   **Autonomous Agent Testing:** Features robust modules for designing, registering, and testing the functional requirements of complex AI agents.
*   **Module & Skill Registry:** Structures system capabilities into defined modules and registry components, allowing for modular development and agent skill deployment.
*   **Advanced Data Handling:** Includes specific logic for sensitive data treatment, chunking, event streaming, and fallback agent mechanisms.
*   **DevOps Integration:** Utilizes Terraform and Docker to ensure reproducibility, infrastructure-as-code deployment, and environment consistency.
*   **Verification & Testing:** Offers comprehensive testing suites focused on security, performance (e.g., batching, sweep tests), and control flow.

## Setup and Installation

AegisFlow requires Infrastructure as Code definition and containerization for a reproducible environment.

### Prerequisites

*   Docker
*   Terraform

### Installation Steps

1.  **Clone the Repository:**
    ```bash
    git clone https://github.com/brzdev1/AegisFlow.git
    cd AegisFlow
    ```

2.  **Configure Environment (Terraform):**
    The infrastructure setup is managed through Terraform configurations, defined primarily in `main.tf` and supporting configuration files. You must define your desired environment and pipelines within the Terraform structure to provision necessary services.
    ```bash
    # Example workflow (specific commands depend on configuration)
    terraform init
    terraform plan
    # Apply configurations to provision the necessary orchestration environment
    terraform apply
    ```

3.  **Build the Environment (Docker):**
    Use the provided `Dockerfile` to build and run the required services, ensuring a consistent operational environment for the orchestrator and pipeline components.
    ```bash
    docker build -t aegisflow-pipeline .
    docker compose up -d
    ```

## Architecture Overview

The AegisFlow architecture is built around a central Orchestrator layer connected to diversified modular components focusing on data handling, agent control, and verification.

*   **Orchestration Core:** Manages the high-level execution flow of data pipelines and agent tasks (`src/orchestrator.py`, `src/data_pipeline.py`).
*   **AI Agent Module:** Defines the capabilities and logic for autonomous agents, including skill discovery and client interaction (`src/agent_client.py`, `src/skill_registry.py`, `src/llm_fallback_agent.py`).
*   **Data Layer:** Handles granular data management, recording, event streaming, PII handling, and content decomposition (`src/dataset_record.py`, `src/chunker.py`, `src/event_stream_handler.py`).
*   **Testing Suite:** Includes dedicated modules and test packages for verifying pipeline integrity, security (`tests/mesh_secure_storage_tests.py`), and runtime state (`src/core_runtime_state_test.py`, `src/test_sweep.py`).