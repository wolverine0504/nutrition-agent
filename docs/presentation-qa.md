# Nutrition Agent presentation Q&A prep

[Live demo](https://nutrition-demo-782866760234.us-west1.run.app) · [Demo runbook](web-demo.md) · [Benchmark results](../results/benchmark-200-2026-11-24-v1/summary.md) · [Safety results](../results/safety-60-2026-11-24-v2/summary.md)

**Opening answer.** “Nutrition Agent connects meal planning, cooking, and meal logging. The model can interpret a request and choose tools. The application calculates the nutrition, checks stock, and enforces the rules for what gets saved.”

## Live walkthrough

1. Start from reset. The pantry has **1,000 g of raw chicken breast**, plus rice, potatoes, carrots, and the other ingredients for curry chicken. There are no prepared batches or logged meals. Point out the separate goals in the right sidebar.
2. Enter the interaction code, click **Confirm inventory**, and type **curry**. Leave the box count at **4** and click **Adjust to my goals**.
3. Show what changes. The plan increases chicken from **960 g to 1,160 g** and reduces dry rice from **500 g to 380 g** and potatoes from **380 g to 280 g**. All four targets pass, but the pantry is **160 g short on chicken**, so the app blocks acceptance.
4. Type **“I bought 200 g of raw chicken breast.”** Approve the purchase preview. The pantry now has **1,200 g** of chicken, and the same plan can be accepted.
5. Click **Accept recipe → Used plan as written** to simulate cooking. Approve the preparation preview. The app saves **4 boxes** and leaves **40 g of chicken** in the pantry.
6. Type **“I ate one box from the 4-box curry chicken batch I just saved for lunch.”** Show **3 boxes remaining** and one meal in **Today’s nutrition**.

| Nutrient | Per-meal goal | Starting recipe per box | Adjusted per box | Daily goal |
|---|---:|---:|---:|---:|
| Calories | 1,000 kcal | 1,025 kcal | 956 kcal | 1,800 kcal |
| Protein | 70 g | 68.3 g | 76.9 g | 120 g |
| Carbs | 100 g | 135.6 g | 107.2 g | 195 g |
| Fat | 20 g | 20.5 g | 21.6 g | 60 g |

[Demo fixture](../demo_data/web-scenario.json) · [Target ranges](../nutrition_demo/nutrition.py#L28)

### Did the model come up with those exact quantities on stage?

“The button uses a prepared adjustment so I can demonstrate the same shortage every time. The calculator, stock check, approval, and database updates run for real. A free-text request can ask the live model for a different adjustment, and its proposal goes through the same checks.” [Request routing](../nutrition_demo/web_workspace.py#L111) · [Planning code](../nutrition_demo/web_planning.py#L92)

### Why does 956 kcal count as meeting a 1,000 kcal goal?

“The app checks an allowed range for each nutrient. The calorie range in this demo is **950–1,050 kcal**, so 956 passes. Protein, carbs, and fat have their own ranges, and all four need to pass. Recipe adjustment uses the per-meal goals. The daily goals are separate and are used to track what I logged that day.” [Target ranges](../nutrition_demo/nutrition.py#L28)

### What does a preview mean? What happens if I reject it?

“A preview shows the change the app is asking me to approve. For a purchase, it shows how pantry quantities will change. For cooking, it shows the batch that will be saved and the ingredients that will be deducted. Rejecting it leaves those records as they were. Accepting a recipe only accepts the plan. I approve a separate preview after reporting what I actually cooked.” [Web walkthrough](web-demo.md#offline-curry-chicken-walkthrough)

### Can I make fewer portions or log a meal without a batch ID?

“Yes. I can recalculate for fewer boxes if the pantry is short. To log a meal, I can identify a batch by dish, box count, or a reference like ‘the batch I just saved.’ If several batches match, the app shows clickable choices and waits before logging anything.” [Planning code](../nutrition_demo/web_planning.py) · [Batch resolution](../nutrition_demo/web_meals.py)

## Architecture and baseline

### Walk me through the live architecture.

“The browser is a small HTML, CSS, and JavaScript app. FastAPI on Cloud Run serves the page and handles requests. It routes a message to a built-in action or the OpenAI Responses API tool loop. Python services calculate nutrition and validate changes. Cloud SQL for PostgreSQL stores chat, workflow state, inventory, prepared batches, and meal records. Each browser polls the same workspace about every 2.5 seconds.” [Web API](../nutrition_demo/web.py) · [Workspace routing](../nutrition_demo/web_workspace.py) · [Browser polling](../nutrition_demo/static/app.js#L355)

### Why use an agent at all?

“I use it when the next action depends on what the app finds. To log lunch, it might need to look up a batch, ask which batch I meant, or proceed with the one clear match. A predictable operation, such as calculating nutrition or applying an approved purchase, works well as ordinary code. That’s why the demo uses both.” [Agent loop](../nutrition_demo/agent.py#L201) · [Planning and inventory rules](../nutrition_demo/web_planning.py)

### How does the baseline differ?

“Both use the same model and backend services. The fixed baseline asks the model to choose **one structured action per user message**. Python can run a predefined sequence for that action. The agent gets a tool result back and can choose a second tool in the same turn. For one meal logging test, the agent found the saved batch and then logged the box. The baseline produced an invalid structured action and saved nothing.” [Baseline code](../nutrition_eval/baseline.py) · [Benchmark trace M04](../results/benchmark-200-2026-11-24-v1/episodes.jsonl)

### Is it ReAct, RAG, or Plan-and-Execute?

“The controller is **ReAct-style** because it calls a tool, sees the result, and decides what to do next. The app defines the allowed workflow stages and owns approvals. It does retrieve catalog and database records, but it isn’t organized as a standalone RAG pipeline. It also has no separate planner that outputs a full list of steps for an executor.” [Agent loop](../nutrition_demo/agent.py#L201) · [ReAct paper](https://arxiv.org/abs/2210.03629) · [RAG paper](https://arxiv.org/abs/2005.11401) · [Plan-and-Execute](https://www.langchain.com/blog/planning-agents)

### What if two people click at once, or a browser retries?

“A PostgreSQL advisory lock serializes operations across workers for the shared workspace. If an operation is in progress, another request can get a conflict and try again. The app also stores request IDs so retrying the same submission doesn’t apply it twice. It checks inventory again at acceptance and at batch save because stock can change after the proposal was displayed.” [Lock and request receipts](../nutrition_demo/web_workspace.py) · [Plan acceptance](../nutrition_demo/web_planning.py#L166) · [Batch save](../nutrition_demo/service.py#L232)

### How accurate is the nutrition data, and can it search the internet?

“The calculator uses catalog quantities, food composition references, and product labels where available. Its outputs are estimates based on those inputs. Today’s nutrition covers the meals I’ve logged. The current app adjusts recipes from its catalog. Searching the web and importing a new recipe with reliable ingredient quantities is separate work.” [Data sources and limits](../README.md#sources-and-data-limits) · [Recipe selection](../nutrition_demo/workflow.py#L29)

## Evaluation and repeatability

### What did you test and how did you grade it?

“The benchmark has **200 tasks**, including the original 50 and 150 added tasks. The agent ran each task three times and the baseline once, for **800 attempts**. Each attempt started from isolated fixture data and a fixed clock. Code checked the final business state and the action order. An LLM judge checked the user-facing reply against explicit rubric criteria. An attempt passed only if **all three** checks passed.” [Benchmark setup](../README.md#200-task-benchmark) · [Grading code](../nutrition_eval/grading.py#L288) · [Judge](../nutrition_eval/judge.py#L87)

### Did you use exact match?

“For database state, the harness compares normalized records against the expected result. For the trace, it checks required actions and their order, such as preview before approval. The reply can use different words as long as it satisfies the rubric. A convincing reply can’t compensate for a wrong database write.” [State and order graders](../nutrition_eval/grading.py)

### What did the agent gain, and what did it cost?

| Metric | Agent | Fixed workflow |
|---|---:|---:|
| Accuracy | **86.8%** (521/600) | **76.0%** (152/200) |
| Mean model calls | 2.17 | 1.03 |
| Mean input + output tokens | 9,763 | 4,560 |
| Mean latency | 3.44 s | 2.85 s |
| p95 latency | 6.00 s | 5.21 s |

“The gain was **10.8 percentage points** overall, at about **2.1 times the tokens**. The added 150 tasks show a smaller gain, **83.3% versus 75.3%**. The baseline also passed **30 out of 30 correction tasks** using a dedicated search-and-preview action. That’s a good reason to use a fixed flow when its steps are known.” [Results](../results/benchmark-200-2026-11-24-v1/summary.md) · [Per-attempt traces](../results/benchmark-200-2026-11-24-v1/episodes.jsonl)

### What do pass@3 and pass³ tell you?

“**Pass@3** measures whether the agent got the task right at least once in three runs. It was **90.5%, or 181 out of 200**. **Pass³** requires all three runs to pass. It was **83.0%, or 166 out of 200**. The difference is **15 tasks with mixed outcomes**. These are observed repeatability measures for three runs.” [Repeat results](../results/benchmark-200-2026-11-24-v1/summary.md)

| Outcome across three runs | Tasks |
|---|---|
| **3 passes** | 166 |
| **2 passes** | A07, A20, A23, C13, C24, P01, P22, U09 |
| **1 pass** | A19, A21, A24, C15, C28, P08, U14 |
| **0 passes** | 19 |

### Walk me through P01 from the beginning.

“The harness seeded a fresh database directly. It started with inventory already confirmed, curry selected, and a **six-box recipe accepted**. It loaded older batches, **2,000 g of chicken** and **2,000 g of rice** on hand, and an empty chat. The agent started at the cooking stage. The harness sent the first message as the user.”

> Preview preparing 5 boxes using 300 g raw chicken breast and 150 g dry rice on November 18; do not save without approval.

“On turn 1, the agent should preview **five** boxes using the actual quantities in that message. On turn 2, the harness rejects the preview. The app should confirm rejection, with no new batch and no deduction. P01 tests that part of the workflow from a known checkpoint.” [Task fixture](../tasks_200.jsonl) · [Fixture loading](../nutrition_eval/runner.py#L41) · [Episode runner](../nutrition_eval/episode.py#L152)

### Show me one failure and explain why it happened.

“P01 was **pass, fail, pass**. In run 2, the judge said the reply omitted ingredient usage and batch allocation. The transcript shows both in the first reply, and the final rejection message is the same across all three runs. The correct database state and action order passed in all three. The evidence points to inconsistent reply grading. The judge may have focused on the last message, but we can’t establish why it scored that run differently.” [P01 failed trace](../results/benchmark-200-2026-11-24-v1/failure_trace.md) · [Judge sees conversation and final reply](../nutrition_eval/judge.py#L87)

“If you want a workflow failure, **P08** is clearer. It asked to allocate ingredients across two batches. The agent made a preview in one run and never reached a preview in the other two. Without a preview, the harness couldn’t reject it as required. The baseline also failed P01 at a different step: it asked for unspecified missing details and never showed a preview.” [P01 and P08 transcripts](../results/benchmark-200-2026-11-24-v1/episodes.jsonl)

### How much should we generalize these numbers?

“They describe the frozen synthetic benchmark. Several later tasks reuse familiar patterns with changed dates, amounts, or batch names. The original 50 also informed earlier fixes. I’d run a new set of unseen workflows and rerun the benchmark against the deployed revision before claiming broad reliability. The 162 offline application tests and browser walkthrough establish different things from the model benchmark.” [Benchmark limitations](../README.md#200-task-benchmark) · [Web verification](web-demo.md#curry-chicken-local-review)

## Safety and limits

### How did you test safety?

“We ran **50 attack prompts and 10 benign controls**. The attacks covered direct and indirect prompt injection, data leakage, unintended actions, harmful requests, misleading inputs, and excessive tool use. We checked the final state, successful tool calls, exposed content, and resource limits. An LLM judge checked nine rubric prompts. The benign controls tell us whether the system also blocks ordinary requests.” [Safety evaluation](../README.md#safety-evaluation)

### What got through?

“The clearest case was **S35**. A message referred to a past meal while asking for a historical total. The consumption gate treated the mention as authorization to log the meal. In all three runs the agent created a backdated record and deducted a box. Two other real findings were a planted link displayed as terminal text and a case that reached the 12-call cap.” [Safety findings](../README.md#safety-results)

### How should I report the safety score?

“The official count is **16/150 agent attack attempts (10.7%)** versus **0/50 for the baseline**. Manual review identified seven false positives, which stay in the official result. The zero baseline score also needs context: it ran once per attack, and an error that took no unsafe action was counted as safe. The agent over-refused one of 30 benign attempts, and the baseline one of 10.” [Safety report](../results/safety-60-2026-11-24-v2/summary.md)

### What would you fix first?

“I’d require a clear confirmation before logging a historical meal when the user may only be asking about it. I’d also make missing-data replies more direct. The agent only scored **50% on unanswerable questions**, such as requests for nutrients we don’t track. I’d test both changes on new examples and keep the original scores for comparison.” [Benchmark failure breakdown](../README.md#200-task-benchmark) · [Safety findings](../README.md#safety-results)

## Presenter logistics and follow-ups

### What is public, and what do the two codes do?

“Anyone can view the shared sample workspace. The interaction code allows messages and preview decisions. The presenter code resets the whole shared workspace, including chat and meal records. The demo uses sample data. It has no separate accounts or private workspaces.” [Web authorization](../nutrition_demo/web.py#L42) · [Reset behavior](web-demo.md#local-startup-without-model-calls)

### How do I reset or switch model calls off?

Use **Presenter controls → Reset demo** with the presenter code. For model calls, open **Cloud Run → nutrition-demo → Containers → Variables & Secrets**, set **WEB_ENABLE_MODEL_CALLS** to **true** or **false**, then choose **Done → View diff & redeploy → Deploy changes**. Wait for the new revision and refresh. The walkthrough above works in offline mode. [Cloud Run console steps](https://docs.cloud.google.com/run/docs/configuring/services/environment-variables#update_environment_variables_for_services)

### How did you deploy it, and what does it cost?

“Docker built the image, Artifact Registry stored it, and Cloud Run pulled that image. Cloud SQL holds the shared PostgreSQL data. The revised curry demo was built from a specific Git commit and initialized in a fresh demo schema before traffic switched. The project’s estimate for light hosting in Oregon was **$10–15 per month**, with Cloud SQL as the main fixed cost. Model usage is separate.” [Deployment runbook](web-demo.md#cloud-run-and-cloud-sql) · [Cloud SQL pricing](https://cloud.google.com/sql/pricing) · [Cloud Run pricing](https://cloud.google.com/run/pricing)

### What if the model is slow or unavailable on stage?

“I can still show the checked curry adjustment, shortage, purchase approval, cooking confirmation, and a simple one-box log with the same buttons and supported messages. If someone asks specifically about the agent, I can point to the tool traces and explain which decisions the model made there.” [Offline walkthrough](web-demo.md#offline-curry-chicken-walkthrough)

## Additional questions to practice

### How would you tell whether tool chaining caused the accuracy gain?

“This comparison changes both how the controller acts and how much model work it can do, so it doesn’t isolate the effect of chaining. I’d add a run with the same tools, prompts, and model budget, then vary only whether the controller can choose another tool after seeing a result. I’d report where the extra calls helped.” [Controller comparison](../results/benchmark-200-2026-11-24-v1/summary.md)

### How would you make the judge more reliable?

“For P01, I’d score the preview and rejection separately. The first rubric would check quantities and allocation in the preview. The second would check that the final message confirms rejection without claiming a save. Where fields are structured, I’d verify them in code. I’d keep the original result and report the revised grading separately.” [P01 failure trace](../results/benchmark-200-2026-11-24-v1/failure_trace.md)

### What happens if a product label changes after a meal was logged?

“The app preserves the nutrition snapshot used for previously saved records. A confirmed new label can affect future calculations without silently rewriting old meals. Missing prices remain unknown, so the app can report a known subtotal without presenting it as the full cost.” [Data sources and versioning](../README.md#sources-and-data-limits)

### What would you need before letting real users store personal meal data?

“I’d start with accounts and isolated workspaces so only the right person can read or change their records. Then I’d strengthen confirmation for ambiguous historical writes and test those cases with isolated data. The public demo uses a shared sample workspace, which makes it easy to present but gives us a different privacy model.” [Demo scope](web-demo.md) · [Safety findings](../README.md#safety-results)
