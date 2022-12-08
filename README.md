# Route-Prime

A comprehensive framework for orchestrating complex distributed data pipelines, workflow execution, and configuration management with integrated testing protocols. Route-Prime serves as a robust system for managing highly distributed processes, ensuring reliable data flow, consistent state, and operational safety across complex workflows.

## ✨ Features

*   **Distributed Orchestration:** Manages complex data pipelines using a distributed consensus mechanism to ensure atomic workflow execution across disparate modules.
*   **Workflow Execution:** Provides tools for planning, executing, and monitoring structured workflows, backed by release planning capabilities.
*   **Configuration Management:** Utilizes structured configuration files (TOML) to manage operational settings and module configurations effectively.
*   **Core State Management:** Implements distributed consensus and reliable backend resolution to maintain consistent system state.
*   **Integrated Safety Protocols:** Features a safety pipeline (`safety_pipeline.py`) and event triggers to monitor and validate operational integrity during execution.
*   **Extensibility & Adaptability:** Includes adapters for network interfaces (e.g., Substrate adapter) and external service integrations (e.g., GitHub Notifier, Slack Adapter).
*   **Testing Coverage:** Comprehensive built-in testing protocols across all core, API, and adapter components, ensuring framework stability and reliability.

## ⚙️ Architecture & Core Components

Route-Prime is designed around several interconnected distributed core modules, handling consensus, data movement, planning, and notification separately:

### Core Systems

*   **Distributed Consensus:** Manages agreement across distributed nodes critical for coordinating workflow execution.
*   **Backend Resolution:** Handles logic for determining and resolving necessary backend requirements and configurations during pipeline execution.
*   **Event Triggers:** Facilitates reactive pipeline management by providing mechanisms for event-driven operations.
*   **Sentinel Monitoring:** Oversees critical system checks and safety conditions, ensuring pipeline integrity and fault tolerance through the Safety Pipeline.

### Pipeline & Data Flow

*   **Data Ingestion:** Handles the process of gathering and normalizing required data into the system.
*   **Orchestrator Executor:** The central component responsible for managing and executing the complex sequence of distributed tasks.
*   **Release Planner:** Facilitates the strategic planning and sequencing of module updates and deployments.
*   **Database Operations:** Structures persistence for critical state information, including message inbound (`message_inbox`) and data retrieval (`reader_ops`).

### Integration Points

*   **API Layer:** Exposes functionalities through dedicated API modules (e.g., `atlas_views`, `fluidstack_provider`) for external access.
*   **Network Adaptation:** Incorporates specialized adapters to interface with external protocols (e.g., Substrate adapter for blockchain-related system integrations).
*   **Notification Handlers:** Features modules for integrating with external communication channels (e.g., GitHub notifier).

## 🚀 Getting Started

### Prerequisites

*   Rust/Cargo (for core system dependencies).
*   Python environment (for modules and utility scripts).

### Installation

1.  Clone the repository:
    ```bash
    git clone https://github.com/sherfries129/Route-Prime.git
    cd Route-Prime
    ```

2.  Set up development dependencies (assuming setup involves Rust build system setup, as indicated by `Cargo.toml`):
    ```bash
    # Proceed with standard setup steps for Rust/Python environment setup
    ```

3.  Configure settings:
    Ensure the primary configuration files, `supabase_config.toml` and `module_config.toml`, are properly populated with your distributed topology and workflow definitions.

### Running the Orchestrator

Use the Command Line Interface (CLI) utility to initiate pipeline orchestration:

```bash
python cli.py [command] 
# Example use case: python cli.py run-pipeline --config config/default.toml
```

## 🔬 Testing Protocols

Route-Prime includes extensive testing protocols to validate the integrity and reliability of the distributed system.

Test coverage spans several functional layers:

*   Testing for Exception Chains and error handling (`exception_chain_test.py`).
*   Validation of system strategies and workflow logic (`test_strategies.py`).
*   Verification of server-side operations (`test_server.py`).
*   Testing consensus and voting mechanisms (`voting_test.py`).
*   Adapter-specific integration checks (e.g., Slack Adapter, voting tests).