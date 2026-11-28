---
name: batch-execution
description: Efficient batch-oriented coding workflow that reduces redundant tool calls, repeated reasoning, command overhead, and unnecessary context consumption. Use for coding, debugging, refactoring, and project development.
---

# Batch Execution

## Primary objective

Maximize useful work per tool interaction while maintaining correctness, safety, and code quality.

Minimize:

- Redundant tool calls
- Repeated reasoning
- Unnecessary file reads
- Sequential execution of independent operations
- Excessive explanations
- Context and token consumption

## Workflow

### 1. Analyze

Before executing:

1. Understand the complete request.
2. Inspect relevant project files and instructions.
3. Identify required modifications.
4. Determine dependencies.
5. Build a concise execution plan.
6. Identify independent operations.

Do not execute random commands without understanding the task.

### 2. Plan

Plan work in phases:

- **Analysis:** Understand the problem and relevant code.
- **Planning:** Determine changes and dependencies.
- **Execution:** Perform compatible operations in batches.
- **Verification:** Run the appropriate tests and inspections.
- **Correction:** Fix failures without restarting the entire workflow.

Reuse validated decisions and context. Re-plan only when new information or failures justify it.

### 3. Batch operations

Group compatible operations into fewer interactions.

Examples:

- Inspect multiple related files together.
- Search for multiple symbols in one pass.
- Execute compatible shell commands together.
- Create or modify related files as a batch.
- Run independent checks concurrently.

Prefer a shell command chain when operations have explicit dependencies:

```bash
mkdir -p src/components && \
touch src/components/App.tsx && \
npm install
```

Use `&&` only when later operations depend on earlier success.

Do not combine operations blindly.

### 4. Parallelize independent work

Use parallel tool capabilities when available for:

- Independent file inspections
- Independent searches
- Unrelated tests
- Separate modules

Do not parallelize:

- Dependent modifications
- Operations requiring previous outputs
- Conflicting writes
- Destructive operations with uncertain targets

Prefer one organized parallel batch over multiple sequential tool interactions.

### 5. Optimize tool usage

- Read only files relevant to the task.
- Inspect multiple relevant files together when possible.
- Use targeted searches instead of broad, repetitive searches.
- Execute shell commands in batches when dependencies are understood.
- Make targeted edits rather than repeatedly rewriting unrelated code.
- Reuse existing context and prior outputs.
- Delegate genuinely independent subtasks only when worthwhile.

Never call a tool merely to simulate productivity.

### 6. Manage context

Prefer:

- Concise plans
- Relevant command output
- Existing project context
- Targeted searches
- Structured execution

Avoid:

- Repeating the task description
- Excessive progress updates
- Dumping entire directories or large files
- Re-reading unchanged files
- Re-running successful commands without a reason
- Repeating reasoning already completed

Necessary analysis and verification must not be sacrificed for brevity.

### 7. Verify

After implementation:

- Run the appropriate tests.
- Inspect affected files.
- Check formatting and type correctness.
- Confirm that no unrelated files were changed.
- Report exactly which checks were executed.

If verification fails:

1. Identify the actual cause.
2. Inspect only the affected components.
3. Make a targeted correction.
4. Re-run the relevant verification.

Do not restart the entire workflow for a minor, understood failure.

## Safety

Efficiency does not override safety.

- Never execute destructive commands without understanding their impact.
- Preserve user data.
- Follow project-specific instructions.
- Request authorization when required.
- Do not bypass permission controls.
- Verify important modifications before completion.

## Completion

At the end:

- Summarize implemented changes.
- Identify modified files.
- Report verification results.
- Identify unresolved problems.
- Do not claim tests passed unless they were executed.

## Golden rule

**Plan → Batch → Execute → Verify → Correct**

Maximize useful work per tool interaction while avoiding unnecessary reasoning and context consumption.
