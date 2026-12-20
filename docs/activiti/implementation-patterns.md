---
sidebar_label: Implementation Patterns
slug: /implementation-patterns
title: "Implementation Patterns & Architecture Guide"
description: "Comprehensive guide to architectural patterns, integration strategies, and implementation approaches for Activiti workflow solutions."
---

# Implementation Patterns & Architecture Guide

**Community-Maintained Guide**

This guide provides proven implementation patterns with architectural diagrams, code examples, and decision frameworks to help you design robust workflow automation solutions.

> **Note:** This is community-contributed documentation and is not officially maintained by the Activiti team. For official documentation, please refer to the Activiti project repositories.

## Table of Contents

- [Architecture Patterns](#architecture-patterns)
- [Integration Patterns](#integration-patterns)
- [Event Handling Patterns](#event-handling-patterns)
- [Security Patterns](#security-patterns)
- [Deployment Patterns](#deployment-patterns)
- [Decision Frameworks](#decision-framework)

---

## Architecture Patterns

### 1. Monolithic Architecture

**Description:** All components (business logic, workflow engine, data access) reside in a single application deployment unit.

**Architecture Diagram:**
```mermaid
flowchart TD
    subgraph Monolith["Monolithic Application"]
        Controller["Controller<br>Layer"]
        Service["Service<br>Layer"]
        Activiti["Activiti Runtime<br>(Embedded)"]
        
        subgraph Database["Database Layer<br>(App + Activiti DB)"]
        end
    end
    
    Controller --> Service
    Service --> Activiti
    Activiti --> Database
    Service --> Database
```

**Implementation:**
```java
@SpringBootApplication
public class MonolithicWorkflowApp {
    public static void main(String[] args) {
        SpringApplication.run(MonolithicWorkflowApp.class, args);
    }
}

@Configuration
public class ActivitiConfig {
    @Bean
    public ProcessEngineConfiguration processEngineConfiguration() {
        ProcessEngineConfigurationImpl config = new SpringProcessEngineConfiguration();
        config.setDataSource(dataSource());
        config.setDatabaseSchemaUpdate(ProcessEngineConfiguration.DB_SCHEMA_UPDATE_TRUE);
        return config;
    }
}
```

> **Note:** The Spring Boot starter already provides the engine bean via `ProcessEngineAutoConfiguration` — define it yourself only for custom setups.

**Pros:**
- Simple to develop and deploy
- No network latency between components
- Easier transaction management
- Single codebase to maintain
- Good for small to medium applications

**Cons:**
- ❌ Tight coupling between layers
- ❌ Harder to scale individual components
- ❌ Database can become a bottleneck
- ❌ Limited technology choices
- ❌ Not suitable for microservices architecture

**Best For:**
- Small to medium applications (< 10 team members)
- Teams with limited DevOps resources
- Applications with simple workflow needs
- Prototypes and MVPs
- Internal tools with predictable load

---

### 2. Microservices Architecture

**Diagram:**
```mermaid
flowchart TD
    Gateway["API Gateway / Load Balancer"]
    
    subgraph Services["Microservices"]
        Order["Order Service<br>(Business)"]
        Task["Task Service<br>(Workflow)"]
    end
    
    subgraph MessageBroker["Message Broker<br>(Kafka/RabbitMQ)"]
    end
    
    subgraph ProcessEngine["Process Engine<br>(External)<br>Database"]
    end
    
    Gateway --> Order
    Gateway --> Task
    Order --> MessageBroker
    Task --> MessageBroker
    MessageBroker --> ProcessEngine
```

**Implementation:**
```java
// Order Service
@Service
public class OrderService {
    @Autowired
    private KafkaTemplate<String, Object> kafkaTemplate;
    
    public void createOrder(Order order) {
        // Save order
        orderRepository.save(order);
        
        // Publish event to start workflow
        kafkaTemplate.send("order-events", "ORDER_CREATED", order);
    }
}

// Task Service
@Service
public class WorkflowService {
    @Autowired
    private ProcessRuntime processRuntime;
    
    @KafkaListener(topics = "order-events")
    public void handleOrderEvent(Order order) {
        processRuntime.start(
            ProcessPayloadBuilder.start()
                .withProcessDefinitionKey("orderProcess")
                .withVariable("orderId", order.getId())
                .build()
        );
    }
}
```

**Pros:**
Independent scaling of services
Technology agnostic
Better fault isolation
Easier to maintain and test
Supports distributed teams

**Cons:**
❌ Complex deployment and operations
❌ Network latency between services
❌ Distributed transaction challenges
❌ Requires robust monitoring
❌ Higher infrastructure costs

**Best For:**
- Large-scale applications
- Teams with DevOps expertise
- Complex business processes
- Multi-tenant SaaS applications

---

### 3. Hybrid Architecture

**Diagram:**
```mermaid
flowchart TD
    subgraph MainApp["Main Application"]
        Business["Business Logic Layer<br>(Controllers, Services, Domain Models)"]
        
        subgraph Workflow["Workflow Service (Embedded)"]
            Activiti["Activiti Runtime & Engine"]
        end
    end
    
    subgraph External["External Systems<br>(Email, Notifications, Integrations)"]
    end
    
    Business -->|REST/gRPC| Workflow
    Workflow -->|Message Queue| External
```

**Implementation:**
```java
// Main application with embedded workflow
@SpringBootApplication
public class HybridWorkflowApp {
    public static void main(String[] args) {
        SpringApplication.run(HybridWorkflowApp.class, args);
    }
}

// External integration via events
@Component
public class ExternalIntegrationListener implements ProcessRuntimeEventListener<ProcessCompletedEvent> {
    
    @Autowired
    private RabbitTemplate rabbitTemplate;
    
    @Override
    public void onEvent(ProcessCompletedEvent event) {
        ProcessInstance process = event.getEntity();
        
        // Send to external system
        rabbitTemplate.convertAndSend(
            "process-completion",
            Map.of(
                "processId", process.getId(),
                "businessKey", process.getBusinessKey(),
                "timestamp", System.currentTimeMillis()
            )
        );
    }
}
```

**Pros:**
Balance between simplicity and flexibility
Workflow logic separated but co-located
Easier than full microservices
Good performance for most use cases
Simplified transaction management

**Cons:**
❌ Still some coupling between layers
❌ Scaling limitations
❌ May require refactoring for growth
❌ Not fully distributed

**Best For:**
- Medium to large applications
- Teams transitioning to microservices
- Applications with clear workflow boundaries
- Cost-conscious organizations

---

## Integration Patterns

### 1. Synchronous Integration

**Diagram:**
```mermaid
flowchart TD
    Request["Client Request"]
    Controller["Controller"]
    Service["Service<br>(Blocking)"]
    Runtime["Process<br>Runtime"]
    Response["Response"]
    
    Request --> Controller
    Controller --> Service
    Service --> Runtime
    Runtime --> Response
```

**Implementation:**
```java
@RestController
public class SyncProcessController {
    
    @Autowired
    private ProcessRuntime processRuntime;
    
    @PostMapping("/process/start")
    public ResponseEntity<ProcessInstance> startProcess(
            @RequestBody StartProcessRequest request) {
        
        // Synchronous call - blocks until process starts
        ProcessInstance instance = processRuntime.start(
            ProcessPayloadBuilder.start()
                .withProcessDefinitionKey(request.getProcessKey())
                .withVariables(request.getVariables())
                .build()
        );
        
        return ResponseEntity.ok(instance);
    }
}
```

**Pros:**
Simple to implement
Immediate feedback
Easier error handling
Good for real-time operations

**Cons:**
❌ Blocks threads
❌ Poor scalability
❌ Timeout issues
❌ Not suitable for long operations

**Best For:**
- Quick operations (< 1 second)
- User-facing real-time actions
- Simple workflows
- Low-volume systems

---

### 2. Asynchronous Integration

**Diagram:**
```mermaid
flowchart TD
    Request["Client Request"]
    
    subgraph ControllerLayer["Controller Layer"]
        Controller["Controller"]
        Producer["Message<br>Producer"]
    end
    
    subgraph Queue["Message Queue"]
    end
    
    subgraph Worker["Worker Layer"]
        Consumer["Consumer<br>(Worker)"]
        Runtime["Process<br>Runtime"]
    end
    
    Request --> Controller
    Controller --> Producer
    Producer --> Queue
    Queue --> Consumer
    Consumer --> Runtime
```

**Implementation:**
```java
@Service
public class AsyncProcessService {
    
    @Autowired
    private KafkaTemplate<String, StartProcessRequest> kafkaTemplate;
    
    @Async
    public CompletableFuture<ProcessInstance> startProcessAsync(
            StartProcessRequest request) {
        
        CompletableFuture<ProcessInstance> future = new CompletableFuture<>();
        
        kafkaTemplate.send("process-start-requests", request)
            .whenComplete((result, ex) -> {
                if (ex == null) {
                    // Process will be started by consumer
                    future.complete(createPlaceholderInstance());
                } else {
                    future.completeExceptionally(ex);
                }
            });
        
        return future;
    }
}

@Component
public class ProcessStartConsumer {
    
    @Autowired
    private ProcessRuntime processRuntime;
    
    @KafkaListener(topics = "process-start-requests")
    public void consume(StartProcessRequest request) {
        ProcessInstance instance = processRuntime.start(
            ProcessPayloadBuilder.start()
                .withProcessDefinitionKey(request.getProcessKey())
                .withVariables(request.getVariables())
                .build()
        );
        
        // Notify client via callback or status check
        notifyClient(instance.getId());
    }
}
```

**Pros:**
Better scalability
Non-blocking
Handles high volume
Decouples systems

**Cons:**
❌ More complex
❌ eventual consistency
❌ Requires message broker
❌ Harder to debug

**Best For:**
- High-volume systems
- Long-running processes
- Batch operations
- Event-driven architectures

---

### 3. Event-Driven Integration

**Diagram:**
```mermaid
flowchart LR
    ServiceA["Service A"]
    EventBus["Event Bus"]
    ServiceB["Service B"]
    Workflow["Workflow Service<br>Listens to events"]
    
    ServiceA --> EventBus
    ServiceB --> EventBus
    EventBus --> Workflow
```

**Implementation:**
```java
@Component
public class EventDrivenWorkflowService {
    
    @EventListener
    public void onOrderCreated(OrderCreatedEvent event) {
        startOrderProcess(event.getOrder());
    }
    
    @EventListener
    public void onPaymentReceived(PaymentReceivedEvent event) {
        completePaymentTask(event.getPaymentId());
    }
    
    @EventListener
    public void onInventoryUpdated(InventoryUpdatedEvent event) {
        updateProcessVariable(event.getOrderId(), "inventory", event.getStock());
    }
    
    private void startOrderProcess(Order order) {
        // ProcessStartedEvent is fired by the engine itself; it cannot be published from application code
        processRuntime.start(
            ProcessPayloadBuilder.start()
                .withProcessDefinitionKey("orderProcess")
                .withVariable("order", order)
                .build()
        );
    }
}
```

**Pros:**
Highly decoupled
Scalable
Flexible
Supports complex workflows

**Cons:**
❌ Complex debugging
❌ Event ordering challenges
❌ Requires event infrastructure
❌ Potential data inconsistency

**Best For:**
- Complex business processes
- Multi-system integrations
- Real-time event processing
- Microservices ecosystems

---

## Event Handling Patterns

### 1. Synchronous Event Handling

**Diagram:**
```mermaid
flowchart TD
    Trigger["Event Trigger"]
    Listener["Listener<br>(Sync)"]
    Logic["Business<br>Logic"]
    Return["Return"]
    
    Trigger --> Listener
    Listener --> Logic
    Logic --> Return
```

**Implementation:**
```java
@Component
public class SyncEventListener implements ProcessEventListener<ProcessCompletedEvent> {
    
    @Override
    public void onEvent(ProcessCompletedEvent event) {
        ProcessInstance process = event.getEntity();
        
        // Synchronous processing - blocks event thread
        updateDatabase(process);
        sendEmail(process);
        generateReport(process);
        
        log.info("Event processed synchronously");
    }
    
}
```

**Pros:**
Simple implementation
Immediate processing
Easier transaction management
Good for critical events

**Cons:**
❌ Blocks event processing
❌ Poor performance under load
❌ Can cause timeouts
❌ Not suitable for heavy operations

---

### 2. Asynchronous Event Handling

**Diagram:**
```mermaid
flowchart TD
    Trigger["Event Trigger"]
    
    subgraph AsyncLayer["Async Layer"]
        Listener["Listener<br>(Async)"]
        Executor["Task<br>Executor"]
    end
    
    subgraph Logic["Business Logic"]
    end
    
    Trigger --> Listener
    Listener --> Executor
    Executor --> Logic
```

**Implementation:**
```java
@Component
public class AsyncEventListener implements ProcessEventListener<ProcessCompletedEvent> {
    
    @Autowired
    private TaskExecutor taskExecutor;
    
    @Override
    public void onEvent(ProcessCompletedEvent event) {
        ProcessInstance process = event.getEntity();
        
        // Asynchronous processing - doesn't block event thread
        taskExecutor.execute(() -> {
            try {
                updateDatabase(process);
                sendEmail(process);
                generateReport(process);
                log.info("Event processed asynchronously");
            } catch (Exception e) {
                log.error("Error processing event", e);
                // Handle error - retry, dead letter queue, etc.
            }
        });
    }
}
```

**Pros:**
Non-blocking
Better performance
Handles heavy operations
Improves scalability

**Cons:**
❌ More complex error handling
❌ Event ordering not guaranteed
❌ Requires thread management
❌ Harder to test

---

### 3. Event Sourcing Pattern

**Diagram:**
```mermaid
flowchart LR
    Commands["Commands"]
    Process["Process<br>Execution"]
    Events["Events<br>Store"]
    Projections["Projections<br>(Read Model)"]
    
    Commands --> Process
    Process --> Events
    Events --> Projections
```

**Implementation:**
```java
@Entity
@Table(name = "process_events")
@Builder
public class ProcessEvent {
    @Id
    private String eventId;
    
    private String processInstanceId;
    private String eventType;
    private Instant timestamp;
    private JsonNode data;
    
    // Getters and setters
}

@Service
public class EventSourcingService implements ProcessRuntimeEventListener<ProcessStartedEvent> {
    
    @Autowired
    private ProcessEventRepository eventRepository;
    
    // One typed listener per event type; register additional beans for the
    // other ProcessRuntimeEvent types you want to persist.
    @Override
    public void onEvent(ProcessStartedEvent event) {
        ProcessEvent processEvent = ProcessEvent.builder()
            .eventId(UUID.randomUUID().toString())
            .processInstanceId(event.getProcessInstanceId())
            .eventType(event.getEventType().name())
            .timestamp(Instant.now())
            .data(objectMapper.valueToTree(event.getEntity()))
            .build();
        
        eventRepository.save(processEvent);
    }
    
    public List<ProcessEvent> getProcessHistory(String processInstanceId) {
        return eventRepository.findByProcessInstanceIdOrderByTimestamp(processInstanceId);
    }
}
```

**Pros:**
Complete audit trail
Can reconstruct state
Supports time travel debugging
Good for compliance

**Cons:**
❌ Complex implementation
❌ Storage overhead
❌ Query complexity
❌ Learning curve

---

## Security Patterns

### 1. Role-Based Access Control (RBAC)

**Diagram:**
```mermaid
flowchart TD
    User["User"]
    Roles["Roles<br>(Admin, User, etc)"]
    Permissions["Permissions<br>- Start Process<br>- Complete Task<br>- Delete"]
    
    User --> Roles
    Roles --> Permissions
```

**Implementation:**
```java
@Service
public class RBACSecurityService {
    
    public boolean canStartProcess(String userId, String processKey) {
        List<String> roles = getUserRoles(userId);
        
        return roles.contains("PROCESS_STARTER") || 
               roles.contains("ADMIN") ||
               hasProcessPermission(userId, processKey, "START");
    }
    
    public boolean canCompleteTask(String userId, String taskId) {
        Task task = taskRuntime.task(taskId);
        
        // Check if user is assignee
        if (task.getAssignee().equals(userId)) {
            return true;
        }
        
        // Check if user is in candidate groups
        List<String> userGroups = getUserGroups(userId);
        if (task.getCandidateGroups().stream().anyMatch(userGroups::contains)) {
            return true;
        }
        
        // Check admin role
        return hasRole(userId, "ADMIN");
    }
}
```

**Pros:**
Simple to understand
Easy to implement
Good for most use cases
Well-established pattern

**Cons:**
❌ Can become complex with many roles
❌ Role explosion possible
❌ Not fine-grained enough for some cases

---

### 2. Attribute-Based Access Control (ABAC)

**Diagram:**
```mermaid
flowchart TD
    User["User<br>Attributes"]
    Resource["Resource<br>Attributes"]
    Action["Action<br>Attributes"]
    
    Policy["Policy<br>Engine"]
    
    Decision["Allow/Deny"]
    
    User --> Policy
    Resource --> Policy
    Action --> Policy
    Policy --> Decision
```

**Implementation:**
```java
@Service
public class ABACSecurityService {
    
    @Autowired
    private ProcessRuntime processRuntime;
    
    public boolean evaluateAccess(String userId, String taskId, String action) {
        User user = getUser(userId);
        Task task = getTask(taskId);
        
        // Policy: User can complete task if:
        // 1. User is assignee OR
        // 2. User has the required skill (process variable) AND task priority is low OR
        // 3. User is manager of task owner
        
        boolean isAssignee = task.getAssignee().equals(userId);
        String requiredSkill = processRuntime.variables(
            ProcessPayloadBuilder.variables()
                .withProcessInstanceId(task.getProcessInstanceId())
                .build())
            .stream()
            .filter(variable -> "requiredSkill".equals(variable.getName()))
            .findFirst()
            .map(VariableInstance::getValue)
            .orElse(null);
        boolean hasSkill = requiredSkill != null && user.getSkills().contains(requiredSkill);
        boolean lowPriority = task.getPriority() < 50;
        boolean isManager = isManagerOf(user, task.getOwner());
        
        return isAssignee || 
               (hasSkill && lowPriority) || 
               isManager;
    }
}
```

**Pros:**
Very flexible
Fine-grained control
Context-aware
Scalable permissions

**Cons:**
❌ Complex to implement
❌ Performance overhead
❌ Harder to debug
❌ Requires policy management

---

## Deployment Patterns

### 1. Single Instance Deployment

**Diagram:**
```mermaid
flowchart TD
    subgraph AppServer["Application Server"]
        subgraph Activiti["Embedded Activiti Engine"]
            Database["Database<br>(Shared)"]
        end
    end
```

**Configuration:**
```yaml
spring:
  profiles:
    active: single-instance
  activiti:
    async-executor-activate: true
    async-executor:
      core-pool-size: 10

server:
  port: 8080
```

**Pros:**
Simple setup
No distributed complexity
Easy debugging
Low infrastructure cost

**Cons:**
❌ Single point of failure
❌ Limited scalability
❌ No high availability
❌ Not suitable for production at scale

---

### 2. Clustered Deployment

**Diagram:**
```mermaid
flowchart TD
    LB["Load Balancer"]
    
    subgraph Nodes["Application Nodes"]
        Node1["Node 1<br>Activiti"]
        Node2["Node 2<br>Activiti"]
        Node3["Node 3<br>Activiti"]
    end
    
    Database["Database<br>(Shared)"]
    
    LB --> Node1
    LB --> Node2
    LB --> Node3
    Node1 --> Database
    Node2 --> Database
    Node3 --> Database
```

**Configuration:**
```yaml
spring:
  activiti:
    async-executor-activate: true
    async-executor:
      core-pool-size: 20
    history-level: FULL
```

**Pros:**
High availability
Horizontal scaling
Load distribution
Fault tolerance

**Cons:**
❌ Complex setup
❌ Requires shared database
❌ Potential race conditions
❌ Higher infrastructure cost

---

## Comparison Matrix

### Architecture Comparison

| Feature | Monolithic | Microservices | Hybrid |
|---------|-----------|---------------|--------|
| Complexity | Low | High | Medium |
| Scalability | Limited | Excellent | Good |
| Deployment | Simple | Complex | Moderate |
| Maintenance | Easy | Hard | Moderate |
| Performance | Good | Variable | Good |
| Cost | Low | High | Medium |
| Team Size | Small | Large | Medium |
| Time to Market | Fast | Slow | Moderate |

### Integration Comparison

| Feature | Synchronous | Asynchronous | Event-Driven |
|---------|-------------|--------------|--------------|
| Latency | Low | Medium | Low |
| Throughput | Low | High | High |
| Complexity | Low | Medium | High |
| Reliability | High | Medium | Medium |
| Debugging | Easy | Hard | Very Hard |
| Consistency | Strong | Eventual | Eventual |

### Event Handling Comparison

| Feature | Sync Listener | Async Listener | Event Sourcing |
|---------|---------------|----------------|----------------|
| Performance | Poor | Good | Medium |
| Complexity | Low | Medium | High |
| Audit Trail | No | Limited | Complete |
| State Recovery | No | No | Yes |
| Storage | Minimal | Minimal | High |

---

## Decision Framework

### Choosing Architecture

```mermaid
flowchart TD
    Decision1{"Is your team<br>&lt; 10 people?"}
    Decision2{"Is process<br>complexity high?"}
    
    Monolithic["Monolithic"]
    Microservices["Microservices"]
    Hybrid["Hybrid"]
    
    Decision1 -->|Yes| Monolithic
    Decision1 -->|No| Decision2
    Decision2 -->|Yes| Microservices
    Decision2 -->|No| Hybrid
```

### Choosing Integration Pattern

```mermaid
flowchart TD
    Decision1{"Is response time<br>critical &lt; 1s?"}
    Decision2{"Is volume high<br>&gt; 1000 req/min?"}
    Decision3{"Are there<br>multiple systems?"}
    
    Sync["Synchronous"]
    Async["Asynchronous"]
    EventDriven["Event-Driven"]
    
    Decision1 -->|Yes| Sync
    Decision1 -->|No| Decision2
    Decision2 -->|Yes| Async
    Decision2 -->|No| Decision3
    Decision3 -->|Yes| EventDriven
    Decision3 -->|No| Sync
```

### Choosing Security Pattern

```mermaid
flowchart TD
    Decision1{"Are permissions<br>simple (roles only)?"}
    Decision2{"Do you need<br>context-aware access?"}
    
    RBAC["RBAC"]
    ABAC["ABAC"]
    
    Decision1 -->|Yes| RBAC
    Decision1 -->|No| Decision2
    Decision2 -->|Yes| ABAC
    Decision2 -->|No| RBAC
```

---

## Recommendations by Use Case

### E-Commerce Order Processing
- **Architecture:** Hybrid
- **Integration:** Event-Driven
- **Event Handling:** Async Listener
- **Security:** RBAC
- **Deployment:** Clustered

### HR Onboarding Workflow
- **Architecture:** Monolithic
- **Integration:** Synchronous
- **Event Handling:** Sync Listener
- **Security:** RBAC
- **Deployment:** Single Instance

### Insurance Claims Processing
- **Architecture:** Microservices
- **Integration:** Asynchronous
- **Event Handling:** Event Sourcing
- **Security:** ABAC
- **Deployment:** Clustered

### Customer Support Ticketing
- **Architecture:** Hybrid
- **Integration:** Event-Driven
- **Event Handling:** Async Listener
- **Security:** RBAC + ABAC
- **Deployment:** Clustered

---

**Note:** These are starting points. Always evaluate based on your specific requirements, team capabilities, and infrastructure constraints.
