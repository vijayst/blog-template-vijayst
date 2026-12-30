---
slug: orchestrating-autonomous-coding-agents-with-aws
title: Orchestrating Autonomous Coding Agents with AWS
description: Master the Supervisor pattern. Use AWS Step Functions and ECS to build cyclic AI coding workflows that handle context and leverage GitHub CLI.
author: Vijay Thirugnanam
coverImage: ""
type: ex
createdTime: 2026-07-15T03:09:59.070Z
updatedTime: 2026-07-15T03:09:59.070Z
chatId: f85ae139-6b8c-416f-adb0-491351c60806
redirects:
  - f85ae139-6b8c-416f-adb0-491351c60806
  - orchestrating-autonomous-coding-agents
---
Orchestrating autonomous coding agents is moving beyond simple sequential chains. If you are building a system involving a Planner, Developer, Reviewer, and Merger, you quickly realize that a linear "A calls B" approach fails the moment the Reviewer rejects the code and sends the Developer back to the drawing board.

To build a robust, production-grade system that allows agents to work cyclically, interact with GitHub autonomously, and handle massive codebases, we need an architecture that separates the logic (the "Brain") from the execution (the "Muscle").

Here is how to orchestrate multiple background agents using AWS Step Functions, ECS, and the raw power of the GitHub CLI.

### The Supervisor Architecture

The most effective pattern for multi-agent workflows is the **Supervisor Pattern**. Instead of Agent A calling Agent B directly, all agents report to a central Supervisor (or Router) that manages the state.

This is critical for the "Reviewer" role. In a linear chain, a rejection breaks the flow. In a cyclic graph, the Supervisor simply routes the output of the Reviewer back to the Developer until the work is approved.

The workflow typically looks like this:
1.  **User Request:** Triggered via API.
2.  **Planner:** Breaks down the request into tasks.
3.  **Developer:** Writes the code/content.
4.  **Reviewer:** Critiques the output.
5.  **Router:**
    *   *If Approved:* Send to **Merger**.
    *   *If Rejected:* Send back to **Developer**.
6.  **Merger:** Combines outputs and finalizes the task.

### The "Brain" and the "Muscle" (AWS Step Functions + ECS)

To implement this in a scalable, cloud-native way, the recommended solution is to pair **AWS Step Functions** with **ECS Tasks**.

**AWS Step Functions** serves as the Orchestrator (The Brain). It manages the state of the workflow. It knows if the system is currently "Planning," "Coding," or "Reviewing." It handles the loops and the logic (`if reviewer == reject, goto developer`). Most importantly, it provides resilience—if an agent crashes, the workflow doesn't die; it just retries the specific task.

**Amazon ECS** serves as the Compute Layer (The Muscle). Since we need our agents to interact with the outside world (specifically GitHub and a file system), we cannot run this logic inside the orchestrator. Instead, Step Functions triggers an ECS task—a Docker container—that spins up, performs the work, and shuts down.

This separation allows you to run parallel tasks. If your Planner breaks a job into 5 files, Step Functions can spin up 5 ECS tasks simultaneously to handle the workload.

### Context Management: The 1M Window vs. The 256KB Limit

One of the most powerful aspects of modern LLMs is the massive context window (e.g., 1M tokens). However, there is a trap in cloud architecture: **AWS Step Functions has a hard payload limit of 256KB.**

You cannot pass the "entire codebase" (or even a large context of ~50k tokens) directly from the Planner to the Developer via Step Functions inputs.

To solve this, we use an **S3 Passing Pattern**:
1.  The **Planner Agent** (running in ECS) retrieves the necessary context and generates a plan.
2.  It saves the context/plan to a JSON file in **S3**.
3.  It returns a tiny "pointer" (the S3 URI) to the Step Function.
4.  The Step Function passes this pointer to the **Developer Agent**.
5.  The Developer Agent downloads the context from S3 and gets to work.

It is also worth noting that while the model might *support* 1 million tokens, it rarely needs them all. Efficient systems usually down-sample to a "Smart Working Set" (around 50k tokens) containing only the relevant files, which keeps the system fast and cost-effective.

### GitHub Integration: CLI over API

A common question is whether to use libraries like PyGithub. The answer is no.

Autonomous agents work best when they can "think" in steps, and they are significantly better at writing bash commands than constructing complex API objects. The best approach is to let the agent use the **GitHub CLI (`gh`)** directly.

This requires no custom Python wrapper code that acts as a bridge. Instead, the "Tool" is simply the shell itself.

**The Docker Environment:**
You build a Docker image for your ECS tasks that includes:
*   The GitHub CLI (`gh`).
*   Ripgrep (`rg`) for fast code searching.
*   Standard runtimes (Python, Node, etc.).
*   The `GITHUB_TOKEN` injected as an environment variable.

**The Execution:**
The Agent (Claude) operates inside this container. When it needs to interact with GitHub, it doesn't call a Python function; it simply generates the command text (e.g., `gh pr create --title "Fix"`), and the execution layer runs it directly in the shell.

This approach aligns with the "Computer Use" capabilities of modern models, where the AI effectively controls a virtual terminal. If a command fails (e.g., a merge conflict), the AI sees the error text in the terminal and instinctively knows to run `git pull --rebase` without needing a complex exception handler written in code.

### Search without Vector Dbs

Surprisingly, this architecture often eliminates the need for a Vector Database. While semantic search is great for unstructured data, keyword search (using `ripgrep`) is often superior for codebases.

If the code is stored in a zipped file on S3, the Agent can:
1.  Download and unzip the repo.
2.  Run `rg "function_name" -t py` to find exact file locations.
3.  Read only those specific files.

This provides exact references (e.g., finding `PaymentService.java` rather than semantically similar but incorrect files) and avoids the overhead of maintaining a re-indexing pipeline. As long as the Planner Agent is smart enough to generate specific search queries, `grep` is faster, cheaper, and more precise.

### Summary

By orchestrating multiple agents through AWS Step Functions and ECS, we create a system that is:
*   **Cyclic:** Reviewers can send Developers back to work without breaking the flow.
*   **Resilient:** Failures are retried automatically without losing state.
*   **Scalable:** S3 references allow us to bypass Step Functions' data limits while leveraging massive LLM context windows.
*   **Native:** By using `gh` and `rg`, we let the AI interact with the tools the same way a human engineer would, reducing the need for brittle middleware code.