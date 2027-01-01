# Development run (held-out years left out)

Run p2-dev-1: model llama3.1:8b-instruct-q4_K_M; 40 questions; code committed.

| Setup | Answers | Correct | Partial | Incorrect | Ungraded | Answered an unanswerable question | Correct not found | False not found | Citations hold | Uncited sentences | Recall of supporting entries | Seconds |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| A | 40 | 0% | 0% | 24% | 0 | 0% | 100% | 76% | - | - | - | 35 |
| B | 40 | 29% | 12% | 35% | 0 | 33% | 67% | 24% | 90% | 43% | 42% | 215 |
| C | 40 | 35% | 18% | 35% | 0 | 17% | 83% | 12% | 95% | 39% | 54% | 237 |

Grader agreement with manual grades for run p2-dev-1: 80% of 30 (Cohen's kappa 0.66).
Citations hold counts an answer of "not found" as holding.

Graders: claude-code:claude-sonnet-5-5 (grading prompt version 1).
The Claude Code grader runs with the machine's own Claude Code user settings (user-level instructions, hooks and memory), so its verdicts may differ on another machine.

Minimum scores priced from the recorded top scores, each setup on its own scale (cosine for B, reciprocal rank fusion for C). Reported, not applied.

| Setup | Best minimum score | Correct not found | False not found |
|---|---:|---:|---:|
| B | 0.000000000 | 4 | 8 |
| C | 0.000000000 | 5 | 4 |
