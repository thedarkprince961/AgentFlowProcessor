# AgentFlowProcessor

A service for managing agent workflows, processing artifacts, and handling data schema migrations across a fleet of agents.

## Overview

AgentFlowProcessor is a comprehensive service designed to coordinate complex operational workflows for a fleet of agents. It manages the lifecycle of agent tasks, handles artifact processing, maintains state information regarding pending actions, and facilitates critical data schema migrations, ensuring consistency and reliable operation across the entire agent environment.

## Features

*   **Agent Workflow Management:** Facilitates the execution and tracking of complex agent workflows using dedicated routing and task management modules.
*   **Artifact Processing:** Includes specialized processors for handling various file types (e.g., PNG processing, blob degradation) and managing artifact loading.
*   **Data Schema Migration:** Provides tools and logic for handling and applying data schema migrations across the agent fleet, ensuring data integrity.
*   **State and Action Tracking:** Stores and manages the state of pending actions and notifications related to agent activities.
*   **Service Routing:** Implements routing logic to direct tasks and data flows efficiently across the system.
*   **Real-time Monitoring:** Includes mechanisms for monitoring agent states and label changes to manage operational timing (e.g., `ms_until_next_label_change.ts`).

## Setup

To set up and run the AgentFlowProcessor service, you will need a suitable Node.js environment and npm/yarn installed.

1.  **Clone the Repository:**
    ```bash
    git clone [repository-url]
    cd AgentFlowProcessor
    ```

2.  **Install Dependencies:**
    Install all necessary dependencies defined in `package.json`.
    ```bash
    npm install
    ```

3.  **Build and Run:**
    The project includes routing (`agents_router.ts`) and entry points (`index.tsx`). Execution instructions will depend on the specific environment configuration, but typically involve running a build command followed by starting the main application server.

## Architecture and Workflow

The system is structured to handle concurrent operations across multiple functional areas:

*   **Agent Routing (`agents_router.ts`):** Manages the distribution of tasks and data requests to the appropriate agents.
*   **Data Management (`dto_types.ts`, `fleet_pending_action_store.ts`):** Defines the data structures and provides persistent storage for pending actions and fleet status.
*   **Processing Modules:** Dedicated modules handle specific tasks, such as image processing (`png_processing.ts`), transcript services (`session_transcript_service.ts`), and background data manipulation (`piece_loader.ts`).
*   **Migration Handling:** Dedicated scripts ensure smooth and verifiable data schema migrations (`migration1774454800508.ts`).

## Development

Contributions are welcome. Please refer to the contribution guidelines for submitting pull requests.