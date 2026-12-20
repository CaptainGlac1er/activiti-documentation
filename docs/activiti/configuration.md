---
sidebar_label: Engine Configuration
title: "Engine Configuration"
slug: /configuration
description: Complete guide to configuring the Activiti Process Engine for different environments.
---

# Engine Configuration

> **API Paradigm Notice:** This document covers the **Engine API** configuration (`ProcessEngineConfiguration`, `ProcessEngine`, `RepositoryService`, etc.). The Engine API is the lower-level API that sits beneath the Activiti API. Most Activiti 8 applications should use the **Activiti API** (`ProcessRuntime`, `TaskRuntime`) instead, which is configured via Spring Boot auto-configuration properties (see [Quick Start - Configuration](./quickstart.md#application-configuration) for the recommended approach).
>
> The Engine API is primarily used when you need fine-grained control over engine internals, custom engine behavior, or are migrating from Activiti 5/6.

**Module:** `activiti-core/activiti-engine`

---

## Table of Contents

- [Configuration Overview](#configuration-overview)
- [ProcessEngineConfiguration](#processengineconfiguration)
- [Database Configuration](#database-configuration)
- [Job Executor Configuration](#job-executor-configuration)
- [History Configuration](#history-configuration)
- [Performance Tuning](#performance-tuning)
- [Query Limits](#query-limits)
- [Event Configuration](#event-configuration)
- [Custom Components](#custom-components)
- [Configuration Examples](#configuration-examples)
- [Best Practices](#best-practices)

---

## Configuration Overview

The Activiti Engine is highly configurable through the `ProcessEngineConfiguration` class. This central configuration hub controls all aspects of engine behavior, from database connections to job execution strategies.

### Configuration Approaches

1. **Programmatic**: Direct Java configuration with method chaining
2. **Properties File**: XML or properties-based configuration
3. **Spring Boot**: Auto-configuration with YAML/properties
4. **Hybrid**: Combination of approaches

### Configuration Lifecycle

```text
1. Create Configuration
   │
   ▼
2. Set Properties (method chaining)
   │
   ▼
3. Build Engine
   │
   ▼
4. Initialize Components
   │
   ▼
5. Start Engine
```

---

## ProcessEngineConfiguration

### Creating Configuration

```java
// Standalone in-memory (for testing)
ProcessEngineConfigurationImpl config = (ProcessEngineConfigurationImpl) ProcessEngineConfiguration
    .createStandaloneInMemProcessEngineConfiguration();
```

```java
// Standalone with JDBC
ProcessEngineConfigurationImpl config = (ProcessEngineConfigurationImpl) ProcessEngineConfiguration
    .createStandaloneProcessEngineConfiguration();
```

```java
// Spring integration
ProcessEngineConfigurationImpl config = new SpringProcessEngineConfiguration();
```

```java
// Custom configuration (ProcessEngineConfigurationImpl is abstract — instantiate a
// concrete subclass such as StandaloneProcessEngineConfiguration)
ProcessEngineConfigurationImpl config = new StandaloneProcessEngineConfiguration();
```

### Key Configuration Properties

```java
public abstract class ProcessEngineConfiguration {
    
    // Engine identification
    protected String processEngineName = ProcessEngines.NAME_DEFAULT;
    protected int idBlockSize = 2500;
    
    // Database
    protected String jdbcUrl;
    protected String jdbcUsername;
    protected String jdbcPassword;
    protected String jdbcDriver;
    protected DataSource dataSource;
    protected String databaseType;
    
    // Schema management
    protected String databaseSchemaUpdate = DB_SCHEMA_UPDATE_FALSE;
    protected String databaseTablePrefix = "";
    protected String databaseSchema;
    protected String databaseCatalog = "";
    
    // History
    protected HistoryLevel historyLevel;
    protected boolean isDbHistoryUsed = true;
    
    // Job executor
    protected boolean asyncExecutorActivate = false;
    protected AsyncExecutor asyncExecutor;
    protected int lockTimeAsyncJobWaitTime = 60; // legacy: no current consumer — effective async job lock durations are AsyncExecutorProperties.timerLockTimeInMillis / asyncJobLockTimeInMillis
    protected int defaultFailedJobWaitTime = 10;
    protected int asyncFailedJobWaitTime = 10;
    
    // Performance settings, cache limits, and advanced options
    // are configured via Spring Boot properties (see below)
    // or in ProcessEngineConfiguration subclasses

    // Serialization
    // serializePOJOsInVariablesToJson is an engine setting on
    // ProcessEngineConfigurationImpl; in Spring Boot it is exposed as the
    // spring.activiti.serialize-pojos-in-variables-to-json property
}
```

> **Note:** The `ProcessEngineConfiguration` is an **abstract class**. Many configuration options shown below (cache limits, async executor thread pools, performance settings) are configured through **Spring Boot properties** (`spring.activiti.*`) via `ActivitiProperties` and `AsyncExecutorProperties`, not as direct `ProcessEngineConfiguration` methods. See the [Spring Boot Configuration](#spring-boot-configuration) section.

### Method Chaining Pattern

**Why use this:** All setter methods return `ProcessEngineConfiguration`, enabling fluent API style configuration.

```java
ProcessEngine engine = ProcessEngineConfiguration.createStandaloneInMemProcessEngineConfiguration()
    .setJdbcUrl("jdbc:h2:mem:activiti")
    .setJdbcUsername("sa")
    .setJdbcPassword("")
    .setJdbcDriver("org.h2.Driver")
    .setDatabaseSchemaUpdate(ProcessEngineConfiguration.DB_SCHEMA_UPDATE_TRUE)
    .setHistoryLevel(HistoryLevel.FULL)
    .setAsyncExecutorActivate(true)
    .buildProcessEngine();
```

---

## Database Configuration

### JDBC Configuration

```java
ProcessEngineConfigurationImpl config = (ProcessEngineConfigurationImpl) ProcessEngineConfiguration
    .createStandaloneProcessEngineConfiguration();

// Basic JDBC settings
config.setJdbcUrl("jdbc:postgresql://localhost:5432/activiti");
config.setJdbcUsername("activiti");
config.setJdbcPassword("activiti");
config.setJdbcDriver("org.postgresql.Driver");
config.setDatabaseType("postgresql");

// For connection pooling, use an external DataSource (see below)
```

### Database Schema Management

```java
// Never update schema (production)
config.setDatabaseSchemaUpdate(ProcessEngineConfiguration.DB_SCHEMA_UPDATE_FALSE);

// Auto-update schema (development)
config.setDatabaseSchemaUpdate(ProcessEngineConfiguration.DB_SCHEMA_UPDATE_TRUE);

// Create/drop schema (testing)
config.setDatabaseSchemaUpdate(ProcessEngineConfiguration.DB_SCHEMA_UPDATE_CREATE_DROP);
```

**Why use these:**
- `DB_SCHEMA_UPDATE_FALSE`: Production safety - prevents accidental schema changes
- `DB_SCHEMA_UPDATE_TRUE`: Development convenience - automatic migrations
- `DB_SCHEMA_UPDATE_CREATE_DROP`: Testing isolation - fresh schema each run

### Schema Options

| Option | Constant | Use Case | Description |
|--------|----------|----------|-------------|
| `false` | `DB_SCHEMA_UPDATE_FALSE` | Production | No automatic changes; the DB schema version is checked against the library when the engine is created and an exception is thrown if they don't match |
| `true` | `DB_SCHEMA_UPDATE_TRUE` | Dev/Test | A check is performed when the engine is built and the schema is updated if necessary (Spring Boot starter default) |
| `create-drop` | `DB_SCHEMA_UPDATE_CREATE_DROP` | Testing | Creates the schema when the engine is created and drops it when the engine is closed/shutdown |
| `create` | `DB_SCHEMA_UPDATE_CREATE` (on `ProcessEngineConfigurationImpl`) | Testing | Creates the schema when the engine is created; no drop on close |
| `drop-create` | `DB_SCHEMA_UPDATE_DROP_CREATE` (on `ProcessEngineConfigurationImpl`) | Testing | Drops the existing schema (errors ignored) and creates a fresh schema when the engine is created |

The Spring Boot property `spring.activiti.database-schema-update` is a **String**; valid values are `"true"`, `"false"`, `"create-drop"`, `"create"`, and `"drop-create"` (mapped to the `DB_SCHEMA_UPDATE_*` constants above). The starter default is `"true"`.

### Custom Schema Configuration

```java
// Use custom schema name (PostgreSQL, Oracle)
config.setDatabaseSchema("MY_CUSTOM_SCHEMA");

// Use custom table prefix
config.setDatabaseTablePrefix("ACT_");

// Treat prefix as schema (for databases that support it)
config.setTablePrefixIsSchema(false);

// Set database catalog (MySQL)
config.setDatabaseCatalog("activiti_db");

// Configure wildcard escape character for queries
config.setDatabaseWildcardEscapeCharacter("\\");
```

**Why use these:**
- `setDatabaseSchema`: Isolate Activiti tables in dedicated schema
- `setDatabaseTablePrefix`: Prevent table name conflicts with other applications
- `setTablePrefixIsSchema`: Optimize for databases where prefix acts as schema
- `setDatabaseCatalog`: Organize tables in MySQL catalog structure
- `setDatabaseWildcardEscapeCharacter`: Handle special characters in queries safely

### Connection Pool Integration

```java
// HikariCP (recommended)
HikariConfig hikariConfig = new HikariConfig();
hikariConfig.setJdbcUrl("jdbc:postgresql://localhost:5432/activiti");
hikariConfig.setUsername("activiti");
hikariConfig.setPassword("activiti");
hikariConfig.setMaximumPoolSize(20);
hikariConfig.setMinimumIdle(10);
hikariConfig.setConnectionTimeout(30000);

DataSource dataSource = new HikariDataSource(hikariConfig);
config.setDataSource(dataSource);

// Apache DBCP
BasicDataSource dbcp = new BasicDataSource();
dbcp.setDriverClassName("org.postgresql.Driver");
dbcp.setUrl("jdbc:postgresql://localhost:5432/activiti");
dbcp.setUsername("activiti");
dbcp.setPassword("activiti");
dbcp.setMaxTotal(20);

config.setDataSource(dbcp);

// JNDI DataSource (application server)
config.setDataSourceJndiName("java:/comp/env/jdbc/activiti");
```

**Why use these:**
- `setDataSource`: Use external connection pool for better performance and resource management
- `setDataSourceJndiName`: Integrate with application server's connection pooling
- External pools (HikariCP, DBCP) provide better monitoring, connection validation, and tuning options

### JPA Integration

Configure JPA to enable storing JPA entities as process variables. Choose one approach:

**Using an existing EntityManagerFactory** (e.g., Spring Boot):

```java
config.setJpaEntityManagerFactory(entityManagerFactory);
config.setJpaHandleTransaction(false);  // Let the container manage transactions
config.setJpaCloseEntityManager(false); // Let the container manage EM lifecycle
```

**Using a persistence unit name** (standalone, no Spring):

```java
config.setJpaPersistenceUnitName("activiti-pu");
config.setJpaHandleTransaction(true);   // Activiti manages JPA transactions
config.setJpaCloseEntityManager(true);  // Close EM after each command
```

| Property | Standalone value | Spring Boot value | Meaning |
|----------|-----------------|-------------------|---------|
| `jpaEntityManagerFactory` | — | Spring's `EntityManagerFactory` | Integrates with existing JPA setup |
| `jpaPersistenceUnitName` | `"activiti-pu"` | — | Persistence unit from `persistence.xml` |
| `jpaHandleTransaction` | `true` | `false` | Activiti manages JPA transactions vs. container-managed |
| `jpaCloseEntityManager` | `true` | `false` | Activiti closes EM after each command vs. container-managed lifecycle |

**Why use these:**
- `setJpaEntityManagerFactory`: Integrate with existing JPA setup (Spring Boot)
- `setJpaPersistenceUnitName`: Let Activiti create the EMF from a persistence unit (standalone)
- `setJpaHandleTransaction`: Control transaction management boundary (`true` = Activiti, `false` = container)
- `setJpaCloseEntityManager`: Prevent EntityManager leaks (`true` = Activiti closes, `false` = container manages)

See [JPA Process Variables](bpmn/integration/jpa-process-variables.md) for full configuration and usage examples.

---

## Job Executor Configuration

### Basic Configuration

```java
// Enable async job executor
config.setAsyncExecutorActivate(true);

// Set custom async executor implementation
config.setAsyncExecutor(new CustomAsyncExecutor());

// Job wait times (in seconds)
config.setLockTimeAsyncJobWaitTime(60);      // legacy — no current consumer; effective async job lock durations come from spring.activiti.async-executor.timer-lock-time-in-millis / async-job-lock-time-in-millis
config.setDefaultFailedJobWaitTime(10);     // Wait before retrying failed jobs
config.setAsyncFailedJobWaitTime(10);       // Wait for async job failures
```

**Why use these:**
- `setAsyncExecutorActivate`: Enable background job processing (timers, async continuations)
- `setAsyncExecutor`: Replace default executor with custom implementation for specialized needs
- `setLockTimeAsyncJobWaitTime`: legacy — no current consumer; effective async job lock durations come from the `timer-lock-time-in-millis` and `async-job-lock-time-in-millis` properties
- `setDefaultFailedJobWaitTime`: Prevent rapid retry loops for failing jobs
- `setAsyncFailedJobWaitTime`: Add delay before retrying async job failures

### Async Executor Thread Pool Configuration

> **Note:** Thread pool settings are configured via **Spring Boot properties** using `AsyncExecutorProperties`. Most `setAsyncExecutor*` methods exist only on `ProcessEngineConfigurationImpl`, not on the abstract `ProcessEngineConfiguration` class (`setAsyncExecutorActivate` is defined on the base class). In Spring Boot, use `spring.activiti.async-executor.*` properties via `AsyncExecutorProperties` or inject `AsyncExecutorProperties` instead.

**Spring Boot YAML (`application.yml`):**

```yaml
spring:
  activiti:
    async-executor-activate: true
    async-executor:
      core-pool-size: 10      # spring.activiti.async-executor.core-pool-size (default: 2)
      max-pool-size: 20       # spring.activiti.async-executor.max-pool-size (default: 10)
      number-of-retries: 3    # spring.activiti.async-executor.number-of-retries
```

**Or programmatically via `AsyncExecutorProperties`:**

```java
@Bean
public AsyncExecutorProperties asyncExecutorProperties() {
    AsyncExecutorProperties props = new AsyncExecutorProperties();
    props.setCorePoolSize(10);
    props.setMaxPoolSize(20);
    props.setNumberOfRetries(3);
    return props;
}
```

**Why use these:**
- `corePoolSize`: Maintain baseline thread count for consistent performance
- `maxPoolSize`: Scale up under heavy job load
- `numberOfRetries`: Limit retry attempts to prevent infinite loops

### Advanced Job Configuration

```java
// Set custom clock for testing
config.setClock(new Clock() {
    private final Date fixedTime = Date.from(Instant.parse("2024-01-01T00:00:00Z"));
    @Override
    public Date getCurrentTime() { return fixedTime; }
    @Override
    public void setCurrentTime(Date time) {}
    @Override
    public java.util.Calendar getCurrentCalendar() { return java.util.Calendar.getInstance(); }
    @Override
    public java.util.Calendar getCurrentCalendar(java.util.TimeZone timeZone) { return java.util.Calendar.getInstance(timeZone); }
    @Override
    public java.util.TimeZone getCurrentTimeZone() { return java.util.TimeZone.getDefault(); }
    @Override
    public void setCurrentCalendar(java.util.Calendar calendar) {}
    @Override
    public void reset() {}
});

// Reset clock to system time
config.resetClock();

// Configure job handlers
Map<String, JobHandler> jobHandlers = new HashMap<>();
jobHandlers.put("customJobType", new CustomJobHandler());
config.setJobHandlers(jobHandlers);

// Add custom job handlers
List<JobHandler> customHandlers = Arrays.asList(new CustomJobHandler());
config.setCustomJobHandlers(customHandlers);
```

**Why use these:**
- `setClock`: Test time-dependent behavior with fixed timestamps
- `resetClock`: Return to system time after testing
- `setJobHandlers`: Register custom job types for specialized processing
- `setCustomJobHandlers`: Extend job handling without replacing defaults

---

## History Configuration

### History Levels

```java
// No history - fastest, no audit trail
config.setHistoryLevel(HistoryLevel.NONE);

// Activity instances only - minimal history
config.setHistoryLevel(HistoryLevel.ACTIVITY);

// Activity + Task + Variables - engine default (ProcessEngineConfiguration); Spring Boot starter default is NONE
config.setHistoryLevel(HistoryLevel.AUDIT);

// Full history including detailed execution - complete audit trail
config.setHistoryLevel(HistoryLevel.FULL);
```

**Why use these:**
- `HistoryLevel.NONE`: Maximum performance, no history storage (testing, high-volume)
- `HistoryLevel.ACTIVITY`: Track process flow without task details (monitoring)
- `HistoryLevel.AUDIT`: Complete audit trail for compliance (recommended for production; engine default — the Spring Boot starter default is NONE)
- `HistoryLevel.FULL`: Detailed execution history for debugging and analytics

### History Features

```java
// Enable/disable database history
config.setDbHistoryUsed(true);

// Configure history manager
config.setHistoryManager(new CustomHistoryManager());
```

**Why use these:**
- `setDbHistoryUsed`: Disable history storage entirely for performance-critical scenarios
- `setHistoryManager`: Control how history is written and managed

---

## Performance Tuning

### Cache Configuration

:::info[Added in 8.7.0]
The `spring.activiti.process-definition-cache-limit` property was introduced in version 8.7.0. It allows you to cap the in-memory process definition cache to prevent unbounded growth in long-running engines. This property is opt-in — when unset, the cache has no limit (previous behavior).
:::

> **Note:** Cache settings (`setProcessDefinitionCacheLimit`) are configured via **Spring Boot properties** using `ActivitiProperties`. These methods exist on `ProcessEngineConfigurationImpl` but **not** on the abstract `ProcessEngineConfiguration` class. In Spring Boot, use `spring.activiti.process-definition-cache-limit` or inject `ActivitiProperties` instead.

**Spring Boot YAML (`application.yml`):**

```yaml
spring:
  activiti:
    process-definition-cache-limit: 1000
```

**Or programmatically:**

> **Note:** Methods like `setAsyncExecutor*`, `setBulkInsertEnabled`, `setExecutionQueryLimit`, `setProcessDefinitionCacheLimit`, etc. exist only on `ProcessEngineConfigurationImpl` — most `setAsyncExecutor*` methods are not on the abstract `ProcessEngineConfiguration` class (`setAsyncExecutorActivate` is defined on the base class). Use `ProcessEngineConfigurationImpl` as your variable type to access them — the static factories return the base type, so cast the result (`(ProcessEngineConfigurationImpl) ProcessEngineConfiguration.createStandaloneInMemProcessEngineConfiguration()`) or use `new SpringProcessEngineConfiguration()`. In Spring Boot, thread pool settings (`corePoolSize`, `maxPoolSize`, `numberOfRetries`) are available as `spring.activiti.async-executor.*` properties, and `processDefinitionCacheLimit` is available as `spring.activiti.process-definition-cache-limit`.

```java
activitiProperties.setProcessDefinitionCacheLimit(1000);
```

**Why use these:**
- `processDefinitionCacheLimit`: Control memory usage for cached process definitions
- For custom cache implementations, extend `DeploymentCache` and wire it via a custom `ProcessEngineConfiguration` subclass

### Batch Operations

> **Note:** These methods exist on `ProcessEngineConfigurationImpl` but **not** on the abstract `ProcessEngineConfiguration` class. Use `ProcessEngineConfigurationImpl` (or a subclass like `SpringProcessEngineConfiguration`) as the variable type to access them. These are **not** available as Spring Boot properties.

```java
// Enable bulk insert for better performance
config.setBulkInsertEnabled(true);

// Maximum statements per bulk insert
config.setMaxNrOfStatementsInBulkInsert(1000);

// Batch size for process instance operations
config.setBatchSizeProcessInstances(1000);

// Batch size for task operations
config.setBatchSizeTasks(1000);
```

**Why use these:**
- `setBulkInsertEnabled`: Dramatically improve deployment and history write performance
- `setMaxNrOfStatementsInBulkInsert`: Balance between performance and transaction size
- `setBatchSizeProcessInstances`: Optimize bulk process instance queries
- `setBatchSizeTasks`: Optimize bulk task queries

### Performance Settings

> **Note:** Methods like `setAsyncExecutor*`, `setBulkInsertEnabled`, `setExecutionQueryLimit`, `setProcessDefinitionCacheLimit`, etc. exist only on `ProcessEngineConfigurationImpl` — most `setAsyncExecutor*` methods are not on the abstract `ProcessEngineConfiguration` class (`setAsyncExecutorActivate` is defined on the base class). Use `ProcessEngineConfigurationImpl` as your variable type to access them — the static factories return the base type, so cast the result (`(ProcessEngineConfigurationImpl) ProcessEngineConfiguration.createStandaloneInMemProcessEngineConfiguration()`) or use `new SpringProcessEngineConfiguration()`. In Spring Boot, thread pool settings (`corePoolSize`, `maxPoolSize`, `numberOfRetries`) are available as `spring.activiti.async-executor.*` properties, and `processDefinitionCacheLimit` is available as `spring.activiti.process-definition-cache-limit`.

```java
// Configure performance settings object
PerformanceSettings settings = new PerformanceSettings();
settings.setEnableEagerExecutionTreeFetching(true);
settings.setEnableExecutionRelationshipCounts(true);
config.setPerformanceSettings(settings);

// Individual performance flags
config.setEnableVerboseExecutionTreeLogging(false);  // Reduce log verbosity
config.setEnableEagerExecutionTreeFetching(true);     // Pre-fetch execution tree
config.setEnableExecutionRelationshipCounts(true);    // Cache relationship counts
```

**Why use these:**
- `setPerformanceSettings`: Centralized performance configuration
- `setEnableVerboseExecutionTreeLogging`: Reduce logging overhead in production
- `setEnableEagerExecutionTreeFetching`: Improve query performance by pre-loading data
- `setEnableExecutionRelationshipCounts`: Speed up execution tree navigation

### Database Optimization

> **Note:** Methods `setUsingRelationalDatabase`, `setEnableDatabaseEventLogging`, and `setRollbackDeployment` exist on `ProcessEngineConfigurationImpl` but **not** on the abstract `ProcessEngineConfiguration` class. These are engine-level configuration methods, not Spring Boot properties. `setRollbackDeployment` controls the engine's deployment rollback behavior (see the related `activiti.deploy.after-rollback` property).

```java
// Use relational database flag
config.setUsingRelationalDatabase(true);

// Enable database event logging
config.setEnableDatabaseEventLogging(true);

// Rollback deployment on error
config.setRollbackDeployment(true);
```

**Why use these:**
- `setUsingRelationalDatabase`: Optimize for RDBMS vs. other storage
- `setEnableDatabaseEventLogging`: Track database operations for debugging
- `setRollbackDeployment`: Ensure atomic deployments

---

## Query Limits

### Execution and Task Query Limits

> **Note:** Methods like `setAsyncExecutor*`, `setBulkInsertEnabled`, `setExecutionQueryLimit`, `setProcessDefinitionCacheLimit`, etc. exist only on `ProcessEngineConfigurationImpl` — most `setAsyncExecutor*` methods are not on the abstract `ProcessEngineConfiguration` class (`setAsyncExecutorActivate` is defined on the base class). Use `ProcessEngineConfigurationImpl` as your variable type to access them — the static factories return the base type, so cast the result (`(ProcessEngineConfigurationImpl) ProcessEngineConfiguration.createStandaloneInMemProcessEngineConfiguration()`) or use `new SpringProcessEngineConfiguration()`. In Spring Boot, thread pool settings (`corePoolSize`, `maxPoolSize`, `numberOfRetries`) are available as `spring.activiti.async-executor.*` properties, and `processDefinitionCacheLimit` is available as `spring.activiti.process-definition-cache-limit`.

```java
// Limit execution queries to prevent memory issues
config.setExecutionQueryLimit(20000);

// Limit task queries
config.setTaskQueryLimit(20000);

// Limit historic task queries
config.setHistoricTaskQueryLimit(20000);

// Limit historic process instance queries
config.setHistoricProcessInstancesQueryLimit(20000);
```

**Why use these:**
- `executionQueryLimit`: Prevent runaway queries from consuming memory
- `taskQueryLimit`: Limit task list size in user interfaces

**Security Note:** These limits protect against DoS attacks and accidental large queries.

---

## Event Configuration

### Event Dispatcher

> **Note:** Event-related methods (`setEnableEventDispatcher`, `setEventDispatcher`, `setEventListeners`, `setTypedEventListeners`, `setEventHandlers`, `setCustomEventHandlers`) exist on `ProcessEngineConfigurationImpl` but **not** on the abstract `ProcessEngineConfiguration` class. In Spring Boot, process and task lifecycle events are consumed through typed listener beans (`ProcessRuntimeEventListener`, `TaskRuntimeEventListener`) registered in the Spring context; `@EventListener` annotations only work for the signal and message payload events.

```java
// Enable event dispatcher
config.setEnableEventDispatcher(true);

// Set custom event dispatcher
config.setEventDispatcher(new CustomActivitiEventDispatcher());

// Register event listeners (global listener, invoked for every event type)
config.setEventListeners(Arrays.asList(new EngineEventLogger()));

// Register typed listeners: key is a comma-separated list of ActivitiEventType names
Map<String, List<ActivitiEventListener>> typedListeners = new HashMap<>();
typedListeners.put("PROCESS_STARTED,PROCESS_COMPLETED", Arrays.asList(new EngineEventLogger()));
config.setTypedEventListeners(typedListeners);

// Minimal listener implementation
class EngineEventLogger implements ActivitiEventListener {
    @Override
    public void onEvent(ActivitiEvent event) {
        log.info("Engine event: {} on process instance {}", event.getType(), event.getProcessInstanceId());
    }

    @Override
    public boolean isFailOnException() {
        return false;
    }
}
```

**Why use these:**
- `setEnableEventDispatcher`: Enable event publishing for monitoring and integration
- `setEventDispatcher`: Replace default dispatcher with custom implementation
- `setEventListeners`: Register global event listeners for all event types
- `setTypedEventListeners`: Register listeners for specific event types

### Event Handlers

```java
// Configure event handlers
Map<String, EventHandler> eventHandlers = new HashMap<>();
eventHandlers.put("customEvent", new CustomEventHandler());
config.setEventHandlers(eventHandlers);

// Add custom event handlers
List<EventHandler> customHandlers = Arrays.asList(new CustomEventHandler());
config.setCustomEventHandlers(customHandlers);
```

**Why use these:**
- `setEventHandlers`: Map event types to handler implementations
- `setCustomEventHandlers`: Extend event handling capabilities

---

## Custom Components

### Command Interceptors

> **Note:** Command interceptor and session factory methods (`setCommandInterceptors`, `setCustomPreCommandInterceptors`, `setCustomPostCommandInterceptors`, `setDefaultCommandConfig`, `setSchemaCommandConfig`, `setSessionFactories`) exist on `ProcessEngineConfigurationImpl` but **not** on the abstract `ProcessEngineConfiguration` class. These were legacy Activiti 5 APIs.

```java
// Set custom command interceptors
List<CommandInterceptor> interceptors = Arrays.asList(
    new LoggingInterceptor(),
    new MetricsInterceptor(),
    new AuditInterceptor()
);
config.setCommandInterceptors(interceptors);

// Pre-command interceptors (before execution)
config.setCustomPreCommandInterceptors(Arrays.asList(new PreExecutionInterceptor()));

// Post-command interceptors (after execution)
config.setCustomPostCommandInterceptors(Arrays.asList(new PostExecutionInterceptor()));

// Set default command configuration
config.setDefaultCommandConfig(new CommandConfig());

// Set schema command configuration
config.setSchemaCommandConfig(new CommandConfig());
```

**Why use these:**
- `setCommandInterceptors`: Wrap all engine commands with cross-cutting concerns
- `setCustomPreCommandInterceptors`: Execute logic before commands (validation, auth)
- `setCustomPostCommandInterceptors`: Execute logic after commands (logging, metrics)
- `setDefaultCommandConfig`: Configure default command execution behavior
- `setSchemaCommandConfig`: Configure schema operation commands separately

### Deployers

```java
// setDeployers, setCustomPreDeployers, setCustomPostDeployers,
// setBpmnDeployer, and setBpmnDeploymentHelper methods exist on
// ProcessEngineConfigurationImpl but not on the abstract
// ProcessEngineConfiguration class. In Activiti 8, deployment is
// handled automatically via classpath scanning.
```

**Why use these:**
- Deployment is handled automatically via classpath scanning and Spring Boot auto-deployment

### Session Factories

> **Note:** Session factory methods (`setSessionFactories`, `setCustomSessionFactories`, `setSqlSessionFactory`, `setDbSqlSessionFactory`) exist on `ProcessEngineConfigurationImpl` but **not** on the abstract `ProcessEngineConfiguration` class.

```java
// Configure session factories
Map<Class<?>, SessionFactory> sessionFactories = new HashMap<>();
sessionFactories.put(ProcessDefinition.class, new CustomProcessDefinitionSessionFactory());
config.setSessionFactories(sessionFactories);

// Add custom session factories
List<SessionFactory> customFactories = Arrays.asList(new CustomSessionFactory());
config.setCustomSessionFactories(customFactories);

// Set SQL session factory
config.setSqlSessionFactory(new CustomSqlSessionFactory());

// Set database SQL session factory
config.setDbSqlSessionFactory(new CustomDbSqlSessionFactory());
```

**Why use these:**
- `setSessionFactories`: Map entity types to custom session factories
- `setCustomSessionFactories`: Add additional session factories
- `setSqlSessionFactory`: Customize SQL execution
- `setDbSqlSessionFactory`: Customize database-specific SQL

### Data Managers and Entity Managers

```java
// Configure data managers (repository layer)
config.setProcessDefinitionDataManager(new CustomProcessDefinitionDataManager());
config.setExecutionDataManager(new CustomExecutionDataManager());
config.setTaskDataManager(new CustomTaskDataManager());
config.setJobDataManager(new CustomJobDataManager());
config.setHistoryManager(new CustomHistoryManager());
config.setJobManager(new CustomJobManager());

// Configure entity managers (ORM layer)
config.setProcessDefinitionEntityManager(new CustomProcessDefinitionEntityManager());
config.setExecutionEntityManager(new CustomExecutionEntityManager());
config.setTaskEntityManager(new CustomTaskEntityManager());
config.setJobEntityManager(new CustomJobEntityManager());
```

**Why use these:**
- Data managers: Control how entities are loaded and saved to database
- Entity managers: Control ORM-level entity management
- Custom implementations: Support alternative storage or add caching

### Parsers and Validators

```java
// Set custom BPMN parser
config.setBpmnParser(new CustomBpmnParser());

// Set BPMN parse factory
config.setBpmnParseFactory(new CustomBpmnParseFactory());

// Pre-parse handlers
config.setPreBpmnParseHandlers(Arrays.asList(new CustomPreParseHandler()));

// Custom default parse handlers
config.setCustomDefaultBpmnParseHandlers(Arrays.asList(new CustomParseHandler()));

// Post-parse handlers
config.setPostBpmnParseHandlers(Arrays.asList(new CustomPostParseHandler()));

// Set process validator
config.setProcessValidator(new CustomProcessValidator());

// Enable safe BPMN XML parsing
config.setEnableSafeBpmnXml(true);
```

**Why use these:**
- `setBpmnParser`: Customize BPMN XML parsing behavior
- `setBpmnParseFactory`: Control how parsers are created
- Parse handlers: Transform or validate BPMN at different parsing stages
- `setProcessValidator`: Implement custom validation rules
- `setEnableSafeBpmnXml`: Prevent XML external entity attacks

### Expression and Scripting

```java
// Set expression manager
config.setExpressionManager(new CustomExpressionManager());

// Set scripting engines
config.setScriptingEngines(new CustomScriptingEngines());

// Add custom scripting engine classes
config.setCustomScriptingEngineClasses(Arrays.asList("com.example.MyScriptEngine"));

// Set business calendar manager
config.setBusinessCalendarManager(new CustomBusinessCalendarManager());

// Configure delegate expression injection
config.setDelegateExpressionFieldInjectionMode(DelegateExpressionFieldInjectionMode.COMPATIBILITY);
```

**Why use these:**
- `setExpressionManager`: Customize expression evaluation (EL)
- `setScriptingEngines`: Support additional scripting languages
- `setCustomScriptingEngineClasses`: Register custom script engines
- `setBusinessCalendarManager`: Implement custom business time calculations
- `setDelegateExpressionFieldInjectionMode`: Control how delegates are injected

### Beans and Resolvers

```java
// Register beans for expression resolution
Map<Object, Object> beans = new HashMap<>();
beans.put("myService", new MyService());
config.setBeans(beans);

// Configure resolver factories
List<ResolverFactory> resolverFactories = Arrays.asList(new CustomResolverFactory());
config.setResolverFactories(resolverFactories);

// Add custom function providers
List<CustomFunctionProvider> functionProviders = Arrays.asList(new MathFunctionProvider());
config.setCustomFunctionProviders(functionProviders);
```

**Why use these:**
- `setBeans`: Make services available in expressions and delegates
- `setResolverFactories`: Customize how variables and expressions are resolved
- `setCustomFunctionProvider`: Add custom functions to expressions

### Variable Types and Serialization

```java
// Configure variable types
config.setVariableTypes(new CustomVariableTypes());

// Add custom pre-variable types
config.setCustomPreVariableTypes(Arrays.asList(new CustomVariableType()));

// Add custom post-variable types
config.setCustomPostVariableTypes(Arrays.asList(new CustomVariableType()));

// Serialization settings
config.setSerializePOJOsInVariablesToJson(true);
config.setSerializableVariableTypeTrackDeserializedObjects(false);
config.setJavaClassFieldForJackson("className");

// Set custom ObjectMapper
config.setObjectMapper(new CustomObjectMapper());

// Configure max length for string variables
config.setMaxLengthStringVariableType(4000);
```

**Why use these:**
- `setVariableTypes`: Control how variables are stored and retrieved
- Custom variable types: Support custom Java types in process variables
- `setSerializePOJOsInVariablesToJson`: Store objects as JSON for portability
- `setSerializableVariableTypeTrackDeserializedObjects`: Track deserialization for security
- `setJavaClassFieldForJackson`: Customize JSON class type field name
- `setObjectMapper`: Configure JSON serialization behavior
- `setMaxLengthStringVariableType`: Prevent oversized string variables

### Failed Job Handling

```java
// Configure failed job command factory
config.setFailedJobCommandFactory(new CustomFailedJobCommandFactory());
```

**Why use this:**
- `setFailedJobCommandFactory`: Customize how failed jobs are handled and retried

### ID Generation

```java
// Set custom ID generator
config.setIdGenerator(new CustomIdGenerator());

// Configure ID generator data source
config.setIdGeneratorDataSource(idGeneratorDataSource);
config.setIdGeneratorDataSourceJndiName("java:/idgenerator");

// Set ID block size
config.setIdBlockSize(50000);
```

**Why use these:**
- `setIdGenerator`: Implement custom ID generation strategy
- `setIdGeneratorDataSource`: Use separate database for ID generation
- `setIdBlockSize`: Control ID allocation batch size for performance

### Process Instance and Listener Helpers

```java
// Set process instance helper
config.setProcessInstanceHelper(new CustomProcessInstanceHelper());

// Set listener notification helper
config.setListenerNotificationHelper(new CustomListenerNotificationHelper());

// Set listener factory
config.setListenerFactory(new CustomListenerFactory());

// Set delegate interceptor
config.setDelegateInterceptor(new CustomDelegateInterceptor());
```

**Why use these:**
- `setProcessInstanceHelper`: Customize process instance creation and management
- `setListenerNotificationHelper`: Control how listeners are notified
- `setListenerFactory`: Customize listener creation
- `setDelegateInterceptor`: Intercept delegate execution

### Activity Behavior

```java
// Set activity behavior factory
config.setActivityBehaviorFactory(new CustomActivityBehaviorFactory());
```

**Why use this:**
- `setActivityBehaviorFactory`: Customize how BPMN activities execute

### Transaction Management

```java
// Set transaction factory
config.setTransactionFactory(new CustomTransactionFactory());

// Set command context factory
config.setCommandContextFactory(new CustomCommandContextFactory());

// Set transaction context factory
config.setTransactionContextFactory(new CustomTransactionContextFactory());

// Configure external transaction management
config.setTransactionsExternallyManaged(true);
```

**Why use these:**
- `setTransactionFactory`: Customize transaction creation and management
- `setCommandContextFactory`: Control command execution context
- `setTransactionContextFactory`: Manage transaction context propagation
- `setTransactionsExternallyManaged`: Integrate with external transaction managers (JTA)

### Process Engine Lifecycle

```java
// Set process engine lifecycle listener
config.setProcessEngineLifecycleListener(new CustomLifecycleListener());

// Set class loader
config.setClassLoader(Thread.currentThread().getContextClassLoader());

// Use Class.forName for class loading
config.setUseClassForNameClassLoading(true);

// Set XML encoding
config.setXmlEncoding("UTF-8");

// Copy variables to local for tasks
config.setCopyVariablesToLocalForTasks(true);

// Set engine agenda factory
config.setEngineAgendaFactory(new CustomEngineAgendaFactory());
```

**Why use these:**
- `setProcessEngineLifecycleListener`: Hook into engine startup/shutdown
- `setClassLoader`: Control class loading for delegates and expressions
- `setUseClassForNameClassLoading`: Use reflection for class loading
- `setXmlEncoding`: Specify BPMN file encoding
- `setCopyVariablesToLocalForTasks`: Isolate task variables from process variables
- `setEngineAgendaFactory`: Customize agenda execution

### Mail Server Configuration

```java
// Configure mail server
config.setMailServerHost("smtp.example.com");
config.setMailServerPort(587);
config.setMailServerUsername("notifications");
config.setMailServerPassword("password");
config.setMailServerUseSSL(false);
config.setMailServerUseTLS(true);
config.setMailServerDefaultFrom("noreply@example.com");

// Configure multiple mail servers per tenant
Map<String, MailServerInfo> mailServers = new HashMap<>();
mailServers.put("tenant1", new MailServerInfo("smtp1.example.com", 587));
config.setMailServers(mailServers);

// Configure mail sessions via JNDI
Map<String, String> mailSessionsJndi = new HashMap<>();
mailSessionsJndi.put("tenant1", "java:/Mail/tenant1");
config.setMailSessionsJndi(mailSessionsJndi);

// Set mail session JNDI name
config.setMailSessionJndi("java:/Mail");
```

**Why use these:**
- Mail server settings: Configure email notifications for tasks and events
- Multiple mail servers: Support tenant-specific email configurations
- JNDI mail sessions: Integrate with application server mail resources

### MyBatis Configuration

```java
// Set custom MyBatis mappers
Set<Class<?>> customMappers = new HashSet<>();
customMappers.add(CustomMapper.class);
config.setCustomMybatisMappers(customMappers);

// Set custom MyBatis XML mappers
Set<String> customXmlMappers = new HashSet<>();
customXmlMappers.add("mapper/custom-mapper.xml");
config.setCustomMybatisXMLMappers(customXmlMappers);
```

**Why use these:**
- `setCustomMybatisMappers`: Add custom MyBatis mapper interfaces
- `setCustomMybatisXMLMappers`: Add custom MyBatis XML mapper files

### Configurers

```java
// Enable configurator service loader
config.setEnableConfiguratorServiceLoader(true);

// Set custom configurators
List<ProcessEngineConfigurator> configurators = Arrays.asList(new CustomConfigurator());
config.setConfigurators(configurators);
```

**Why use these:**
- `setEnableConfiguratorServiceLoader`: Auto-discover configurators via ServiceLoader
- `setConfigurators`: Apply custom configuration after engine initialization

### Timer and Event Subscription

```java
// Set custom timer manager
config.setTimerManager(new CustomTimerManager());

// Set custom event subscription manager
config.setEventSubscriptionManager(new CustomEventSubscriptionManager());

// Set caching and artifacts manager
config.setCachingAndArtifactsManager(new CustomCachingAndArtifactsManager());
```

**Why use these:**
- `setTimerManager`: Customize timer job handling
- `setEventSubscriptionManager`: Control event subscription processing
- `setCachingAndArtifactsManager`: Manage deployment artifacts and caching

### Web Services

> **Note:** The `SyncWebServiceClientFactory` and `SyncWebServiceClient` interfaces are `@Deprecated` in the engine. Future web-service integrations are expected to use the Connector interface or external components instead.

```java
// Set WS sync factory class name
config.setWsSyncFactoryClassName("com.example.CustomWSSyncFactory");

// Override WS endpoint addresses
Map<QName, URL> overriddenEndpoints = new HashMap<>();
overriddenEndpoints.put(new QName("http://example.com", "service"), 
    new URL("http://test.example.com/service"));
config.setWsOverridenEndpointAddresses(overriddenEndpoints);

// Set default Camel context
config.setDefaultCamelContext("camelContext");
```

**Why use these:**
- `setWsSyncFactoryClassName`: Customize web service synchronization
- `setWsOverridenEndpointAddresses`: Redirect WS calls for testing
- `setDefaultCamelContext`: Integrate with Apache Camel

---

## Configuration Examples

### Development Configuration

> **Note:** Methods like `setAsyncExecutor*`, `setBulkInsertEnabled`, `setExecutionQueryLimit`, `setProcessDefinitionCacheLimit`, etc. exist only on `ProcessEngineConfigurationImpl` — most `setAsyncExecutor*` methods are not on the abstract `ProcessEngineConfiguration` class (`setAsyncExecutorActivate` is defined on the base class). Use `ProcessEngineConfigurationImpl` as your variable type to access them — the static factories return the base type, so cast the result (`(ProcessEngineConfigurationImpl) ProcessEngineConfiguration.createStandaloneInMemProcessEngineConfiguration()`) or use `new SpringProcessEngineConfiguration()`. In Spring Boot, thread pool settings (`corePoolSize`, `maxPoolSize`, `numberOfRetries`) are available as `spring.activiti.async-executor.*` properties, and `processDefinitionCacheLimit` is available as `spring.activiti.process-definition-cache-limit`.

```java
public class DevProcessEngineConfiguration {
    
    public ProcessEngine createEngine() {
        ProcessEngineConfigurationImpl config = (ProcessEngineConfigurationImpl) ProcessEngineConfiguration
            .createStandaloneInMemProcessEngineConfiguration();
        
        // H2 in-memory database
        config.setJdbcUrl("jdbc:h2:mem:activiti;DB_CLOSE_DELAY=1000");
        config.setJdbcUsername("sa");
        config.setJdbcPassword("");
        config.setJdbcDriver("org.h2.Driver");
        
        // Auto-update schema
        config.setDatabaseSchemaUpdate(ProcessEngineConfiguration.DB_SCHEMA_UPDATE_TRUE);
        
        // Full history for debugging
        config.setHistoryLevel(HistoryLevel.FULL);
        
        // Enable job executor
        config.setAsyncExecutorActivate(true);
        
        // Enable events for monitoring
        config.setEnableEventDispatcher(true);
        
        // Bulk insert for performance
        config.setBulkInsertEnabled(true);
        
        return config.buildProcessEngine();
    }
}
```

### Production Configuration

> **Note:** Methods like `setAsyncExecutor*`, `setBulkInsertEnabled`, `setExecutionQueryLimit`, `setProcessDefinitionCacheLimit`, etc. exist only on `ProcessEngineConfigurationImpl` — most `setAsyncExecutor*` methods are not on the abstract `ProcessEngineConfiguration` class (`setAsyncExecutorActivate` is defined on the base class). Use `ProcessEngineConfigurationImpl` as your variable type to access them — the static factories return the base type, so cast the result (`(ProcessEngineConfigurationImpl) ProcessEngineConfiguration.createStandaloneInMemProcessEngineConfiguration()`) or use `new SpringProcessEngineConfiguration()`. In Spring Boot, thread pool settings (`corePoolSize`, `maxPoolSize`, `numberOfRetries`) are available as `spring.activiti.async-executor.*` properties, and `processDefinitionCacheLimit` is available as `spring.activiti.process-definition-cache-limit`.

```java
public class ProdProcessEngineConfiguration {
    
    @Autowired
    private DataSource dataSource;
    
    @Value("${spring.activiti.history-level:FULL}")
    private String historyLevel;

    @Value("${spring.activiti.async-executor-activate:true}")
    private boolean asyncExecutorActivate;

    public ProcessEngine createEngine() {
        ProcessEngineConfigurationImpl config = new SpringProcessEngineConfiguration();
        
        // External database with connection pool
        config.setDataSource(dataSource);
        
        // No auto schema update - use Flyway/Liquibase
        config.setDatabaseSchemaUpdate(ProcessEngineConfiguration.DB_SCHEMA_UPDATE_FALSE);
        
        // Configured history level
        config.setHistoryLevel(HistoryLevel.valueOf(historyLevel));
        
        // Async executor with tuned thread pool (documented defaults are
        // core-pool-size: 2 and max-pool-size: 10)
        config.setAsyncExecutorActivate(asyncExecutorActivate);
        config.setAsyncExecutorCorePoolSize(10);
        config.setAsyncExecutorMaxPoolSize(20);
        config.setAsyncExecutorThreadPoolQueueSize(1000);
        
        // Query limits for security
        config.setExecutionQueryLimit(20000);
        config.setTaskQueryLimit(20000);
        config.setHistoricTaskQueryLimit(20000);
        config.setHistoricProcessInstancesQueryLimit(20000);
        
        // Performance optimizations
        config.setBulkInsertEnabled(true);
        config.setMaxNrOfStatementsInBulkInsert(1000);
        config.setProcessDefinitionCacheLimit(1000);

        // Event dispatcher for monitoring
        config.setEnableEventDispatcher(true);

        return config.buildProcessEngine();
    }
}
```

### Spring Boot Configuration

```yaml
# application.yml
spring:
  datasource:
    url: jdbc:postgresql://localhost:5432/activiti
    username: ${DB_USER:activiti}
    password: ${DB_PASSWORD:activiti}
    driver-class-name: org.postgresql.Driver
    hikari:
      maximum-pool-size: 20
      minimum-idle: 10
      connection-timeout: 30000
      idle-timeout: 600000
      max-lifetime: 1800000
  activiti:
    database-schema-update: false
    history-level: AUDIT
    async-executor-activate: true
    async-executor:
      core-pool-size: 10
      max-pool-size: 20
      queue-size: 1000
    process-definition-cache-limit: 1000
```

> **Note:** Methods like `setAsyncExecutor*`, `setBulkInsertEnabled`, `setExecutionQueryLimit`, `setProcessDefinitionCacheLimit`, etc. exist only on `ProcessEngineConfigurationImpl` — most `setAsyncExecutor*` methods are not on the abstract `ProcessEngineConfiguration` class (`setAsyncExecutorActivate` is defined on the base class). Use `ProcessEngineConfigurationImpl` as your variable type to access them — the static factories return the base type, so cast the result (`(ProcessEngineConfigurationImpl) ProcessEngineConfiguration.createStandaloneInMemProcessEngineConfiguration()`) or use `new SpringProcessEngineConfiguration()`. In Spring Boot, thread pool settings (`corePoolSize`, `maxPoolSize`, `numberOfRetries`) are available as `spring.activiti.async-executor.*` properties, and `processDefinitionCacheLimit` is available as `spring.activiti.process-definition-cache-limit`.

```java
@Configuration
public class ActivitiConfiguration {

    @Bean
    public ProcessEngineConfiguration processEngineConfiguration(
            DataSource dataSource,
            ActivitiProperties properties) {

        ProcessEngineConfigurationImpl config = new SpringProcessEngineConfiguration();

        // Database
        config.setDataSource(dataSource);
        config.setDatabaseSchemaUpdate(
            ProcessEngineConfiguration.DB_SCHEMA_UPDATE_FALSE);
        config.setHistoryLevel(properties.getHistoryLevel());

        // Async executor
        config.setAsyncExecutorActivate(properties.isAsyncExecutorActivate());

        // Performance (property is an Integer; null means no limit)
        if (properties.getProcessDefinitionCacheLimit() != null) {
            config.setProcessDefinitionCacheLimit(
                properties.getProcessDefinitionCacheLimit());
        }

        return config;
    }
}
```

### Testing Configuration

```java
import org.activiti.engine.ProcessEngineConfiguration;
import org.activiti.engine.impl.cfg.ProcessEngineConfigurationImpl;

@TestConfiguration
public class TestActivitiConfig {
    
    @Bean
    public ProcessEngineConfigurationImpl processEngineConfiguration() {
        ProcessEngineConfigurationImpl config = (ProcessEngineConfigurationImpl) ProcessEngineConfiguration
            .createStandaloneInMemProcessEngineConfiguration();
        
        config.setJdbcUrl("jdbc:h2:mem:test;DB_CLOSE_DELAY=-1");
        config.setJdbcUsername("sa");
        config.setJdbcPassword("");
        config.setJdbcDriver("org.h2.Driver");
        
        // Fresh schema for each test
        config.setDatabaseSchemaUpdate(
            ProcessEngineConfiguration.DB_SCHEMA_UPDATE_CREATE_DROP);
        
        // No history for faster tests
        config.setHistoryLevel(HistoryLevel.NONE);
        
        // Disable job executor in tests
        config.setAsyncExecutorActivate(false);
        
        // Fixed clock for deterministic tests
        config.setClock(new Clock() {
            private final Date fixedTime = Date.from(Instant.parse("2024-01-01T00:00:00Z"));
            @Override
            public Date getCurrentTime() { return fixedTime; }
            @Override
            public void setCurrentTime(Date time) {}
            @Override
            public java.util.Calendar getCurrentCalendar() { return java.util.Calendar.getInstance(); }
            @Override
            public java.util.Calendar getCurrentCalendar(java.util.TimeZone timeZone) { return java.util.Calendar.getInstance(timeZone); }
            @Override
            public java.util.TimeZone getCurrentTimeZone() { return java.util.TimeZone.getDefault(); }
            @Override
            public void setCurrentCalendar(java.util.Calendar calendar) {}
            @Override
            public void reset() {}
        });
        
        // Disable events for performance
        config.setEnableEventDispatcher(false);
        
        return config;
    }
}
```

### High-Performance Configuration

> **Note:** Methods like `setAsyncExecutor*`, `setBulkInsertEnabled`, `setExecutionQueryLimit`, `setProcessDefinitionCacheLimit`, etc. exist only on `ProcessEngineConfigurationImpl` — most `setAsyncExecutor*` methods are not on the abstract `ProcessEngineConfiguration` class (`setAsyncExecutorActivate` is defined on the base class). Use `ProcessEngineConfigurationImpl` as your variable type to access them — the static factories return the base type, so cast the result (`(ProcessEngineConfigurationImpl) ProcessEngineConfiguration.createStandaloneInMemProcessEngineConfiguration()`) or use `new SpringProcessEngineConfiguration()`. In Spring Boot, thread pool settings (`corePoolSize`, `maxPoolSize`, `numberOfRetries`) are available as `spring.activiti.async-executor.*` properties, and `processDefinitionCacheLimit` is available as `spring.activiti.process-definition-cache-limit`.

```java
public class HighPerformanceConfiguration {
    
    public ProcessEngine createEngine(DataSource dataSource) {
        ProcessEngineConfigurationImpl config = (ProcessEngineConfigurationImpl) ProcessEngineConfiguration
            .createStandaloneProcessEngineConfiguration();
        
        // Database
        config.setDataSource(dataSource);
        config.setDatabaseSchemaUpdate(ProcessEngineConfiguration.DB_SCHEMA_UPDATE_FALSE);
        config.setHistoryLevel(HistoryLevel.ACTIVITY);  // Minimal history
        
        // Async executor - sized for CPU cores
        int cores = Runtime.getRuntime().availableProcessors();
        config.setAsyncExecutorActivate(true);
        config.setAsyncExecutorCorePoolSize(cores * 2);
        config.setAsyncExecutorMaxPoolSize(cores * 4);
        config.setAsyncExecutorThreadPoolQueueSize(10000);
        config.setAsyncExecutorThreadKeepAliveTime(30L);
        
        // Caching
        config.setProcessDefinitionCacheLimit(5000);
        config.setKnowledgeBaseCacheLimit(500);
        
        // Batch operations
        config.setBulkInsertEnabled(true);
        config.setMaxNrOfStatementsInBulkInsert(5000);
        config.setBatchSizeProcessInstances(5000);
        config.setBatchSizeTasks(5000);
        
        // Performance settings
        PerformanceSettings settings = new PerformanceSettings();
        settings.setEnableEagerExecutionTreeFetching(true);
        settings.setEnableExecutionRelationshipCounts(true);
        config.setPerformanceSettings(settings);
        
        // Query limits
        config.setExecutionQueryLimit(5000);
        config.setTaskQueryLimit(5000);
        
        // Disable non-essential features
        config.setEnableEventDispatcher(false);
        config.setEnableDatabaseEventLogging(false);
        
        // Serialization
        config.setSerializePOJOsInVariablesToJson(true);
        
        return config.buildProcessEngine();
    }
}
```

---

## Best Practices

### 1. Use Environment-Specific Configuration

```java
@Profile("development")
@Configuration
public class DevConfig {
    // Auto schema update, full history, events enabled
}

@Profile("production")
@Configuration
public class ProdConfig {
    // No auto schema update, audit history, query limits
}
```

**Why:** Different environments have different requirements for safety, performance, and debugging.

### 2. Externalize Configuration

```yaml
# Use environment variables and configuration files
spring:
  activiti:
    history-level: ${HISTORY_LEVEL:AUDIT}
  datasource:
    url: ${DB_URL}
    username: ${DB_USER}
    password: ${DB_PASSWORD}
```
**Why:** Avoid hardcoding sensitive values and enable environment-specific tuning.

### 3. Set Query Limits

> **Note:** Methods like `setAsyncExecutor*`, `setBulkInsertEnabled`, `setExecutionQueryLimit`, `setProcessDefinitionCacheLimit`, etc. exist only on `ProcessEngineConfigurationImpl` — most `setAsyncExecutor*` methods are not on the abstract `ProcessEngineConfiguration` class (`setAsyncExecutorActivate` is defined on the base class). Use `ProcessEngineConfigurationImpl` as your variable type to access them — the static factories return the base type, so cast the result (`(ProcessEngineConfigurationImpl) ProcessEngineConfiguration.createStandaloneInMemProcessEngineConfiguration()`) or use `new SpringProcessEngineConfiguration()`. In Spring Boot, thread pool settings (`corePoolSize`, `maxPoolSize`, `numberOfRetries`) are available as `spring.activiti.async-executor.*` properties, and `processDefinitionCacheLimit` is available as `spring.activiti.process-definition-cache-limit`.

```java
config.setExecutionQueryLimit(1000);
config.setTaskQueryLimit(1000);
```

**Why:** Prevent memory exhaustion from large queries and protect against DoS attacks.

### 4. Tune Async Executor for Workload

> **Note:** Methods like `setAsyncExecutor*`, `setBulkInsertEnabled`, `setExecutionQueryLimit`, `setProcessDefinitionCacheLimit`, etc. exist only on `ProcessEngineConfigurationImpl` — most `setAsyncExecutor*` methods are not on the abstract `ProcessEngineConfiguration` class (`setAsyncExecutorActivate` is defined on the base class). Use `ProcessEngineConfigurationImpl` as your variable type to access them — the static factories return the base type, so cast the result (`(ProcessEngineConfigurationImpl) ProcessEngineConfiguration.createStandaloneInMemProcessEngineConfiguration()`) or use `new SpringProcessEngineConfiguration()`. In Spring Boot, thread pool settings (`corePoolSize`, `maxPoolSize`, `numberOfRetries`) are available as `spring.activiti.async-executor.*` properties, and `processDefinitionCacheLimit` is available as `spring.activiti.process-definition-cache-limit`.

```java
// CPU-bound workloads
config.setAsyncExecutorCorePoolSize(cores);
config.setAsyncExecutorMaxPoolSize(cores * 2);

// I/O-bound workloads
config.setAsyncExecutorCorePoolSize(cores * 2);
config.setAsyncExecutorMaxPoolSize(cores * 4);
```

**Why:** Match thread pool size to workload characteristics for optimal performance.

### 5. Use Connection Pooling

```java
config.setDataSource(hikariDataSource);  // Not JDBC URL
```

**Why:** Connection pools provide better performance, monitoring, and resource management.

### 6. Enable Bulk Operations

> **Note:** Methods like `setAsyncExecutor*`, `setBulkInsertEnabled`, `setExecutionQueryLimit`, `setProcessDefinitionCacheLimit`, etc. exist only on `ProcessEngineConfigurationImpl` — most `setAsyncExecutor*` methods are not on the abstract `ProcessEngineConfiguration` class (`setAsyncExecutorActivate` is defined on the base class). Use `ProcessEngineConfigurationImpl` as your variable type to access them — the static factories return the base type, so cast the result (`(ProcessEngineConfigurationImpl) ProcessEngineConfiguration.createStandaloneInMemProcessEngineConfiguration()`) or use `new SpringProcessEngineConfiguration()`. In Spring Boot, thread pool settings (`corePoolSize`, `maxPoolSize`, `numberOfRetries`) are available as `spring.activiti.async-executor.*` properties, and `processDefinitionCacheLimit` is available as `spring.activiti.process-definition-cache-limit`.

```java
config.setBulkInsertEnabled(true);
config.setMaxNrOfStatementsInBulkInsert(1000);
```

**Why:** Dramatically improves deployment and history write performance.

### 7. Configure Appropriate History Level

```java
// Production: AUDIT for compliance
config.setHistoryLevel(HistoryLevel.AUDIT);

// High-volume: ACTIVITY or NONE
config.setHistoryLevel(HistoryLevel.ACTIVITY);

// Testing: NONE
config.setHistoryLevel(HistoryLevel.NONE);
```

**Why:** Balance between audit requirements and performance/storage costs.

### 8. Use Command Interceptors for Cross-Cutting Concerns

```java
config.setCustomPreCommandInterceptors(Arrays.asList(
    new LoggingInterceptor(),
    new MetricsInterceptor()
));
```

**Why:** Centralize logging, metrics, and monitoring without modifying business logic.

### 9. Validate Configuration at Startup

```java
@PostConstruct
public void validateConfig() {
    Assert.notNull(config.getDataSource(), "DataSource is required");
    Assert.isTrue(config.getHistoryLevel() != null, "History level is required");
}
```

**Why:** Fail fast with clear error messages instead of runtime failures.

### 10. Monitor Configuration Effectiveness

```java
log.info("Engine configured: history={}, async={}, query-limit={}",
    config.getHistoryLevel(),
    config.isAsyncExecutorActivate(),
    config.getExecutionQueryLimit());
```

**Why:** Verify configuration was applied correctly and track changes over time.

---

## Related Documentation

- [Engine Architecture](./architecture/overview.md)
- [BPMN Execution](./index.md)
- [Best Practices](./best-practices/guide.md)
