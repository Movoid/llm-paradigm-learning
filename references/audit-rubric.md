# Note Review Rubric

Review the current Markdown against the learner's goal and the scope they asked for. For a full review or a substantial reorganization, read the complete note; earlier findings help guide the review, but old line numbers and diffs alone can miss new problems.

## What to check

- **Facts and causality.** Verify mechanisms, conditions, ordering, and conclusions. Flag a missing reasoning step when it changes the decision or leaves the explanation misleading.
- **Assumptions and boundaries.** Identify the inputs, environment, versions, or failure cases that change the advice. Distinguish a specification guarantee from observed implementation behavior.
- **Usefulness for solving problems.** Where a section is intended to teach a decision, check whether it explains when to use the technique and how to recognize when it will fail. Keep useful reference sections. Comment on organization when it affects understanding or the learner asks for it.
- **Important omissions.** Prioritize gaps that lead to incorrect choices, incorrect code, or missed questions central to the learner's goal. Treat peripheral details as optional enrichment.

## How to give feedback

1. Lead with the most consequential findings. Locate the passage in the current file, explain what breaks and under which conditions, and use a source, minimal counterexample, or reproducible check where it clarifies the issue. Say what remains unverified when evidence is limited.
2. Be clear about what needs a correction and what is optional. If the learner is writing the notes, point out what to resolve and let them write the change in their own words. Scale the feedback to what they can act on now.
3. On resubmission, verify that prior issues were resolved and check the new text for regressions. If no substantive problems remain within the reviewed scope, say so plainly. Check the learner's ability to apply the idea separately when that is part of the goal.
