# 1. Introduction to Durable Functions

- `DurableClient`
    - Starts new workflows

- Orchestrator function
    - Manages the workflow
    - Calls activity functions
    - Sleeps during activities
    - Stores state in a "task hub"
    - Wakes when activity completes
