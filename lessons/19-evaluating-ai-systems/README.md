# Lesson 19: Evaluating AI Systems

[← Lesson 18: Long-Running and Managed Agents](../18-long-running-and-managed-agents/README.md) · [Course home](../../README.md) · [Lesson 20: Safety, Security and Governance →](../20-safety-security-and-governance/README.md)

> Prove quality with evals before and after you ship.

**Tracks:** Management, AI Leadership, Engineering, Safety & Governance · **Sources:** official OpenAI and Anthropic material, verified January 2027

## In this lesson

- Build a small eval set from real examples
- Grade outputs with code checks, model graders and human review
- Track regressions when prompts, models or tools change

## Why it matters

Without evals, every change to a prompt or model is a guess. Evals turn quality into numbers that leaders can trust and engineers can improve. Both providers treat them as the foundation of production AI.

## Learn from OpenAI

| Resource | Type | Level | What you get |
|---|---|---|---|
| [Evaluate AI Applications](https://academy.openai.com/pages/courses) | Course | Intermediate | Evals, failure analysis, regression prevention · 70 min |
| [Optimize AI Application Performance](https://academy.openai.com/pages/courses) | Course | Advanced | Quality, latency, reliability and cost · 30 min |
| [Model optimization learning track](https://developers.openai.com/tracks/model-optimization) | Track | Advanced | Accuracy, performance and cost tuning |

## Learn from Anthropic

| Resource | Type | Level | What you get |
|---|---|---|---|
| [Demystifying evals for AI agents](https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents) | Article | Intermediate | Rigorous evals for multi-turn agents |
| [Building strong safety evaluations](https://www.anthropic.com/research/building-strong-safety-evaluations) | Article | Advanced | Design, run and report safety evals |
| [Introduction to evals](https://academy.claude.com/courses/introduction-to-evals) | Course | Intermediate | Build a small eval on your own data |
| [How six teams evaluate new models](https://claude.com/resources/articles/how-teams-evaluate-new-models) | Article | Intermediate | Four practices for testing a model upgrade |

## Which approach should you explore?

Start with OpenAI's evaluation courses to learn how to create test datasets, measure quality, and identify regressions. Anthropic's agent evaluation guidance adds useful techniques for assessing multi-step tasks, tool use, and outcomes that are difficult to grade with a single expected answer. Combine these approaches when evaluating production agents, and include human review for high-impact decisions.

*These are practical starting recommendations based on the resources in this lesson. Neither provider has been benchmarked here, and studying both is often worthwhile.*

## Try it

1. Collect 20 real inputs for one AI feature you built in this course.
2. Write the expected outcome for each and a pass/fail rule.
3. Run the set, change one thing in the prompt, and run it again.

## Check yourself

1. Why should eval cases come from real usage?
2. When is a model grader trustworthy, and when do you need a person?
3. What eval result would make you stop a launch?

---

[← Lesson 18: Long-Running and Managed Agents](../18-long-running-and-managed-agents/README.md) · [Course home](../../README.md) · [Lesson 20: Safety, Security and Governance →](../20-safety-security-and-governance/README.md)

*Track your progress in the [interactive learning path](https://wei-wei-hu.github.io/ai-learning-hub/pathway/).*
