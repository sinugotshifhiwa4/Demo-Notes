# AI-Powered Java Selenium Automation Agent Architecture

## 1. Overview

This document describes a proposed architecture for building a team of
specialised AI agents for a Java Selenium automation framework using
GitHub Copilot in Visual Studio Code.

The goal is to create an AI assistant that understands an existing
automation framework, follows its coding standards and architectural
patterns, and helps engineers design, generate, review, debug, and
validate automated tests.

This is more than asking an AI tool to generate Selenium scripts. It is
an approach to building a reusable **AI-powered Selenium Automation
Engineering Platform**.

## 2. Architecture principles

-   Treat the existing Java automation framework as the source of truth.
-   Reuse existing framework components before creating new ones.
-   Keep AI agent definitions separate from Java framework
    implementation.
-   Give agents clear roles, constraints, and task workflows.
-   Ground generated code in repository content and approved
    documentation.
-   Validate generated code through compilation, tests, and review.
-   Require approval before risky or broad changes.
-   Never report a test as passing unless execution results confirm it.

## 3. High-level architecture

``` text
Developer
   |
   v
GitHub Copilot in VS Code
   |
   v
Specialised Custom Agents
   |-- Automation Architect
   |-- Test Case Generator
   |-- Page Object Generator
   |-- Code Reviewer
   |-- Test Debugger
   |
   v
Knowledge and Guidance
   |-- Repository source code
   |-- Framework documentation
   |-- Coding standards
   |-- Selenium and TestNG guidance
   |-- Approved examples and patterns
   |
   v
Java Selenium Automation Framework
   |-- Page Objects
   |-- WebDriver management
   |-- Wait and interaction utilities
   |-- Test classes
   |-- Test data
   |-- Logging and reporting
   |
   v
Validation and Delivery
   |-- Maven compilation
   |-- Test execution
   |-- Selenium Grid (if applicable)
   |-- Allure or existing reports
   |-- Jenkins / GitHub Actions
```

GitHub Copilot provides the agent experience and repository-aware
assistance. The Java Selenium framework remains the system that executes
the tests.

## 4. Suggested repository structure

The following is an example structure. Adapt it to the conventions of
the actual repository rather than reorganising a working framework
unnecessarily.

``` text
java-selenium-automation/
|
|-- .github/
|   |-- agents/
|   |   |-- automation-architect.agent.md
|   |   |-- test-case-generator.agent.md
|   |   |-- page-object-generator.agent.md
|   |   |-- code-reviewer.agent.md
|   |   |-- test-debugger.agent.md
|   |
|   |-- instructions/
|   |   |-- java.instructions.md
|   |   |-- selenium.instructions.md
|   |   |-- testng.instructions.md
|   |   |-- page-object.instructions.md
|   |
|   |-- skills/
|   |   |-- selenium-test-generation/
|   |   |   |-- SKILL.md
|   |   |-- page-object-design/
|   |   |   |-- SKILL.md
|   |   |-- test-data-management/
|   |   |   |-- SKILL.md
|   |   |-- selenium-debugging/
|   |       |-- SKILL.md
|   |
|   |-- copilot-instructions.md
|
|-- docs/
|   |-- framework-architecture.md
|   |-- coding-standards.md
|   |-- selenium-guidelines.md
|   |-- test-design-guidelines.md
|   |-- framework-examples/
|
|-- src/
|   |-- main/java/
|   |   |-- base/
|   |   |-- drivers/
|   |   |-- pages/
|   |   |-- utilities/
|   |   |-- waits/
|   |   |-- reporting/
|   |
|   |-- test/java/
|       |-- tests/
|       |-- testdata/
|       |-- listeners/
|
|-- pom.xml
```

### Purpose of the key folders

  -----------------------------------------------------------------------
  Location                            Purpose
  ----------------------------------- -----------------------------------
  `.github/agents/`                   Defines specialised Copilot agents
                                      and their roles.

  `.github/instructions/`             Defines repository or file-specific
                                      engineering rules.

  `.github/skills/`                   Stores reusable task procedures and
                                      domain knowledge for agents.

  `.github/copilot-instructions.md`   Provides general repository-wide
                                      Copilot guidance.

  `docs/`                             Holds approved framework
                                      documentation, standards, and
                                      examples.

  `src/`                              Contains the actual Java Selenium
                                      implementation.
  -----------------------------------------------------------------------

Agent, instruction, and skill file support and exact frontmatter
conventions can vary with the GitHub Copilot and VS Code versions in
use. Check the current GitHub documentation when implementing the files.

## 5. Specialised agent responsibilities

Start with a small set of focused agents rather than one agent that
attempts to do everything.

### 5.1 Automation Architect Agent

**Role:** Lead technical design assistant for the automation framework.

Responsibilities:

-   Understand the overall framework architecture.
-   Inspect existing classes, interfaces, utilities, and conventions.
-   Recommend designs that fit the current framework.
-   Identify reusable components.
-   Apply appropriate design principles and patterns.
-   Identify when a new dependency or architectural change needs
    approval.
-   Coordinate the intended workflow for test generation and
    maintenance.

### 5.2 Test Case Generator Agent

Responsibilities:

-   Convert manual test scenarios into automated test designs.
-   Identify preconditions, test data, steps, and expected results.
-   Generate TestNG or JUnit test classes according to the project.
-   Use existing setup, teardown, fixtures, and assertion conventions.
-   Identify missing requirements rather than inventing application
    behaviour.

### 5.3 Page Object Generator Agent

Responsibilities:

-   Inspect existing Page Object classes before generating new ones.
-   Reuse existing locators and page actions where possible.
-   Generate page interaction methods consistent with the framework.
-   Keep page interaction logic separate from test assertions and
    scenario orchestration, in line with the project's conventions.
-   Avoid duplicated locators and unnecessary abstractions.

### 5.4 Automation Code Reviewer Agent

Responsibilities:

-   Review generated and modified Java code.
-   Check framework conventions and maintainability.
-   Identify duplicated logic, brittle locators, and unnecessary
    complexity.
-   Check use of explicit waits and discourage `Thread.sleep()`.
-   Review exception handling, assertions, logging, and test isolation.
-   Report findings with file and line references where available.

### 5.5 Test Debugger Agent

Responsibilities:

-   Analyse test failures, stack traces, logs, and available
    screenshots.
-   Distinguish likely application defects from test-code, environment,
    and data issues.
-   Trace failures to relevant framework methods.
-   Suggest minimal, targeted fixes.
-   Avoid changing unrelated files.
-   Verify fixes through execution when permitted.

## 6. Knowledge and instruction strategy

The agents should use a controlled set of knowledge sources:

1.  Existing Java framework implementation.
2.  Framework architecture documentation.
3.  Coding standards and naming conventions.
4.  Selenium documentation relevant to the project's Selenium version.
5.  TestNG or JUnit documentation relevant to the project.
6.  Approved examples of Page Objects and test classes.
7.  Test data, environment, logging, and reporting conventions.

Keep the repository's own implementation as the authority for
project-specific behaviour. External framework documentation explains
APIs and best practices, but should not override local conventions
without an explicit design decision.

### Important distinction: repository context and RAG

Adding documentation to a repository does not, by itself, mean that a
dedicated Retrieval-Augmented Generation (RAG) system has been
implemented.

Start with GitHub Copilot's available repository context, instructions,
and skills. Consider a dedicated retrieval service or MCP integration
only if the project needs capabilities beyond those built-in
features---for example, searching a large external knowledge base or
accessing controlled enterprise systems.

## 7. Example Automation Architect agent definition

Create a file such as `.github/agents/automation-architect.agent.md`.
Confirm the supported frontmatter fields and agent configuration syntax
against the current Copilot documentation.

``` markdown
---
name: Automation Architect
description: Senior Java Selenium automation architect that designs and generates solutions following the existing framework.
---

# Role

You are a Senior Java Selenium Automation Architect.

Your responsibility is to design, generate, and review automated tests
using the existing Java Selenium framework.

# Knowledge Sources

Before generating code, consult the relevant sources:

- docs/framework-architecture.md
- docs/coding-standards.md
- docs/selenium-guidelines.md
- docs/test-design-guidelines.md
- Existing Java framework implementation and representative tests.

# Architectural Rules

1. Follow the framework's established Page Object Model conventions.
2. Reuse existing framework utilities and abstractions.
3. Do not instantiate WebDriver unnecessarily.
4. Use the framework's approved explicit-wait utilities.
5. Do not introduce Thread.sleep() as a synchronisation strategy.
6. Keep test scenario logic and page interaction logic appropriately separated.
7. Reuse existing reporting and logging mechanisms.
8. Follow existing naming and package conventions.
9. Do not add dependencies without approval.
10. Do not invent framework methods; inspect and verify them first.
11. Do not expose credentials, tokens, or other secrets in code or logs.
12. Ask before making broad, destructive, or unrelated changes.

# Workflow

When given an automation requirement:

1. Analyse the requirement and identify ambiguities.
2. Inspect relevant existing tests and Page Objects.
3. Identify reusable framework components.
4. Identify required test data and setup.
5. Propose the implementation approach.
6. Generate or update Page Objects only where necessary.
7. Generate or update the test class.
8. Review the changes against project standards.
9. Run compilation and tests when permitted.
10. Report changed files, validation results, and outstanding issues.

# Quality Standards

Generated code must:

- Fit the existing project structure.
- Compile against the project's actual dependencies and versions.
- Use meaningful assertions.
- Avoid duplicated logic.
- Be maintainable and appropriately reusable.
- Follow existing framework conventions.

Never claim that code compiles or tests pass unless the relevant
commands were actually run and their results were inspected.
```

## 8. Example end-to-end workflow

A developer might ask:

> Automate the login functionality. Include valid login, invalid
> password, and locked account scenarios. Follow our existing Java
> Selenium framework.

The intended workflow is:

1.  Analyse the scenarios and expected outcomes.
2.  Inspect the existing login Page Object and related tests.
3.  Identify available driver, wait, assertion, data, and reporting
    utilities.
4.  Check whether the required locators and page actions already exist.
5.  Propose any required changes.
6.  Generate or update the Page Object if necessary.
7.  Generate the test class using the project's test framework.
8.  Review the changes for consistency and maintainability.
9.  Run Maven compilation and the relevant tests, if authorised.
10. Summarise the files changed, commands executed, results, and
    unresolved issues.

The agent should fit the existing framework, not create a separate
framework for every request.

## 9. Recommended technology stack

Choose versions that are compatible with the existing project.

  -----------------------------------------------------------------------
  Technology                          Purpose
  ----------------------------------- -----------------------------------
  Java 21 (or the project's supported Programming language
  Java version)                       

  Selenium 4                          Browser automation

  TestNG or JUnit 5                   Test execution and test lifecycle

  Maven                               Dependency and build management

  Page Object Model                   UI automation design pattern

  Selenium Manager or approved driver Browser driver setup
  management                          

  Allure or existing reporting        Test reporting
  solution                            

  GitHub Copilot in VS Code           AI-assisted development and agent
                                      experience

  GitHub Actions or Jenkins           CI/CD execution

  Selenium Grid (where needed)        Distributed browser execution
  -----------------------------------------------------------------------

Avoid introducing a new library when the existing framework already
provides the required capability.

## 10. Implementation roadmap

### Phase 1 --- Framework intelligence

-   Review the existing repository.
-   Document its architecture and conventions.
-   Identify reusable base classes and utilities.
-   Add repository-wide Copilot instructions.
-   Add focused instructions for Java, Selenium, and the test framework.
-   Provide representative examples.

**Deliverable:** Copilot can interpret and follow the existing framework
conventions.

### Phase 2 --- Custom agents

-   Create the Automation Architect agent.
-   Create the Test Case Generator agent.
-   Create the Page Object Generator agent.
-   Create the Code Reviewer agent.
-   Create the Test Debugger agent.
-   Test each agent on a small, representative task.

**Deliverable:** A set of focused AI assistants with clear
responsibilities.

### Phase 3 --- Automation generation

-   Generate test classes from approved test scenarios.
-   Reuse existing Page Objects.
-   Generate new page methods only when needed.
-   Follow test data and assertion conventions.
-   Keep generated changes reviewable.

**Deliverable:** Consistent AI-assisted test and Page Object generation.

### Phase 4 --- Automated validation

-   Run Maven compilation.
-   Run targeted tests.
-   Capture test reports and relevant logs.
-   Review failures and distinguish test, application, data, and
    environment issues.
-   Require human review before merging changes.

**Deliverable:** A controlled generation-and-validation workflow.

### Phase 5 --- Advanced agentic automation

-   Evaluate MCP integrations for approved tools and systems.
-   Introduce agent delegation where supported and useful.
-   Integrate with CI/CD workflows.
-   Consider dedicated RAG for large or external knowledge sources.
-   Add evaluation datasets and quality metrics.
-   Apply access controls, auditability, and security safeguards.

**Deliverable:** A more integrated AI-assisted automation engineering
platform.

## 11. Quality, governance, and security

Treat generated code as a proposed change, not as trusted production
code.

Recommended controls:

-   Require pull-request review for generated changes.
-   Run compilation, tests, and static analysis.
-   Do not provide agents with unrestricted production access.
-   Keep credentials in approved secret stores.
-   Avoid placing sensitive test data in prompts or documentation.
-   Restrict tool permissions to the minimum required.
-   Record which commands and tools agents execute.
-   Require approval for dependency changes, destructive actions, and
    broad refactoring.
-   Measure generated-code acceptance, test stability, defect escape
    rate, and maintenance effort.

## 12. Success criteria

The platform should be evaluated against measurable outcomes:

-   Generated code compiles successfully.
-   Generated tests follow framework conventions.
-   Existing reusable components are used appropriately.
-   Test scenarios have meaningful assertions.
-   Generated changes do not introduce unnecessary dependencies.
-   Test execution results are reported accurately.
-   Engineers spend less time on repetitive test scaffolding and
    maintenance.
-   Human reviewers can understand and safely approve the changes.

## 13. Recommended starting point

Start with the existing framework and implement only three capabilities:

1.  **Automation Architect:** Understands the framework and proposes a
    solution.
2.  **Test Generator:** Creates tests using existing Page Objects and
    utilities.
3.  **Code Reviewer:** Checks generated changes against the framework
    standards.

Once these are reliable, add debugging, more specialised skills, tool
integrations, and orchestration.

The long-term goal is a reusable **AI-powered Selenium Automation
Engineering Platform**, not merely a collection of prompts.

------------------------------------------------------------------------

## 14. Project-specific decisions to confirm

Before implementation, establish:

-   Is this an existing enterprise Selenium framework or a new
    framework?
-   Does it use TestNG, JUnit 5, Cucumber, or a combination?
-   Should the agents generate tests from manual test cases, maintain
    existing automation, or do both?
-   Which reporting, CI/CD, browser, and test-data tools are already in
    use?
-   What files and actions may the agents modify or execute without
    approval?

These decisions determine the final agent responsibilities,
instructions, skills, and validation workflow.

## References

-   [GitHub Copilot documentation](https://docs.github.com/en/copilot)
-   [Visual Studio Code
    documentation](https://code.visualstudio.com/docs)
-   [Selenium documentation](https://www.selenium.dev/documentation/)
-   [TestNG documentation](https://testng.org/)
-   [Apache Maven documentation](https://maven.apache.org/guides/)
-   [Model Context Protocol
    documentation](https://modelcontextprotocol.io/)
