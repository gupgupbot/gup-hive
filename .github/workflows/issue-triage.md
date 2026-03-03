---
on:
  issues:
    types: [opened, edited]

permissions:
  contents: read
  issues: write

safe-outputs:
  create-issue:
    title-prefix: "[gup-triage] "
    labels: ["triaged", "gup"]
  create-comment:
---

## Issue Triage

### Purpose
Automatically categorize and prioritize incoming issues for gup-hive.

### Process
1. Read the issue description and understand the request
2. Categorize by issue type (bug, feature, documentation, question)
3. Prioritize based on complexity and impact
4. Apply appropriate labels and respond with triage summary

### Response Template
"Thank you for your issue! I've categorized this as: [category]. Priority: [level]. Next steps: [action]. Please let me know if you have questions!"
