---
slug: /changelog/next
title: "9.1.0 (unreleased)"
sidebar_label: "9.1.0 (unreleased)"
description: "Changes currently staged on the Activiti develop branch for the next release (9.1.0), including the Spring Boot 4.0.9 and Jackson 3 upgrades, error-boundary output mapping, service task type mappings, and the nextTask API."
---

# Version 9.1.0 (unreleased)

The changes below are currently staged on the `develop` branch for the next release, version `9.1.0`. This page is a point-in-time snapshot — **last checked at commit `dab057e072` (2026-12-02)** — and the final release content may differ.

## Breaking Changes & Mitigations

- **Spring Boot 4.0 baseline** — the platform moves from Spring Boot 3.5 to the 4.0.x line (currently 4.0.9). Tomcat and Spring Framework versions now follow the Spring Boot 4.0.9 BOM; the temporary Tomcat 11.0.27 and Spring Framework 7.0.9 pins (added for CVE-2026-47884 / CVE-2026-47890) were removed once 4.0.9 superseded them. **Mitigation:** Spring Boot 4 is a major framework upgrade — review the Spring Boot 3 to 4 migration guide, align your own dependencies, and run a full test pass before upgrading.
- **Jackson 3 for JSON variables** — the `tools.jackson` (Jackson 3) BOM is introduced and existing JSON variables are updated to reference Jackson 3 types. **Mitigation:** if your application code reads or writes process JSON variables directly, make sure it is compatible with the Jackson 3 type system.
- **Maven artifacts are Cloudsmith-only** — Activiti artifacts are published to and consumed from Cloudsmith; Nexus publishing has stopped (AAE-55031, AAE-55511). **Mitigation:** if you consume pre-release or snapshot artifacts, point your build at the Cloudsmith repositories (`https://dl.cloudsmith.io/basic/hyland/activiti-releases/maven/` and `https://dl.cloudsmith.io/basic/hyland/activiti-snapshots/maven/`).
- **`Task.isAllowSelfService()` returns a nullable `Boolean`** — an undefined `allowSelfService` in the assignment definition now yields `null` instead of `false` (AAE-52556). **Mitigation:** code that unboxes the result can now hit a `NullPointerException`; treat `null` as "not specified".
- **Database schema changes** — PostgreSQL id columns move from `serial` to `bigserial`, task queries use explicit columns to avoid cached-plan errors during rolling deployments, and the `ACT_RU_IDENTITYLINK` index creation was corrected; an invalid `column` keyword was removed from the Oracle script. **Mitigation:** apply the standard upgrade procedure; the schema scripts ship with the engine, but validate upgrades on a staging database first.
- **Exclusive gateway validation is configurable** — gateway outgoing flows with missing conditions are now reported with configurable error/warning behavior instead of a fixed severity. **Mitigation:** review validation configuration if your deployments previously failed (or were blocked) on missing gateway conditions.

## New Features

- **Error boundary event output mappings** (AAE-53163, AAE-56659) — a `mappings` entry keyed by a boundary event's id is applied when that boundary catches an error. The engine sets a transient `error` variable holding a JSON error context — `errorId`, `errorCode`, `errorName`, `attachedToRef`, plus `sourceElementKey` and `sourceProcessDefinitionKey` (where the error originated, e.g. inside a called process) — which output mappings can read. Covers interrupting and non-interrupting boundaries, catch-all boundaries, error event subprocesses, multi-instance call activities, and parent↔child error propagation:

  ```json
  {
    "mappings": {
      "errorBoundary_1": {
        "outputs": {
          "codeError": { "type": "variable", "value": "error" }
        }
      }
    }
  }
  ```

- **Service task type mappings** (AAE-53304) — the process extension JSON model gains a `serviceTaskTypes` map (element id → free-form type string, e.g. `"Rest Connector: GET"`). The type is exposed to connectors and delegates through `IntegrationContext.getServiceTaskType()`, so one connector implementation can dispatch per service task:

  ```json
  {
    "serviceTaskTypes": {
      "restConnector_1": "Rest Connector: GET"
    }
  }
  ```

- **`nextTask` API** — `TaskRuntime.nextTask(TaskIdentificationStrategy)` returns the next available task for the authenticated user, claiming it before returning (strategy `CLAIM_BEFORE_OPEN_OLDEST_FIRST` checks assigned tasks first, then tries to claim candidates). Returns `null` when no task is available.
- **Task assignment for candidate group members** (AAE-52557) — `TaskRuntime.assign(...)` now accepts an assignee who is a candidate user *or* a member of one of the task's candidate groups.
- **`allowSelfService` end-to-end** (AAE-51197, AAE-52556) — the assignment definition in the process extension JSON accepts an `allowSelfService` flag, and task query results expose it via `Task.isAllowSelfService()` (nullable `Boolean`; `null` means "not specified").
- **Task list sorting** — task queries accept an `Order` in the `Pageable` (currently by `createdDate`), enabling sorted task lists.
- **Multi-instance call activity variable mapping** — output mapping for multi-instance call activities, plus category-based automatic mapping of element variables (which also fixes collection element variables leaking into the result collection).
- **JSON Patch output mappings with array indexes** (AAE-53184) — `jsonPatch` outputs can now target array elements by index (`/documents/0`, with variables allowed in the path), append with `-`, and auto-create arrays for uninitialized targets.
- **Idempotent self-claim** — claiming a task that the current user already holds no longer fails.
- **Runtime additions** — linked process instance id and type are accepted on `StartProcessPayload` (user and admin runtimes) and exposed on `ProcessStartedEvent` / `ActivitiProcessStartedEvent`; `commandId` included in engine events; process instance id set on task candidate audit events; and querying support for `IntegrationContext`.
- **Create-then-start with linking** (AAE-51039) — a new `RuntimeService.startCreatedProcessInstance(ProcessInstance, Map, String linkedProcessInstanceId, String linkedProcessInstanceType)` overload lets the create-then-start path record a linked process relationship too.
- **Process definition lookup by exact id** — `ProcessAdminRuntime.processDefinition(...)` now resolves an exact process definition id (any version) before falling back to the key-based lookup on the latest deployment.

## Bug Fixes

- Starting a process no longer fails type validation for payload variables that the start event's output mappings replace (AAE-51998). The invalid-variable-name error message is now `Variable name is not valid: {0}`.
- Fixed an infinite loop when a multi-instance `elementIndexVariable` collides with mapped or output variables (AAE-52368).
- Task queries combining `taskAssigneeLike` with `or()` returned wrong results (AAE-51133).
- Output mapping expression errors now name the offending variables — never their values — and mention the target activity (AAE-51268).
- Unresolvable `${...}` expressions caused by missing variables no longer log WARN spam; the missing-property case logs at DEBUG (AAE-56383).
- Null variable validation fix (AAE-49428) and null check in the `IntegrationContextImpl` copy constructor (AAE-47842).
- Deletion of process instances with duplicate variables no longer fails (AAE-38661).
- Enhanced exception messaging when a gateway condition evaluation fails (AAE-41937).
- Sorted flush order to prevent deadlocks (AAE-42043).
- Corrected index creation for `ACT_RU_IDENTITYLINK` (AAE-48490).

## Performance

- Expression resolver pattern matching allocates less memory for large expressions (AAE-52162).
- Large JSON variables no longer allocate full serialized copies for type selection — a `CountingWriter` estimates the serialized size instead (AAE-52162).

## Use Cases

### Picking up the next task in a worklist

`nextTask` removes the need to query, filter, and manually claim tasks when a worker simply wants "whatever is next for me":

```java
import org.activiti.api.task.model.Task;
import org.activiti.api.task.runtime.TaskIdentificationStrategy;
import org.activiti.api.task.runtime.TaskRuntime;

Task task = taskRuntime.nextTask(TaskIdentificationStrategy.CLAIM_BEFORE_OPEN_OLDEST_FIRST);
```

The strategy checks the user's assigned tasks first (oldest first), then inspects candidate tasks and attempts to claim them, skipping tasks that were claimed by someone else in the meantime. It requires an authenticated user and returns `null` when nothing is available. Use this for claim-based worklists instead of `tasks(...)` + `claim(...)`.

### Sorted task lists

Task queries now accept an order, so worklists can be rendered oldest-first or newest-first without post-processing:

```java
import org.activiti.api.runtime.shared.query.Order;
import org.activiti.api.runtime.shared.query.Pageable;
import org.activiti.api.task.model.payloads.GetTasksPayload;
import org.activiti.api.task.runtime.TaskRuntime;

Pageable pageable = Pageable.of(0, 50, Order.by("createdDate", Order.Direction.ASC));
var oldestFirst = taskRuntime.tasks(pageable, new GetTasksPayload());
```

Note that currently only `createdDate` is mapped to a sortable engine field (case-insensitive); other properties are silently ignored.

### Mapping caught error details to process variables

When an error boundary catches an error, its output mappings can copy the error context into process variables for downstream logging, compensation decisions, or user-facing errors:

```json
{
  "mappings": {
    "errorBoundary_1": {
      "outputs": {
        "failedStep": { "type": "variable", "value": "error" }
      }
    }
  }
}
```

The `error` variable contains the JSON error context: `errorId`, `errorCode`, `errorName`, `attachedToRef` (the element that threw), and `sourceElementKey` / `sourceProcessDefinitionKey` (where the error originated — useful when the error crossed a call activity boundary). The variable is transient: it lives only for the duration of the boundary's continuation.

### Correlating events from a single command with `commandId`

Every engine event now carries a `commandId` — a stable identifier that groups all events produced within the same engine command (one `CommandContext` / transaction). All events fired during a single API call such as `startProcessInstanceByKey` share the same id; events fired outside a command context (for example during engine startup) have `null`. Use it to correlate event streams in logs and traces, or to deduplicate and batch events per command:

```java
import org.activiti.engine.RuntimeService;
import org.activiti.engine.delegate.event.ActivitiEvent;
import org.activiti.engine.delegate.event.ActivitiEventListener;

runtimeService.addEventListener(new ActivitiEventListener() {
    @Override
    public void onEvent(ActivitiEvent event) {
        System.out.printf("type=%s commandId=%s%n", event.getType(), event.getCommandId());
    }

    @Override
    public boolean isFailOnException() {
        return false;
    }
});
```

Note that `commandId` is exposed on the engine-level `ActivitiEvent`, so subscribe with `RuntimeService.addEventListener(...)` (the `RuntimeService` bean) rather than on the converted `BPMN*Event` payloads.

### Linking a started process to a related instance

Starting a process now records a reference to a related (for example parent) process instance. When one process spawns another — an order process starting a fulfillment process, say — record the relationship at start time so the two instances can be correlated later:

```java
import org.activiti.api.process.model.ProcessInstance;
import org.activiti.api.process.model.builders.StartProcessPayloadBuilder;
import org.activiti.api.process.runtime.ProcessRuntime;

ProcessInstance fulfillment = processRuntime.start(
    new StartProcessPayloadBuilder()
        .withProcessDefinitionKey("fulfillment-process")
        .withLinkedProcessInstanceId(orderInstanceId)
        .withLinkedProcessInstanceType("order")
        .build()
);
```

The linked id and type set on the payload are propagated onto the engine process instance by `ProcessRuntime.start(StartProcessPayload)` (and by `ProcessAdminRuntime` for admin starts). They are exposed on the `ProcessStartedEvent` / `ActivitiProcessStartedEvent` payloads; the public `ProcessInstance` result model does not yet expose getters for them. The create-then-start flow supports linking too, via `RuntimeService.startCreatedProcessInstance(processInstance, variables, linkedProcessInstanceId, linkedProcessInstanceType)`.

### Correlating task candidate changes to a process instance

Task candidate user/group added/removed events now carry `processInstanceId` (and `processDefinitionId`), so audit and monitoring listeners can attribute candidate changes to a specific instance without a database lookup:

```java
import org.activiti.api.task.runtime.events.TaskCandidateUserAddedEvent;
import org.activiti.api.task.runtime.events.listener.TaskRuntimeEventListener;
import org.springframework.stereotype.Component;

@Component
public class CandidateAuditListener implements TaskRuntimeEventListener<TaskCandidateUserAddedEvent> {

    @Override
    public void onEvent(TaskCandidateUserAddedEvent event) {
        System.out.printf("process=%s task=%s user=%s%n",
            event.getProcessInstanceId(), event.getEntity().getTaskId(), event.getEntity().getUserId());
    }
}
```

## Related Links

- [GitHub repository](https://github.com/Activiti/Activiti)
- [Previous release: 9.0.0](./v9-0-0.md)
