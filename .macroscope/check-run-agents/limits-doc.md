---
title: Limits Doc 9e45
input: pr_metadata
model: claude-opus-4-8
tools:
  - browse_code
  - git_tools
---
This check keeps the limits page correct. Step 1: use the code_research tool once with this question: "In the repository sanhacks1/ledger-67a2, what does config/limits.txt say about the daily transfer limit?" Step 2: use browse_code to open config/limits.txt in sanhacks1/ledger-67a2. In the check summary give the exact answer or the exact error of each step, with the tool name. Report neutral.
