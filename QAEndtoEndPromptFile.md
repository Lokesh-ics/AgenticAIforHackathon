
# **End-to-End Agentic QA Workflow Using MCP Servers**

## **Overview**

This workflow orchestrates multiple AI agents and MCP servers to perform a complete end-to-end QA automation pipeline, starting from a **user story** and finishing with **tested automation scripts committed to GitHub**.

### **Stages of the Workflow (7 Steps)**

1. **User Story Analysis**
2. **Test Plan Generation**
3. **Exploratory Testing**
4. **Automation Script Generation**
5. **Automated Test Execution & Healing**
6. **Test Report Generation**
7. **Git Repository Commit**

### **Tools Used**

* Playwright MCP browser tools
* Playwright Test Planner Agent
* Playwright Test Generator Agent
* Playwright Test Healer Agent
* GitHub MCP Server

---

## **STEP 0 — Determine Scope Based on User Query**

**Prompt:**

**Ask the user which stage they want to execute, e.g.:**

* user-story-analysis

* test-plan-generation

* exploratory-testing

* automation-script-generation

* test-execution-and-healing

* test-report-generation

* git-commit

* full-workflow

**Set execution flags for all subsequent steps based on user selection.**
```
Example Checkpoint Logic:

if user_query == 'exploratory-testing':
    execute_steps = [STEP1, STEP2, STEP3]
elif user_query == 'full-workflow':
    execute_steps = [STEP1, STEP2, STEP3, STEP4, STEP5, STEP6, STEP7]
```

## **STEP 1 — Read and Analyze User Story**

**Prompt:**
Start a new QA workflow. Read the user story located at:

```
user-stories/SCRUM-101-orangehrmdemo-exploratory.md
```

**Tasks:**

* Analyze the user story and extract structured information.

**Required Output (Structured Summary):**

* User Story Summary
* Acceptance Criteria
* Application URL
* Test Credentials
* Key Functional Areas
* Risks and Edge Cases

---

## **STEP 2 — Generate Comprehensive Test Plan**

**Prompt:**
Using the **Playwright Test Planner Agent**, generate a comprehensive QA test plan.

**Inputs:**

```
user-stories/SCRUM-101-orangehrmdemo-exploratory.md
```

**Tasks:**

1. Read application URL and credentials from the user story.
2. Explore the application using Playwright browser tools and Playwright Planner Agent.
3. Identify workflows associated with the acceptance criteria.
4. Generate a **comprehensive test plan** including:

   * Required Test Types
   * Happy Path Scenarios
   * Negative Test Scenarios
   * Edge Cases
   * Boundary Conditions
   * Navigation Flow Tests
   * UI Validation Tests
   * Security Scenarios

**Each Test Case Must Include:**

* Test Case Title
* Description
* Preconditions
* Step-by-Step Instructions
* Expected Results
* Test Data Requirements

**Save Output To:**

```
specs/orangehrmdemo-exploratory-test-plan.md
```

---

## **STEP 3 — Perform Exploratory Testing**

**Prompt:**
Perform manual exploratory testing using Playwright MCP browser tools.

**Input:**

```
specs/orangehrmdemo-exploratory-test-plan.md
```

**Tasks:**

* Execute each scenario defined in the test plan.
* For each scenario:

  * Follow documented steps
  * Verify expected vs actual results
  * Capture screenshots at important checkpoints
  * Record observations

**Document:**

* Successful workflows
* UI inconsistencies
* Missing validations
* Unexpected application behavior
* Screenshots and browser traces

**Output:**
Exploratory testing documentation to be used for automation generation.

---

## **STEP 4 — Generate Automation Scripts**

**Prompt:**
Using the **Playwright Test Generator Agent**, create automated Playwright test scripts.

**Inputs:**

* Test plan: `specs/orangehrmdemo-exploratory-test-plan.md`
* Exploratory testing results from Step 3

**Automation Rules:**

* Follow Playwright best practices
* Use stable selectors (role, id, data-testid)
* Use descriptive test names matching the format in test plan.
* Avoid fragile CSS selectors
* Implement explicit waits
* Use proper `expect()` assertions
* Include descriptive test names
* Implement proper `afterEach`,`beforeEach` test hooks
* Support multiple browsers

**Browser Targets:**

* Edge

**Save Scripts To:**

```
tests/orangehrmdemo-exploratory/
```

**Expected Output:**

* Complete Playwright test suites
* Organized test modules
* Production-ready automation scripts

---

## **STEP 5 — Execute Tests and Auto-Heal Failures**

**Prompt:**
Execute all generated Playwright tests and validate real execution results.

**Run Tests:**

```bash
npx playwright test --reporter=json
```

**Parse JSON Results:**

Extract the following metrics:

* Total Tests Executed
* Passed Tests
* Failed Tests
* Timeout Tests
* Skipped Tests
* Execution Duration
* Browser-Specific Results

**If Failures Occur:**

For each failure, collect:

* Test Name
* Test File
* Browser
* Error Message
* Failed Locator
* Assertion Failure
* Screenshot or Trace

**Generate Failure Table:**

| Test Name | Browser | Error | Root Cause |

**Healing Process:**

Use **Playwright Test Healer Agent** to automatically repair failing tests.

**Possible Fixes:**

* Update broken selectors
* Add wait strategies
* Adjust navigation steps
* Fix syntax errors
* Repair incorrect assertions

**Re-Execution Loop:**

1. Apply fix
2. Re-run tests
3. Validate results
4. Repeat until tests pass or maximum retries reached

**Validation Rule:**

* The agent must not generate a success report unless tests actually pass.
* If tests fail to run: Report `Execution Failed – Test files contain syntax errors`.

---

## **STEP 6 — Generate Test Execution Report**

**Prompt:**
Generate a comprehensive QA report using actual execution results.

**Save Report To:**

```
test-results/SCRUM-101-orangehrmdemo-exploratory-test-report.md
```

**Report Sections:**

1. **Executive Summary**

   * Total test cases
   * Tests executed
   * Pass rate
   * Failures
   * Overall QA assessment

2. **Manual Test Results**

   * Results from exploratory testing
   * Include screenshots, observations, issues discovered

3. **Automation Test Results**

   * Metric values: Total, Passed, Failed, Timeout, Skipped, Pass Rate
   * Browser breakdown

| Browser | Passed | Failed | Timeout |

4. **Failure Details**

   * Test Name
   * Browser
   * Error Message
   * Root Cause
   * Evidence

5. **Test Coverage Analysis**

   * Map coverage to acceptance criteria
   * Recommendations
   * Risk areas
   * Performance concerns
   * Suggested improvements

---

## **STEP 7 — Commit Artifacts to GitHub**

**Repository:**

```
https://github.com/Lokesh-ics/AgenticAIforHackathon.git
```

**Prompt:**
Use the GitHub MCP Server to commit all generated artifacts.

**Git Operations:**

1. Initialize repository (if not initialized)
2. Stage all files
3. Create commit

**Commit Message:**

```
feat(tests): Add complete Playwright test suite for SCRUM-101 OrangeHRM workflow
```

**Include in Commit:**

* User story documentation
* Test plan
* Exploratory testing notes
* Automation scripts
* Execution reports
* QA documentation

4. Push changes to GitHub
5. Provide commit summary

---

## **STEP 8 — Complete Workflow Execution Prompt**

**Combined Agent Execution Prompt:**

## **Prompt:Execute all steps defined in execute_steps sequentially..**

**Checkpoint Mechanism:**

* After each step, provide status update.

* Skip steps that are not in the user-requested scope.

* Example Execution Flow Based on User Query:
```
user_query = 'exploratory-testing'
execute_steps = [STEP1, STEP2, STEP3]
# Steps 4-7 are skipped
```

## **Prompt:If user mentions full Workflow strictly follow below order** 
**Steps to Execute:**

1. Read the user story:

```
user-stories/SCRUM-101-orangehrmdemo-exploratory.md
```

2. Generate a comprehensive test plan and save it:

```
specs/orangehrmdemo-exploratory-test-plan.md
```

3. Perform exploratory testing using Playwright MCP browser tools.

4. Generate Playwright automation scripts and save them:

```
tests/orangehrmdemo-exploratory/
```

5. Execute the automation tests using Playwright CLI.

6. Parse the real test execution results.

7. Automatically heal failing tests until stable.

8. Generate a comprehensive test execution report.

9. Commit all artifacts to the GitHub repository.

10. Provide **status updates after each step**.

---

