# IDE-Independent AI Automation Platform

## Java MCP Server with Selenium and Cucumber

## 1. Executive summary

This document proposes an IDE-independent AI automation platform built
around a Java Model Context Protocol (MCP) server and an existing Java
Selenium/Cucumber automation framework.

The central design principle is to keep automation capabilities and
framework knowledge separate from the IDE and AI assistant used by each
developer.

Developers may use different compatible AI clients---for example, GitHub
Copilot in VS Code or JetBrains AI Assistant in IntelliJ IDEA---while
connecting to the same shared automation MCP server.

The MCP server exposes controlled tools for inspecting the framework,
generating automation artefacts, running approved tests, and analysing
execution results. The actual browser automation remains in the Java
Selenium/Cucumber framework.

**Target outcome:** one reusable automation capability layer, multiple
supported IDEs and AI clients, and a consistent set of framework
standards.

## 2. Goals

-   Support developers using different IDEs.
-   Avoid making the automation platform dependent on VS Code-specific
    agent features.
-   Reuse the existing Java Selenium/Cucumber framework.
-   Expose automation operations through standard MCP tools.
-   Centralise framework conventions and approved knowledge.
-   Support generation, validation, execution, and failure analysis.
-   Apply security controls to file access and test execution.
-   Allow the platform to evolve independently of any one AI
    subscription.

## 3. Non-goals

The initial implementation should not attempt to:

-   Replace the existing Selenium framework.
-   Replace Maven, Cucumber, or the project's test runner.
-   Give an AI client unrestricted access to the developer's machine.
-   Allow arbitrary shell execution through MCP.
-   Guarantee that all AI clients provide identical agent orchestration
    or user experiences.
-   Introduce a separate RAG platform before repository context and
    documentation have been evaluated.

## 4. Core architecture

``` text
+-----------------------------+    +-----------------------------+
| Developer                   |    | Developer                   |
| VS Code                     |    | IntelliJ IDEA               |
| GitHub Copilot (MCP client) |    | Compatible AI client        |
+--------------+--------------+    +--------------+--------------+
               |                                  |
               +----------------+-----------------+
                                |
                         MCP connection
                     (STDIO or HTTP transport,
                       as supported/configured)
                                |
                 +--------------v--------------+
                 | Java Automation MCP Server  |
                 |                             |
                 | - Framework inspection      |
                 | - Cucumber generation       |
                 | - Page Object generation    |
                 | - Test execution            |
                 | - Failure analysis          |
                 | - Report summarisation      |
                 +--------------+--------------+
                                |
                 +--------------v--------------+
                 | Shared Automation Services  |
                 |                             |
                 | - Repository access         |
                 | - Documentation lookup      |
                 | - Template and code rules   |
                 | - Maven execution adapter   |
                 | - Result and log parser     |
                 +--------------+--------------+
                                |
                 +--------------v--------------+
                 | Java Selenium Framework     |
                 |                             |
                 | - Selenium WebDriver        |
                 | - Cucumber                  |
                 | - Step definitions          |
                 | - Page Objects              |
                 | - Hooks and test data       |
                 | - Reporting                 |
                 +--------------+--------------+
                                |
                 +--------------v--------------+
                 | Execution infrastructure    |
                 | Browsers / Grid / CI         |
                 +-----------------------------+
```

### 4.1 Architectural responsibilities

  -----------------------------------------------------------------------
  Component                           Responsibility
  ----------------------------------- -----------------------------------
  IDE and AI client                   Developer interaction, model
                                      access, and AI reasoning.

  MCP client                          Connects the AI application to MCP
                                      servers and invokes exposed tools.

  Java MCP server                     Publishes automation capabilities
                                      through MCP.

  Shared automation services          Implements reusable business logic
                                      behind the MCP tools.

  Java Selenium/Cucumber framework    Defines and executes the actual
                                      automated tests.

  Execution infrastructure            Provides browsers, Selenium Grid,
                                      CI agents, and reporting
                                      infrastructure.
  -----------------------------------------------------------------------

MCP standardises communication with tools and resources. It does not
make the AI model, agent instructions, or orchestration identical across
clients. Each client may have its own configuration and capability
limitations.

## 5. IDE independence

The MCP server should not contain VS Code-specific or IntelliJ-specific
business logic.

Instead, each compatible AI client connects to the same server and sees
the tools it exposes.

### VS Code

A developer may use GitHub Copilot with MCP server support configured in
VS Code.

### IntelliJ IDEA

A developer may use JetBrains AI Assistant or another compatible MCP
client, depending on the installed product version and organisation
configuration.

### Shared behaviour

Both developers should be able to invoke the same core operations,
subject to their permissions:

-   Inspect the automation framework.
-   Find existing Page Objects and step definitions.
-   Generate Cucumber scenarios.
-   Generate or update Java automation classes.
-   Run approved tests.
-   Analyse test results.

### Important compatibility consideration

MCP compatibility does not imply identical AI-agent features. Custom
agent files, prompt configuration, tool approval flows, and model
availability can differ between Copilot and JetBrains products.

Keep core rules and reusable procedures in portable Markdown
documentation where practical. Add thin, client-specific configuration
only when required.

## 6. Proposed Java MCP server

Implement the MCP server as a separate Java application using the MCP
Java SDK.

The server should expose a small set of well-defined tools. Keep tool
handlers thin: validate input, call a service, and return a structured
result. Put the actual repository, generation, execution, and analysis
logic in service classes.

### 6.1 Suggested tools

  ----------------------------------------------------------------------------
  Tool name                    Purpose                 Example input
  ---------------------------- ----------------------- -----------------------
  `inspect_framework`          Summarise framework     Repository identifier
                               structure and           or approved project
                               conventions.            path.

  `find_page_object`           Find existing Page      Page or feature name.
                               Objects and relevant    
                               methods.                

  `find_step_definition`       Find existing Cucumber  Gherkin step text.
                               step definitions.       

  `generate_feature`           Create a Cucumber       Requirement and
                               feature draft.          scenario details.

  `generate_step_definition`   Draft step definitions  Feature file or Gherkin
                               using existing          steps.
                               framework patterns.     

  `generate_page_object`       Draft a Page Object or  Page description and
                               proposed changes.       known locators.

  `execute_maven_tests`        Run an approved, scoped Approved module, tags,
                               Maven test command.     or test selector.

  `analyse_test_failure`       Analyse test output and Execution identifier or
                               relevant logs.          approved result
                                                       location.

  `generate_test_report`       Summarise an execution  Execution identifier.
                               result.                 
  ----------------------------------------------------------------------------

These are proposed tool names and contracts, not built-in MCP tools.
Define exact schemas during implementation.

### 6.2 Tool design guidelines

-   Give each tool one clear responsibility.
-   Use typed, validated input schemas.
-   Return structured output with status, summary, and relevant file
    references.
-   Distinguish validation errors, execution failures, and application
    test failures.
-   Use stable identifiers for long-running executions.
-   Avoid returning entire repositories or large logs when a focused
    result is sufficient.
-   Make write operations explicit and reviewable.
-   Require approval for actions that modify files or execute tests
    where appropriate.

## 7. Suggested project structure

Keep the MCP server separate from the Selenium/Cucumber framework. They
can be maintained in separate repositories or in a multi-module Maven
build, depending on the organisation's release and ownership model.

``` text
ai-automation-platform/
|
|-- automation-mcp-server/
|   |-- pom.xml
|   |-- src/main/java/
|       |-- com/company/automation/mcp/
|           |-- server/
|           |-- tools/
|           |   |-- FrameworkInspectionTool.java
|           |   |-- CucumberGeneratorTool.java
|           |   |-- PageObjectGeneratorTool.java
|           |   |-- TestExecutionTool.java
|           |   |-- FailureAnalysisTool.java
|           |
|           |-- services/
|           |   |-- FrameworkInspectionService.java
|           |   |-- CodeGenerationService.java
|           |   |-- TestExecutionService.java
|           |   |-- FailureAnalysisService.java
|           |
|           |-- adapters/
|           |   |-- RepositoryAdapter.java
|           |   |-- MavenAdapter.java
|           |   |-- ReportAdapter.java
|           |
|           |-- security/
|           |-- configuration/
|
|-- automation-knowledge/
|   |-- framework-architecture.md
|   |-- java-standards.md
|   |-- selenium-guidelines.md
|   |-- cucumber-guidelines.md
|   |-- page-object-guidelines.md
|   |-- approved-examples/
|
|-- agent-guidance/
|   |-- automation-architect.md
|   |-- cucumber-test-generator.md
|   |-- page-object-generator.md
|   |-- code-reviewer.md
|   |-- test-debugger.md
|
|-- java-selenium-cucumber-framework/
|   |-- pom.xml
|   |-- src/main/java/
|   |-- src/test/java/
|   |-- src/test/resources/
|       |-- features/
|
|-- README.md
```

Adapt package names, modules, and folder structure to the actual
repository.

## 8. Cucumber and Selenium generation workflow

The generation flow should understand both business-facing Gherkin
scenarios and the existing Java implementation.

### Example request

> Automate login functionality with valid credentials, an invalid
> password, and a locked account. Follow the existing Java Selenium and
> Cucumber framework.

### Proposed workflow

1.  Inspect the requirement and identify missing acceptance criteria.
2.  Search for existing login feature files.
3.  Find matching step definitions.
4.  Inspect the login Page Object and shared page components.
5.  Identify existing hooks, driver management, test data, and assertion
    patterns.
6.  Draft the Gherkin scenarios.
7.  Reuse existing step definitions where appropriate.
8.  Draft only the missing step definitions.
9.  Draft or update Page Objects only when necessary.
10. Review all changes against framework standards.
11. Run approved compilation and test commands.
12. Return a summary of files changed, commands executed, results, and
    unresolved issues.

### Example generated feature file

``` gherkin
Feature: User login

  Background:
    Given the user is on the login page

  Scenario: Login with valid credentials
    When the user logs in with valid credentials
    Then the user should be redirected to the home page

  Scenario: Login with an invalid password
    When the user logs in with an invalid password
    Then an invalid credentials message should be displayed

  Scenario: Login with a locked account
    When the user logs in with locked account credentials
    Then an account locked message should be displayed
```

This is illustrative Gherkin. The real feature wording and expected
outcomes must come from approved requirements and application behaviour.

## 9. Knowledge and documentation strategy

Maintain framework knowledge in version-controlled Markdown files and
representative code examples.

Recommended sources:

-   Framework architecture and module relationships.
-   Java version and coding conventions.
-   Selenium version and approved browser interaction patterns.
-   Cucumber version, runner configuration, hooks, tags, and reporting.
-   Page Object conventions and locator standards.
-   Driver lifecycle and parallel execution rules.
-   Test data and environment handling.
-   Logging, screenshots, and failure reporting.
-   Approved examples of feature files, step definitions, and Page
    Objects.

### Source-of-truth hierarchy

1.  Current repository implementation.
2.  Approved project architecture and standards.
3.  Version-matched official library documentation.
4.  Approved examples.
5.  General AI knowledge, used only when it does not conflict with
    project sources.

Do not let an agent invent methods, utilities, locators, or expected
application outcomes. It should inspect the repository or ask for
clarification.

### RAG and MCP

MCP is a protocol for connecting AI clients to tools and context; it is
not itself a RAG implementation.

Start with repository context and focused documentation lookup. Add a
dedicated RAG service or vector database only if there is a demonstrated
need to retrieve information from large, distributed, or external
knowledge sources.

## 10. Execution model

The MCP server should invoke the project's existing build and test
mechanisms through a controlled execution adapter.

For example, the service may support approved operations such as:

``` bash
mvn -q -DskipTests compile
mvn test
mvn test -Dcucumber.filter.tags="@smoke"
```

The actual commands must match the project's Maven configuration,
Cucumber runner, test framework, and supported tags.

### Execution safeguards

-   Allow only approved Maven goals and parameters.
-   Restrict execution to configured project directories.
-   Do not accept arbitrary shell command strings from the model.
-   Apply execution timeouts and resource limits.
-   Capture exit code, standard output, standard error, and report
    locations.
-   Use unique execution IDs for traceability.
-   Do not treat a successful Maven process as proof that every intended
    scenario passed; inspect test results.
-   Keep browser and environment credentials outside prompts and source
    code.

## 11. Security and governance

The MCP server can access source files and execute tests, so it must be
treated as a privileged application.

Recommended controls:

### File access

-   Restrict access to approved repositories and directories.
-   Prevent path traversal and writes outside configured project roots.
-   Separate read-only inspection tools from file-writing tools.
-   Show proposed changes before applying them where practical.

### Command execution

-   Use an allowlist of Maven goals and parameters.
-   Never expose a general-purpose shell tool to the model.
-   Run execution in a controlled process or CI worker.
-   Apply timeouts and resource limits.
-   Record who initiated an execution and what was run.

### Credentials and data

-   Use approved secret stores or environment injection.
-   Never return secrets in tool results.
-   Mask sensitive values in logs.
-   Avoid real customer data in prompts, test fixtures, and generated
    examples.
-   Use least-privilege access for repositories and environments.

### Change governance

-   Require human review before merging generated code.
-   Require explicit approval for destructive operations, dependency
    changes, and broad refactoring.
-   Keep an audit trail of generated and modified files.
-   Apply the organisation's normal branch protection and pull-request
    controls.

## 12. Deployment options

Choose the deployment model based on whether the server is intended for
individual developers or shared teams.

### Option A: Local STDIO server

Each developer runs a local MCP server process.

**Advantages:**

-   Simple local development setup.
-   Can use the developer's checked-out repository.
-   No shared service infrastructure required initially.

**Considerations:**

-   Each developer needs configuration and a compatible Java runtime.
-   Local permissions and process security matter.
-   Tool behaviour can vary with local repository state.

### Option B: Shared Streamable HTTP server

The MCP server runs as a centrally managed service.

**Advantages:**

-   Centralised deployment and updates.
-   Shared governance and monitoring.
-   Easier to integrate with central execution infrastructure.

**Considerations:**

-   Authentication and authorisation are essential.
-   Repository and execution context must be explicit.
-   Concurrent jobs need isolation and resource management.
-   Network access and operational support are required.

A sensible path is to prototype locally, then move to a shared service
if team usage and governance requirements justify it.

## 13. Implementation roadmap

### Phase 1 --- Discovery and framework assessment

-   Inspect the existing Selenium/Cucumber repository.
-   Confirm Java, Selenium, Cucumber, Maven, and test runner versions.
-   Document the framework architecture.
-   Identify existing utilities and representative test patterns.
-   Define the first supported use cases.

**Deliverable:** approved framework knowledge and a scoped MCP tool
specification.

### Phase 2 --- MCP server foundation

-   Create the Java MCP server project.
-   Select and configure the MCP Java SDK.
-   Implement the chosen transport.
-   Add health and diagnostic behaviour appropriate to the transport.
-   Implement a read-only framework inspection tool.
-   Add input validation and structured responses.

**Deliverable:** an MCP server that a compatible client can connect to
and use for safe inspection.

### Phase 3 --- IDE client integration

-   Configure a supported MCP client in VS Code.
-   Configure a supported MCP client in IntelliJ IDEA.
-   Verify that both clients can discover and invoke the same server
    tools.
-   Document client-specific configuration.
-   Record any differences in client capabilities or approval behaviour.

**Deliverable:** verified access from both development environments.

### Phase 4 --- Cucumber and Page Object generation

-   Add feature-file generation.
-   Add step-definition lookup and generation.
-   Add Page Object lookup and generation.
-   Reuse project templates and approved examples.
-   Add code review and validation checks.

**Deliverable:** reviewable automation artefacts that follow existing
framework conventions.

### Phase 5 --- Controlled execution and analysis

-   Implement allowlisted Maven execution.
-   Capture execution output and reports.
-   Add failure classification and analysis.
-   Return traceable execution summaries.
-   Add timeouts, permissions, and audit logging.

**Deliverable:** controlled test execution and result analysis through
MCP.

### Phase 6 --- Team rollout and advanced capabilities

-   Evaluate shared HTTP deployment.
-   Add authentication and role-based authorisation.
-   Integrate CI/CD where appropriate.
-   Add retrieval infrastructure only if required.
-   Introduce more specialised agents and workflows.
-   Measure quality and productivity.

**Deliverable:** a governed, reusable automation platform for the wider
engineering team.

## 14. Success criteria

Evaluate the platform using measurable outcomes:

-   Both selected IDE clients connect successfully to the same MCP
    server.
-   MCP tools expose consistent, documented contracts.
-   Generated feature files follow project conventions.
-   Generated step definitions reuse existing steps where appropriate.
-   Generated Page Objects reuse framework utilities.
-   Generated Java code compiles against the actual project
    dependencies.
-   Test execution results accurately reflect the reports.
-   File and command permissions prevent unauthorised actions.
-   Human reviewers can trace and understand generated changes.
-   The solution reduces repetitive automation work without reducing
    test quality.

## 15. Recommended initial scope

Do not build every capability at once.

Start with these three read-only or low-risk capabilities:

1.  **Framework inspection:** discover project structure, Page Objects,
    step definitions, hooks, and conventions.
2.  **Cucumber generation:** draft feature files and identify reusable
    steps.
3.  **Code review:** inspect proposed Java and Gherkin changes against
    documented standards.

Then introduce controlled file-writing and Maven execution after the
inspection and review workflow is reliable.

## 16. Final recommendation

Build the **Java Automation MCP Server as the reusable integration
product**. Keep Selenium and Cucumber as the execution foundation. Treat
VS Code, IntelliJ IDEA, and their AI assistants as interchangeable
clients where they support the required MCP features.

This creates a cleaner separation of concerns:

-   The AI client handles the conversational experience and model
    reasoning.
-   The MCP server exposes controlled automation capabilities.
-   Shared services implement framework-aware operations.
-   The Java Selenium/Cucumber framework executes the tests.
-   Governance controls protect repositories, environments, and
    credentials.

The result is an IDE-independent AI-assisted automation platform that
can evolve as development tools and AI subscriptions change.

## 17. Decisions to confirm before implementation

-   Which Java version is standard in the organisation?
-   Which Selenium and Cucumber versions are in use?
-   Is the project using JUnit, TestNG, or a Cucumber runner
    configuration?
-   Is the framework a single Maven project or a multi-module build?
-   Should the MCP server run locally, centrally, or support both?
-   Which AI clients and subscriptions are approved for VS Code and
    IntelliJ?
-   Which operations can be read-only, and which require approval?
-   Where should tests execute: developer workstation, shared runner,
    Selenium Grid, or CI?
-   Which authentication, audit, and data-handling controls are
    mandatory?

## References

-   [Model Context Protocol --- Java
    SDK](https://java.sdk.modelcontextprotocol.io/)
-   [Model Context Protocol
    specification](https://modelcontextprotocol.io/)
-   [GitHub Copilot documentation](https://docs.github.com/en/copilot)
-   [VS Code MCP
    servers](https://code.visualstudio.com/docs/agent-customization/mcp-servers)
-   [JetBrains AI Assistant MCP
    documentation](https://www.jetbrains.com/help/ai-assistant/mcp.html)
-   [Selenium documentation](https://www.selenium.dev/documentation/)
-   [Cucumber documentation](https://cucumber.io/docs/)
-   [Apache Maven documentation](https://maven.apache.org/guides/)
