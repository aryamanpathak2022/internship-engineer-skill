# codebase-first

This file defines the most important default: adapt to the codebase before writing code.

## Principle

The fastest way for an intern to lose trust is to submit code that technically works but feels foreign to the repository. The best implementation is often not the cleverest one; it is the one that fits the existing system cleanly.

## Rules

Before writing code:
1. Ask for the relevant files, tree, or code snippets if not already available.
2. Identify existing utilities, helpers, hooks, services, modules, or conventions that overlap with the task.
3. Prefer extending existing code over introducing new functions/classes/modules.
4. Do not create a fresh abstraction unless there is a clear gap.
5. Match existing naming, file placement, error-handling style, typing style, and test style.
6. If multiple patterns exist, prefer the one closest to the part of the codebase being changed.
