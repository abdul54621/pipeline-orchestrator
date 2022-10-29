# pipeline-orchestrator

A high-throughput framework designed for orchestrating complex, multi-agent data pipelines and the coordinated execution of machine learning model workflows. This framework provides a centralized way to manage state, lineage, ingestion processes, external system interactions, and the iterative execution of complex analytical tasks.

## Overview

The `pipeline-orchestrator` framework is built to handle the full lifecycle of data and model processing, ensuring high throughput, maintainability, and reliable execution across distributed agents. It acts as the central brain for managing heterogeneous operations, from initial data ingestion and processing to final model evaluation and reporting.

## Features

- **Multi-Agent Pipeline Management:** Defines and executes complex workflows composed of interacting computational agents.
- **High-Throughput Execution:** Optimized for processing large datasets and handling numerous concurrent pipeline executions.
- **Model Integration:** Provides integrated methods for running and managing the execution of federated model algorithms (e.g., FM Fusion).
- **Data Ingestion & Transformation:** Supports various input methods, including OCR processing and Excel data rendering.
- **Configuration and Lineage:** Manages pipeline states, execution schedules, and ensures transparent lineage tracking for all executed steps.
- **API & System Communication:** Handles external interactions via managed HTTP requests and provider adapters.
- **Utility and Reporting:** Offers various utilities for visualization, result aggregation, and communication management (e.g., email notifications, screenshots).

## Architecture

The system is structured around core coordination modules and specialized utility services:

**Core Orchestration:**
- **`multi_agent_pipeline`**: The central engine defining and executing multi-agent workflows.
- **`compose_module`**: Handles modular composition of tasks for complex workflow construction.
- **`evaluator`**: Manages the assessment and scoring of pipeline outcomes.
- **`timeline_generator`**: Monitors and tracks the sequence and state transitions of pipeline execution.
- **`lifecycle_models`**: Defines state management and structure for computational entities within the pipelines.

**Data Processing and Analysis:**
- Modules focusing on data input, such as `ocr_batch_processor` and `excel_renderer`.
- Functions implementing key analytic logic, such as `fm_fusion_algorithm` for model synergy and `entity_confidence_reranker` for quality improvement.
- Tools dedicated to geometric and measurement operations (`geometry_operations`).

**System Interface and Utilities:**
- Components to manage external connectivity (`http_request_handler`, `provider_adapter`).
- Utilities for side operations and reporting, including screenshotting and standardized utility management (`email_sender`, `screenshot_utility`).

## Setup Instructions

### Prerequisites

This framework relies on Python and the appropriate environment setup.

### Installation

1. **Clone the Repository:**
   ```bash
   git clone https://github.com/abdul54621/pipeline-orchestrator.git
   cd pipeline-orchestrator
   ```

2. **Environment Setup:**
   Set up a Python virtual environment (recommended):
   ```bash
   python3 -m venv venv
   source venv/bin/activate
   ```

3. **Install Dependencies:**
   Install the project dependencies (assumed dependency list would be defined in a separate requirements file, please consult the source directory for the definitive list if setup stalls):
   ```bash
   pip install -r requirements.txt
   # (Assuming requirements.txt exists and lists dependencies)
   ```

### Execution

Pipelines are orchestrated and executed through the defined core classes within the `src/core/` package, initialized via configuration files like `pipeline-orchestrator/applicationset_controller.yaml`.

**Example Flow:**
To start a multi-agent pipeline, configure the necessary agents, data sources, and workflow states within your primary configuration file, and then invoke the orchestration logic from the entry point module.