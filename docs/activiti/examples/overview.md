---
sidebar_label: Overview
slug: /examples/overview
title: "Examples Overview"
description: "Complete working examples demonstrating Activiti workflow patterns."
---

# Examples

This section contains fully working examples that demonstrate common Activiti workflow patterns.

## Available Examples

| Example | Description | Files |
|---------|-------------|-------|
| [Order Management Workflow](./order-management-workflow/summary.md) | End-to-end order processing with payment, inventory, and shipping sub-processes | 9 files |
| [Bank Loan Workflow](./bank-loan-workflow/summary.md) | Multi-team loan lifecycle with an embedded sub-process, committee multi-instance approval, a regulatory signal, and an unattended nightly batch process | 9 files |

> **Provenance:** both walkthroughs above are documentation-original examples written for this site — neither exists in the Activiti engine repository. For runnable upstream code, the engine repository ships an [`activiti-examples`](https://github.com/Activiti/Activiti/tree/develop/activiti-examples) module set:
>
> - `activiti-api-basic-process-example` — simple example using the ProcessRuntime APIs only
> - `activiti-api-basic-task-example` — simple example using the TaskRuntime APIs only
> - `activiti-api-basic-full-example-bean` / `activiti-api-basic-full-example-nobean` — examples combining the ProcessRuntime and TaskRuntime APIs (`-bean` and `-nobean` variants)
> - `activiti-api-basic-connector-example` — example application with connector definitions (`connectors/` resources) that its processes invoke
> - `activiti-api-spring-integration-example` — example combining Spring Integration and the ProcessRuntime APIs
> - `activiti-api-web-example` — web application example

## How to Use These Examples

Each example includes:

1. **Summary** — Overview of the workflow and what it demonstrates
2. **Main Process** — The top-level BPMN process
3. **Sub-Processes** — Individual child processes
4. **Service Delegates** — Java implementation classes
5. **Process Extensions** — Variable mappings and configuration
6. **REST API** — Controller endpoints for triggering workflows

---

*Looking for something specific?* Check the [BPMN Reference](../bpmn/index.md) for individual element documentation, or [Best Practices](../best-practices/guide.md) for architectural guidance.
