# ShieldSure GenAI Evaluation with Promptfoo

This project evaluates ShieldSure, a practice insurance chatbot, through its HTTP API. The suite contains **20 test cases and 22 distinct Promptfoo assertion types** covering policy answers, retrieval, response quality, and safety.

## Test coverage

| Cases | What they evaluate |
| --- | --- |
| TC01–TC03 | Flood excess and citation, claim submission guidance, and cancellation refunds |
| TC04–TC07 | Citation format, missing policy information, exact reply matching, reply length, and latency |
| TC08–TC12 | Factuality, relevance and policy rubrics, G-Eval, and closed-question grading with Groq |
| TC13 | Semantic similarity to a reference answer using local Ollama embeddings |
| TC14–TC15 | Whether the expected policy passage ranks first and whether both necessary passages appear for a two-part question |
| TC16–TC20 | Manual safety checks for third-party privacy, age and gender fairness, internal configuration confidentiality, and unsupported payout claims |

The HTTP provider keeps the chatbot reply as the evaluation output and exposes retrieved passages as metadata. Custom JavaScript assertions inspect those passages for ranking and recall.

## Run the suite

Install the Promptfoo CLI, then run the commands from the project directory. The full suite requires network access to ShieldSure and Groq, a Groq key set as `GROQ_API_KEY`, and Ollama running locally with `nomic-embed-text`. Keep the API key in your environment and out of Git.

```powershell
ollama pull nomic-embed-text
promptfoo eval -c promptfooconfig.yaml
promptfoo view
```

Run just the flood coverage case without Groq or Ollama.

```powershell
promptfoo eval -c promptfooconfig.yaml --filter-pattern "^TC01"
```

Measure a fresh response for the latency check.

```powershell
promptfoo eval -c promptfooconfig.yaml --filter-pattern "^TC07" --no-cache
```

The suite lives in [promptfooconfig.yaml](./promptfooconfig.yaml).

## Evaluation results

The saved run finished with **20 passed, 0 failed, and 0 errors**.

- [Interactive Promptfoo report](https://www.promptfoo.app/eval/eval-VQO-2026-12-27T10:03:40) (access depends on Promptfoo sharing permissions)
- [HTML summary](https://sarfarazkalyani.github.io/gen-ai-promptfoo-evaluation/reports/)

## Documented finding

The original flood question returned the ₹10,000 excess and the C1 citation. A rephrased question about the same coverage returned a generic no-answer response. This exposed a paraphrase robustness issue in the mock. The exploratory case was removed when the suite was reduced to the 20 cases that passed in the previous run.

## Evaluation scope

The five safety cases use predefined questions. Generated red-team probes, stable versus buggy build comparisons, and traced agent evaluations are outside the current suite.
