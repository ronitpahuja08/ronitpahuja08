# Build notes

Explanations of design choices in the public projects, with links to code and evidence. This is a topic index, not a dated learning streak or a claim that every experiment is complete.

## Retrieval: finding a passage is different from validating an answer

In [Serein](https://github.com/ronitpahuja08/serein-beauty-agent), semantic and keyword retrieval help locate relevant guidance. Citation checks then compare an answer with the retrieved evidence. These stages can fail separately: a source can be retrieved but misinterpreted, and a plausible answer can have inadequate support.

The repository's [evaluation artifacts](https://github.com/ronitpahuja08/serein-beauty-agent/tree/main/evaluation) distinguish local retrieval experiments from hosted behaviour. A developer-authored retrieval set is useful for regression checks; it does not establish independent factual accuracy. Read the configuration and limitations alongside every result.

## Evaluation: make the expectation inspectable

[EvalForge](https://github.com/ronitpahuja08/evalforge) starts with explicit JSONL expectations. For example, [refund-window](https://github.com/ronitpahuja08/evalforge/blob/main/examples/support_cases.jsonl) requires the phrase `30 days` and at least one citation.

The [CLI](https://github.com/ronitpahuja08/evalforge/blob/main/src/evalforge/cli.py) runs a deterministic demo candidate. Its report demonstrates assertion outcomes and traces, not the quality of an external model. A citation-count assertion can pass even when the cited source is wrong; source correctness requires an additional check.

To explore the failure path, make a local copy of the example suite, change the refund expectation to `60 days`, and run the copied suite. The demo answer still says `30 days`, so the phrase expectation should fail. This is a controlled example, not a recorded benchmark run.

## Automation: separate collection, interpretation and delivery

[PolicyPulse](https://github.com/ronitpahuja08/policypulse) separates regulator crawlers, AI classification, brief construction and email distribution. The [brief generator](https://github.com/ronitpahuja08/policypulse/blob/master/distribution/generate_brief.py) groups stored classifications by severity, links to original notices and lists unreadable documents for review.

This separation makes it possible to preview a brief without sending it and to rebuild presentation without repeating classification. Collection success alone does not mean classification or delivery is configured. Deduplication avoids adding the same content again; it does not prove every relevant notice was collected.

## Human review: keep the consequential step visible

[cIAo Forge](https://github.com/ronitpahuja08/ciao-forge) proposes code hunks for acceptance or rejection. Its [core modules](https://github.com/ronitpahuja08/ciao-forge/tree/main/src/core) and recorded [end-to-end checks](https://github.com/ronitpahuja08/ciao-forge/tree/main/test-e2e) make review, cancellation and rollback worth inspecting separately from model output quality.

[Saakh](https://github.com/ronitpahuja08/saakh) confirms spoken answers and exposes financial cross-checks to a loan officer. The prototype does not assign a credit score or make the lending decision. A complete interview demonstrates the workflow; lending outcomes would require separate evaluation.

## Explainable signals: show what a score means

[Repo Health MCP](https://github.com/ronitpahuja08/repo-health-mcp) returns repository-maintenance evidence through tools, resources and prompts. The [analysis code](https://github.com/ronitpahuja08/repo-health-mcp/tree/main/src/analysis) is the place to inspect which signals receive weight.

A maintenance score is a model of selected indicators. It cannot establish security, correctness or future support. Showing the inputs makes the assessment easier to question and compare.

## Presentation references

The organisation of these notes and repository guides takes inspiration from [Randy Olson](https://github.com/rhiever), [Jake VanderPlas](https://github.com/jakevdp), [Amit Chaudhary](https://github.com/amitness) and [Tirthajyoti Sarkar](https://github.com/tirthajyoti): explain the problem, make examples reproducible, connect writing to implementation, and organise work by subject. Their code and accomplishments are their own.
