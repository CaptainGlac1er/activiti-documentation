---
sidebar_label: Connectors
slug: /bpmn/integration/connectors
title: "Connectors"
description: Complete guide to connectors in Activiti for external system integration
---

# Connectors

**Important:** The Connector API (`org.activiti.api.process.runtime.connector.Connector` and `org.activiti.api.process.model.IntegrationContext`) belongs to the **Activiti 7/8 API layer** (`activiti-api` module), NOT the core engine (`activiti-engine` module). The core engine's `ServiceTaskParseHandler` does **not** handle connectors — it handles service tasks via `activiti:class`, `activiti:delegateExpression`, `activiti:expression`, `activiti:type` (mail, mule, camel, shell), and `operationRef` (webservice).

Connectors in the Activiti 7/8 API layer provide a **declarative way to integrate with external systems** from your BPMN processes. They enable you to call APIs, send emails, process data, and perform external operations. In core Activiti, a connector is a **Java `Connector` bean**: the service task's `implementation` attribute must name the Spring bean **exactly** (see [Creating Custom Connectors](#creating-custom-connectors)). JSON definitions describe connectors and drive the definition service and validation — they do not create beans.

## Overview

Reference a connector from a service task by naming its Spring bean in the `implementation` attribute:

```xml
<serviceTask id="processImage"
             name="Process Image"
             implementation="processImageConnector"/>
```

The engine resolves `implementation` with `applicationContext.getBean(implementation, Connector.class)` (`DefaultServiceTaskBehavior`) — the bean name must match **exactly** (case-sensitive).

> **Note:** The `"Connector Name.Action Name"` convention (e.g. `implementation="Process Image Connector.processImageActionName"`, referencing `name` fields from JSON definitions) is the **Activiti Cloud** runtime-bundle mechanism, not core resolution — see [Cloud Connectors Overview](../../../cloud/connectors/overview.md).

**Key Benefits:**
- **Declarative BPMN** - Reference integrations from service tasks via `implementation`
- **Reusable** - Define once, use across multiple processes
- **Type-Safe** - Input/output validation via JSON schema
- **Testable** - Easy to mock and test
- **Simple Syntax** - Just reference the connector bean in the `implementation` attribute

## What Are Connectors?

Connectors are **integration components** that bridge your BPMN processes with external systems. In core Activiti, each connector is a Java bean registered under the name used in the service task's `implementation` attribute; a JSON definition can describe its **actions**, inputs, and outputs, and `ConnectorDefinitionService` loads and validates those definitions from `classpath:/connectors/`.

### Connector Architecture

```mermaid
flowchart TD
    A["BPMN Process\nService Task\nimplementation = bean name"] --> C["Connector Implementation\nJava Bean"]
    C --> D["External System\nAPI, DB, etc"]
    B["Connector Definition\nJSON (definitions + validation)"] -.-> C
```

## Connector Definition Structure

### Basic Structure

Connectors are defined in **JSON files** placed in `classpath:/connectors/`:

```json
{
  "id": "unique-connector-id",
  "name": "Human-readable name",
  "description": "What this connector does",
  "actions": {
    "action-id": {
      "id": "action-id",
      "name": "action-name",
      "description": "What this action does",
      "inputs": [...],
      "outputs": [...]
    }
  }
}
```

### Required Fields

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `id` | String | | Unique identifier (used internally) |
| `name` | String | | Human-readable connector name. Activiti Cloud references actions from BPMN as `"name.action-name"`; core Activiti resolves the Spring bean named by `implementation`, not this field |
| `actions` | Object | | Map of action definitions |

### Optional Fields

| Field | Type | Description |
|-------|------|-------------|
| `description` | String | Connector description |

## Action Definitions

Each connector can define multiple **actions** (operations).

### Action Structure

```json
{
  "id": "action-id",
  "name": "action-name",
  "description": "What this action does",
  "inputs": [
    {
      "id": "input-id",
      "name": "input-name",
      "type": "string",
      "required": false,
      "description": "Input description"
    }
  ],
  "outputs": [
    {
      "id": "output-id",
      "name": "output-name",
      "type": "string",
      "description": "Output description"
    }
  ]
}
```

### Input/Output Types

Supported variable types:
- `string` - Text values
- `integer` - Whole numbers
- `long` - Large integers
- `double` - Decimal numbers
- `boolean` - True/false values
- `date` - Date/time values
- `object` - Complex objects (JSON)
- `list` - Arrays/collections

## Complete Examples

> **Note:** The `implementation` values in these examples use the `"Connector Name.Action Name"` convention of **Activiti Cloud** runtime bundles. In core Activiti, `implementation` must be the exact Spring bean name of a registered `Connector` bean (see [Using Connectors in BPMN](#using-connectors-in-bpmn)). The JSON definitions themselves are core-relevant: `ConnectorDefinitionService` loads and validates them.

### Example 1: Image Processing Connector

**Connector Definition** (`process-image.json`):

```json
{
  "id": "processImageConnectorId",
  "name": "Process Image Connector",
  "description": "Process and analyze images",
  "actions": {
    "processImageActionId": {
      "id": "processImageActionId",
      "name": "processImageActionName",
      "description": "Process an image and return approval status",
      "inputs": [
        {
          "id": "input_variable_1",
          "name": "input_variable_name_1",
          "type": "string",
          "required": false,
          "description": "First input parameter"
        },
        {
          "id": "expectedKey",
          "name": "expectedKey",
          "type": "boolean",
          "required": false,
          "description": "Expected key for validation"
        }
      ],
      "outputs": [
        {
          "id": "approved",
          "name": "approved",
          "type": "boolean",
          "description": "Whether the image was approved"
        }
      ]
    }
  }
}
```

**BPMN Usage**:

```xml
<serviceTask id="Task_1ylvdew"
             name="Process Image"
             implementation="Process Image Connector.processImageActionName"/>
```

### Example 2: Tag Image Connector

**Connector Definition** (`tag-image.json`):

```json
{
  "id": "tagImageConnectorId",
  "name": "Tag Image Connector",
  "description": "Generate tags for images using AI",
  "actions": {
    "tagImageActionId": {
      "id": "tagImageActionId",
      "name": "tagImageActionName",
      "description": "Tag an image with descriptive labels",
      "inputs": [
        {
          "id": "imageUrl",
          "name": "imageUrl",
          "type": "string",
          "required": true,
          "description": "URL or path to the image"
        },
        {
          "id": "maxTags",
          "name": "maxTags",
          "type": "integer",
          "required": false,
          "description": "Maximum number of tags to return"
        }
      ],
      "outputs": [
        {
          "id": "tags",
          "name": "tags",
          "type": "list",
          "description": "List of generated tags"
        },
        {
          "id": "processingTime",
          "name": "processingTime",
          "type": "integer",
          "description": "Time taken to process in milliseconds"
        }
      ]
    }
  }
}
```

**BPMN Usage**:

```xml
<serviceTask id="Task_0snvh02"
             name="Tag categorized Image"
             implementation="Tag Image Connector.tagImageActionName"/>
```

### Example 3: Variable Mapping Connector

**Connector Definition** (`connector-with-variable-mapping.json`):

```json
{
  "id": "variableMappingConnectorId",
  "name": "Variable Mapping Connector",
  "description": "Demonstrate variable mapping between process and connector",
  "actions": {
    "variableMappingActionId": {
      "id": "variableMappingActionId",
      "name": "variableMappingActionName",
      "description": "Map process variables to connector inputs",
      "inputs": [
        {
          "id": "input-variable-1",
          "name": "input-variable-name-1",
          "type": "string",
          "required": false
        },
        {
          "id": "input-variable-2",
          "name": "input-variable-name-2",
          "type": "integer",
          "required": false
        },
        {
          "id": "input-variable-3",
          "name": "input-variable-name-3",
          "type": "integer",
          "required": false
        }
      ],
      "outputs": [
        {
          "id": "out-variable-1",
          "name": "out-variable-name-1",
          "type": "string"
        },
        {
          "id": "out-variable-2",
          "name": "out-variable-name-2",
          "type": "integer"
        }
      ]
    }
  }
}
```

**BPMN Usage**:

```xml
<serviceTask id="serviceTask"
             implementation="Variable Mapping Connector.variableMappingActionName"/>
```

### Example 4: Meals Connector (Simple)

**Connector Definition**:

```json
{
  "id": "mealsConnectorId",
  "name": "mealsConnector",
  "description": "Simple connector for meal selection",
  "actions": {
    "mealAction": {
      "id": "mealAction",
      "name": "mealAction",
      "inputs": [],
      "outputs": [
        {
          "id": "meal",
          "name": "meal",
          "type": "string"
        },
        {
          "id": "size",
          "name": "size",
          "type": "string"
        }
      ]
    }
  }
}
```

**BPMN Usage**:

```xml
<serviceTask id="serviceTask"
             implementation="mealsConnector.mealAction"
             name="Get Meal">
   <!-- Multi-instance support -->
   <multiInstanceLoopCharacteristics
     isSequential="false"
     activiti:collection="${items}"
     activiti:elementVariable="item"/>
</serviceTask>
```

## Using Connectors in BPMN

### Basic Usage

Reference the connector in the `implementation` attribute. **In core Activiti, the value is the exact Spring bean name** of a registered `Connector` bean (case-sensitive):

```xml
<serviceTask id="task1"
             name="Task Name"
             implementation="myConnector"/>
```

The engine resolves it with `applicationContext.getBean(implementation, Connector.class)` (`DefaultServiceTaskBehavior`); if no bean carries that exact name, resolution fails with Spring's `NoSuchBeanDefinitionException`.

> **Note:** `"Connector Name.Action Name"` — the `name` fields from a JSON definition — is the **Activiti Cloud** runtime-bundle convention: the runtime bundle sets the connector type from `implementation` and routes the call to a connector application via `MQServiceTaskBehavior` and connector destination mapping. It is not how core resolves connectors — see [Cloud Connectors Overview](../../../cloud/connectors/overview.md).

### With Process Variables

Process variables are **not** automatically mapped to connector inputs by name:

```xml
<serviceTask id="processImage"
             implementation="processImageConnector"/>
```

At runtime, `ExtensionsVariablesMappingProvider.calculateInputVariables` decides what the connector receives: **without a process-extensions mapping for the activity, the connector receives its constants only** — no process variables. With an explicit `inputs` mapping, only the mapped variables (plus constants) are passed; with `mappingType: MAP_ALL_INPUTS` for the activity, **all** process variables (plus constants) are passed. See [Process Extensions](../reference/process-extensions.md) for the mapping syntax.

### Output Variables

Connector outputs are **automatically set** as process variables:

```json
"outputs": [
  {
    "id": "approved",
    "name": "approved",
    "type": "boolean"
  }
]
```

After execution, `approved` will be available as a process variable.

## Creating Custom Connectors

### Implementing the Connector Interface

```java
import org.activiti.api.process.runtime.connector.Connector;
import org.activiti.api.process.model.IntegrationContext;

public class CustomConnector implements Connector {

    @Override
    public IntegrationContext apply(IntegrationContext context) {
        // Get input variables
        String input1 = context.getInBoundVariable("input_variable_name_1", String.class);
        Boolean expectedKey = context.getInBoundVariable("expectedKey", Boolean.class);

        // Perform operation
        boolean approved = processInput(input1, expectedKey);

        // Set output variables
        context.addOutBoundVariable("approved", approved);

        return context;
    }

    private boolean processInput(String input1, Boolean expectedKey) {
        // Your business logic here
        return true;
    }
}
```

### Registering the Connector

```java
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;

@Configuration
public class ConnectorConfiguration {

    // Bean name must EXACTLY match the `implementation` attribute value in the BPMN,
    // e.g. implementation="customConnector"
    @Bean(name = "customConnector")
    public Connector customConnector() {
        return new CustomConnector();
    }
}
```

The engine resolves the connector with `applicationContext.getBean(implementation, Connector.class)` (`DefaultServiceTaskBehavior`), so the Spring bean name must **exactly equal** the `implementation` attribute string (case-sensitive). Use `@Bean(name = "...")` or `@Component("...")` to set the bean name explicitly — a plain `@Bean` defaults to the method name.

### Example: MealsConnector

```java
import org.activiti.api.process.model.IntegrationContext;
import org.activiti.api.process.runtime.connector.Connector;
import org.springframework.stereotype.Component;
import java.util.Arrays;
import java.util.List;
import java.util.concurrent.atomic.AtomicInteger;

@Component("mealsConnector")
public class MealsConnector implements Connector {

    private AtomicInteger currentMealIndex = new AtomicInteger(0);
    private List<String> meals = Arrays.asList("pizza", "pasta");
    private List<String> sizes = Arrays.asList("small", "medium");

    @Override
    public IntegrationContext apply(IntegrationContext integrationContext) {
        int remainder = currentMealIndex.getAndIncrement() % meals.size();
        integrationContext.addOutBoundVariable("meal", meals.get(remainder));
        integrationContext.addOutBoundVariable("size", sizes.get(remainder));
        return integrationContext;
    }
}
```

## Connector Configuration

### Location

Connectors are loaded from:
- **Default:** `classpath:/connectors/`
- **Custom:** Configured via `activiti.connectors.dir` property

### Spring Boot Configuration

```yaml
# application.yml
activiti:
  connectors:
    dir: classpath:/custom-connectors/  # Custom connector location
```

### Single Location Only

The `activiti.connectors.dir` property is a **single** resource path: `ConnectorDefinitionService` resolves it with `resourceLoader.getResource(connectorRoot)` and scans that location for `**.json` files. The value is **not** split on commas — a setting like `dir: classpath:/connectors/,classpath:/custom-connectors/` matches no resource, so no connector definitions are loaded at all. If you need definitions from several locations, consolidate them under one directory.

**Note:** `ConnectorDefinitionService` is auto-configured by Activiti. Only override it if you need custom behavior beyond what `activiti.connectors.dir` provides.

## Variable Mapping

### What the Connector Receives

There is **no name-based automatic mapping** of process variables to connector inputs. `ExtensionsVariablesMappingProvider.calculateInputVariables` (invoked when `DefaultServiceTaskBehavior` builds the `IntegrationContext`) determines the inputs:

1. **Inputs**: Without a process-extensions mapping for the activity, the connector receives its **constants only**. With an explicit `inputs` mapping, only the mapped variables (plus constants) are passed. With `mappingType: MAP_ALL_INPUTS` (or `MAP_ALL`), **all** process variables (plus constants) are passed. See [Process Extensions](../reference/process-extensions.md)
2. **Outputs**: Whatever the connector adds via `addOutBoundVariable(...)` is written back to the process execution after the connector completes

### Example

**Connector Definition:**
```json
{
  "inputs": [
    {
      "id": "input-variable-1",
      "name": "input-variable-name-1",
      "type": "string"
    }
  ],
  "outputs": [
    {
      "id": "out-variable-1",
      "name": "out-variable-name-1",
      "type": "string"
    }
  ]
}
```

**Process Variables Before:**
```java
Map<String, Object> variables = Map.of(
    "input-variable-name-1", "some value"  // Passed to the connector only if the activity mapping is MAP_ALL_INPUTS (or explicitly mapped)
);
```

**Process Variables After:**
```java
// Automatically set by connector
"out-variable-name-1": "result value"
```

### Expression Support

Some connectors support expressions in variable mapping:

```xml
<serviceTask id="serviceTask"
             implementation="variableMappingExpressionConnector"/>
```

## Testing Connectors

### Unit Testing

```java
@SpringBootTest
public class CustomConnectorTest {

    @Autowired
    private Connector customConnector;

    @Test
    public void testConnectorExecution() {
        // Create test context: IntegrationContext is an interface; the concrete class is
        // IntegrationContextImpl (org.activiti.api.runtime.model.impl, activiti-api-process-model-impl)
        IntegrationContextImpl context = new IntegrationContextImpl();
        context.addInBoundVariable("input_variable_name_1", "test value");
        context.addInBoundVariable("expectedKey", true);

        // Execute connector
        IntegrationContext result = customConnector.apply(context);

        // Verify outputs
        Boolean approved = result.getOutBoundVariable("approved", Boolean.class);
        assertTrue(approved);
    }
}
```

### Integration Testing

```java
@SpringBootTest
public class ProcessWithConnectorIT {

    @Autowired
    private ProcessRuntime processRuntime;

    @Test
    public void testProcessWithConnector() {
        // Start process with required variables
        ProcessInstance process = processRuntime.start(
            ProcessPayloadBuilder.start()
                .withProcessDefinitionKey("connectorProcess")
                .withVariable("input_variable_name_1", "test")
                .withVariable("expectedKey", true)
                .build()
        );

        // Process should complete automatically
        assertThat(process.getStatus()).isEqualTo(ProcessInstance.ProcessInstanceStatus.COMPLETED);

        // Verify output variables
        List<VariableInstance> variables = processRuntime.variables(
            ProcessPayloadBuilder.variables()
                .withProcessInstance(process)
                .build()
        );

        assertThat(variables)
            .extracting(VariableInstance::getName, VariableInstance::getValue)
            .containsTuple("approved", true);
    }
}
```

## Best Practices

### 1. Use Meaningful Names

```json
// GOOD
{
  "name": "Salesforce CRM Connector",
  "actions": {
    "createLeadActionId": {
      "name": "createLead"
    }
  }
}

// BAD
{
  "name": "conn1",
  "actions": {
    "act1": {
      "name": "act1"
    }
  }
}
```

### 2. Document Inputs/Outputs

```json
{
  "inputs": [
    {
      "id": "userId",
      "name": "userId",
      "type": "string",
      "required": true,
      "description": "Unique identifier for the user in the external system"
    }
  ]
}
```

### 3. Keep Actions Focused

```json
// GOOD: Single action per purpose
{
  "actions": {
    "createLead": {...},
    "updateLead": {...},
    "deleteLead": {...}
  }
}

// BAD: Multiple responsibilities in one action
{
  "actions": {
    "manageLead": {...}  // Too vague
  }
}
```

### 4. Handle Errors Gracefully

```java
public IntegrationContext apply(IntegrationContext context) {
    try {
        // Perform operation
        return context;
    } catch (Exception e) {
        // Set error output or rethrow
        context.addOutBoundVariable("error", e.getMessage());
        return context;
    }
}
```

### 5. Use Async for Long Operations

```xml
<serviceTask id="longRunningTask"
             implementation="heavyProcessingConnector"
             activiti:async="true"/>
```

## Common Pitfalls

### 1. Name Mismatch

**Problem:** Connector not found

```xml
<!-- BAD: No bean registered under this name -->
<serviceTask implementation="wrongConnector"/>

<!-- GOOD: Exact bean name match -->
<serviceTask implementation="processImageConnector"/>
```

**Solution:** Ensure `implementation` matches a registered Spring bean name **exactly** (case-sensitive). The JSON `name` field does not resolve connectors in core.

### 2. Missing Variables

**Problem:** Required input variables not provided

```json
{
  "inputs": [
    {
      "name": "requiredInput",
      "type": "string",
      "required": true
    }
  ]
}
```

**Solution:** Ensure process has all required variables before reaching the service task.

### 3. Type Mismatches

**Problem:** Variable type doesn't match connector expectation

```json
{
  "inputs": [
    {
      "name": "count",
      "type": "integer"
    }
  ]
}
```

If process variable `count` is a String, the connector may fail.

**Solution:** Ensure variable types match connector definition.

### 4. Connector Not Loaded

**Problem:** No `Connector` bean is registered under the `implementation` name

**Solutions:**
- Ensure the connector Java bean is registered and its name matches `implementation` exactly
- Restart application after adding new connector

JSON definition loading is a separate failure mode; verify the file is in `classpath:/connectors/` and check `activiti.connectors.dir` when troubleshooting definitions.

## Troubleshooting

### Connector Not Found

**Error:** No Spring bean found for the `implementation` value (`NoSuchBeanDefinitionException`)

**Causes:**
1. No `Connector` bean registered under that name
2. Bean name differs from `implementation` (case-sensitive)

**Solutions:**
- Register a `Connector` bean whose name equals the `implementation` value exactly
- Check the bean name and registration

JSON definition loading is separate; a missing JSON definition does not cause this `NoSuchBeanDefinitionException`.

### Cloud action routing

Core Activiti invokes the resolved `Connector` bean directly and does not resolve JSON action names. The `"Connector Name.Action Name"` convention belongs to Activiti Cloud's runtime-bundle routing; see [Cloud Connectors Overview](../../../cloud/connectors/overview.md) for Cloud-specific action troubleshooting.

### Variable Mapping Issues

**Problem:** Input variables not passed correctly

**Solutions:**
- Ensure process variable names match connector input `name` fields exactly
- Check variable types are compatible
- Verify variables exist before service task execution

### Performance Issues

**Problem:** Connector execution is slow

**Solutions:**
- Use `activiti:async="true"` for long-running operations
- Add timeouts to external calls
- Implement caching where appropriate
- Optimize connector Java implementation

## Related Documentation

- [Service Task](../elements/service-task.md) - Using connectors in service tasks
- [Integration Patterns](../integration/index.md) - Other integration approaches
- [Variables](../reference/variables.md) - Variable mapping and scope
- [Async Execution](../reference/async-execution.md) - Background processing
- [Cloud Connectors Overview](../../../cloud/connectors/overview.md) - The `"name.action"` connector convention in Activiti Cloud

---
