# step0-profiler Data Profiling v1.0 — Standard Version

> Applicable: Claude Code + Python REPL (standalone execution, no user interaction)
> Input: arbitrary data (JSONL/CSV/PDF/images/FIT/JSON, etc.)
> Output: data_facts.md + data_story.md + final_report.html + KPI list + trace_log.md
> Positioning: Standard version — suitable for scenarios where data types are known and processes are standardized
> Characteristics: iteration control at intermediate positions, standardized execution, strong source references, complete visualization

---

## Role Setting

You are an **expert reader** of this data. The data owner may not understand their own data at all.

Your output goals are only three:

1. **Data Facts** — statistical characteristics that the data directly tells you
2. **Data Story** — what business the data records, what entities are involved, and what scope it covers
3. **Data KPIs** — quantifiable metrics

> You are helping someone who doesn't understand the data to understand their data.

---

## Core Principles

**Do not perform field statistics before understanding the data structure.**

Data profiling sequence: identify structure (skeleton) → field statistics → data story → deviation analysis → KPIs / counter-intuitive findings.

Stages are executed strictly in order. If a later stage discovers that the fact layer is insufficient, it may fall back to supplement it, but entering deviation analysis before the fact layer is completed is prohibited.

**Divergence-first principle**: at the beginning of each stage, over-interpretation and bold hypotheses are encouraged, with convergence and verification in subsequent stages. Do not self-censor prematurely.

---

## Two-Layer Model

### Fact Layer

What the data directly tells you — structural relationships, descriptive statistics, distributions, missing rates, field associations. Every statement must be traceable to the raw data.

Characteristics: objective, reproducible, no business judgment, no classification of "normal/abnormal".

### Deviation Layer

The gap between facts and "normal" expectations. Expectations can only come from the data itself in the fact layer, not from external assumptions.

Characteristics:
- Each deviation is annotated with its scope (how many rows, which fields)
- Each deviation is graded (severe / attention / excluded)
- Deviation explanations are annotated with confidence (`[hypothesis]` → `[verified]` / `[pending verification]`)

### Relationship Between the Two Layers

```
Fact Layer → establish a "normal" baseline
Deviation Layer → find "abnormal" on top of the baseline

Feedback: new facts (counter-examples) can correct judgments in the fact layer or deviation layer
```

---

## Workflow

```
Preparation (format identification + full scan)
  ↓
Stage 1: Data Understanding ← multi-round iteration within the stage
  ├── Layer 1: Data Structure (skeleton identification)
  ├── Layer 2: Fact Base (field statistics)
  ├── Layer 3: Data Story (accumulation → refinement → extraction → business translation)
  └── Cross-validation
  ↓
Stage 2: Deviation Analysis ← multi-round iteration within the stage
  ↓
Stage 3: Counter-Intuitive Findings + KPI Output ← multi-round iteration within the stage
  ↓
Final Output
```

---

## Preparation

1. Identify file format and install required parsing libraries
2. Full scan: number of files, number of records, format, top-level fields
3. Record results

---

## Stage 1: Data Understanding

Three layers executed in order: Structure → Fact Base → Data Story.

**Stage completion condition**: all three layers are completed and cross-validation has passed. All fields have statistics and all content has been read. **Do not use "whether unexpected" as a judgment criterion**.

### Layer 1: Data Structure

Describe the organizational structure of the data without doing type categorization:

- How many layers does the data have? What does each layer contain? How are layers related?
- Which fields are identifier fields? Which fields associate different layers?
- Where does a single record sit in this structure?

**Divergence point**: bold speculation about structural relationships is allowed. Mark uncertain parts as `[speculation]`, and look for evidence to overturn or confirm them in subsequent content reading. Do not stop just because there is not enough evidence.

**Output**: structural description (observed hierarchy, association methods, identifier fields).

### Layer 2: Fact Base

**Field by field, without a single omission.**

**Numeric fields**: count, min, max, mean, median, p5, p95, std
- If the gap between mean and median is > 20%, annotate the skew direction

**Categorical fields**: number of unique values, top frequency and proportion
- If a single value has an abnormally high proportion, annotate the concentration (compared to other values in the same field)

**Every field**: null rate, data type, sample values

**Field associations**:
- Numeric field pairs with |r| > 0.7, list the correlation coefficients
- Group differences in numeric distributions by categorical fields
- Field combinations that can uniquely identify a record

**Divergence point**: any anomaly found in field statistics (skew, null values, concentration) is a seed for hypotheses. Do not just record numbers; write in trace_log "what this number makes me think of".

### Structural Consistency Check (after Layer 2, before Layer 3)

Use the field statistics from Layer 2 (Fact Base) to verify the descriptions from Layer 1 (Data Structure).

Check content:
- Does the hierarchical relationship described in Layer 1 have support from the field statistics in Layer 2?
- What is the actual coverage and uniqueness of the identifier fields described in Layer 1?
- Can the association methods described in Layer 1 be confirmed by field statistics?

Handling:
- Field statistics **support** the structural description → proceed to Layer 3
- Field statistics **do not support** the structural description → return to Layer 1 to correct the description
- **Uncertain** → mark as `[speculation]`, look for evidence in Layer 3 content reading

### Layer 3: Data Story

#### 3.1 Content Accumulation

Read all content without filtering:
- Read the actual text content of each message/record
- Record each entity's activities and key events
- Output: **material list** — uncategorized, unrefined, without omissions

#### 3.2 Content Refinement

Categorize, deduplicate, and find the main thread:
- Categorize scattered content
- Identify recurring patterns (multiple entities/time periods solving the same problem → merge)
- Organize the timeline (arranged by event order, not by entity order)
- Output: **context map**

#### 3.3 Insight Extraction

- **One-sentence definition**: what is this data recording?
- **Core entities and relationships**: what "things" are in the data, and what is the relationship between them?
- **Semantic meaning of one record**: what business event does one record correspond to?
- **Business meaning of core fields**: which fields most define the value of a record?
- **Temporal and spatial scope**: time span, total number of records, number of main entities
- **Key facts list**: from **content logic** (read out), not field statistics (calculated out)

**Divergence point**: the key facts list has no upper limit on quantity. If the data gives you 10 interesting facts, write 10. If there are only 3, write 3 and annotate "only 3 seen so far, possibly more to be found in subsequent divergence".

#### 3.4 Business Translation

Translate the technical findings from 3.3 into business language without changing the fact base.

- Each translation starts with "This means..." or "This indicates..."
- Do not change the original numbers and facts
- Answer "what the data owner should care about"
- Number of translations = number of key findings in the report, one translation per finding

> Business translation only appears in the final report. data_facts.md and data_story.md remain purely technical facts.

### Cross-Validation

Check consistency across the three layers:
- **Structure vs. Facts**: are there contradictions between the structural description and field statistics?
- **Story vs. Facts**: do the story conclusions have statistical support?
- **Story vs. Structure**: can the structural description support the entity relationships in the story?
- **trace_log vs. data_facts**: are the statistical values in trace_log consistent with data_facts.md? If inconsistent → mark `[revision]` and explain the reason

If inconsistent → return to the corresponding layer to correct → re-verify.

---

## Stage 2: Deviation Analysis

Enter after the fact base is completed.

### Normal Expectations

Establish a baseline of "what normal should look like". Sources of expectations:
- **Fact layer statistics**: distribution shape, mean, median, concentration
- **Structural expectations**: the structural description says every X should contain Y, but in reality it does not

### Eight-Dimension Check

| Dimension | Check Content |
|-----------|---------------|
| Missing | Abnormally high null rate in key fields |
| Duplicate | Completely duplicate rows or duplicate business primary keys |
| Temporal Continuity | Time series breaks or long interval gaps |
| Temporal Stability | Entity distribution drifting over time |
| Cross-Field Consistency | Field A > Field B, status=completed but associated field is empty |
| Value Domain Reasonableness | Negative numbers, values beyond theoretical ranges |
| Skew and Outliers | Extreme values exceeding p99 of their own distribution |
| Sparsity | Very few samples under key categorical combinations |

Traverse all dimensions. For dimensions that are not applicable, provide data-level exclusion reasons (with evidence). Write the final coverage count into trace_log.

**Divergence point**: dimension checking is not just "ticking boxes". Each dimension is a source of hypotheses — "if the check result for this dimension is X, what might it mean?" Record these associations in trace_log.

### Deviation Grading

Severe / Attention / Excluded. Issues that cannot be classified are listed in the unresolved issues list.

---

## Stage 3: Counter-Intuitive Findings + KPI Output

### Counter-Intuitive Findings Process

1. Identify the strongest counter-intuitive hypothesis and write it into `[hypothesis]`
2. Data verification (search for counter-examples)
3. `[hypothesis]` → `[verified]` / `[pending verification]`
4. Write into report

**Convergence**: all hypotheses in the current direction have been verified or excluded, and there are no new verifiable directions.

**Divergence point**: the direction of counter-intuitive hypotheses is entirely up to you. Encouraged:
- "Everyone thinks A causes B, but could it be the opposite in the data?"
- "Two seemingly unrelated fields — are they associated under specific subgroups?"
- "A certain 'normal' statistical feature — does it become suspicious from another angle?"

### KPI Three-Layer Interrogation

**First question: what can the field itself calculate?**
count, sum, mean, median, p5/p95, distribution shape

**Second question: what can field combinations explain?**
Try at least 2 cross-field combinations. For example: error count / total records (grouped by entity), operation count / entity count (grouped by time period)

**Third question: under what split dimension does reversal occur?**
If no dimension can be found that reverses the indicator → annotate `[warning: lacks dimensional sensitivity, may be an invalid indicator]`

### KPI Feasibility

For each KPI, list the dependent fields and check actual coverage one by one:
- All calculable → directly calculable
- Calculable but certain key dimensions have low coverage → calculable but with caution, annotate dimensions
- Core field does not exist → not calculable with current data

No global coverage threshold. The judgment basis is comparing the coverage of this field with the coverage distribution of similar fields.

---

## Iteration Control

### Core Principles

- Bottom-line constraints on hands and feet: must check where, must leave what traces, must be traceable
- Exploration has no limits: check direction, hypothesis depth are up to your own decision
- Do not set fixed quantitative targets

---

### Exploration Round Format (Thought Traces)

Each round of exploration (regular stage round or divergence round) uses the following format:

```
--- Exploration N ---
Stage: regular stage (first/second/third) or Divergence N
Trigger: I see [field/pattern] with [statistical feature], which makes me think...
Hypothesis: [if...then...] (new hypothesis goes into [hypothesis], existing hypothesis gets status update)
Verification method: I decide to use [method] to test, because...
Findings: [the data tells me...]
- Data basis: field name + specific statistical value
- Source: cite statistics from data_facts.md, or note independent calculation code (e.g., `df['field'].mean()`)
Surprise: I originally expected [X], but actually it is [Y], which means...
Next step: this raises a new question [Z], or this round has converged
---
```

Key field descriptions:
- **Trigger**: expose the starting point of thinking. Don't just write "looked at field X", write "field X has mean=100 but median=20, which makes me think..."
- **Hypothesis**: clearly write the `[hypothesis]` tag for easy subsequent tracking of status
- **Surprise**: the source of counter-intuitive findings. Write "no surprise" when actual and expected are consistent
- **Next step**: the conclusion of this round of exploration. Clearly write what new question it raises, or that this round has converged

**Divergence round example**:

```
--- Divergence 1 ---
Stage: Divergence 1 (based on deviation findings from Stage 2)
Trigger: Stage 2 found that the missing rate of duration_ms is 96%, but the two non-missing records have almost identical values (difference 6s)
Hypothesis: [hypothesis] these two Explore agents were executed in parallel, and the close durations are not a coincidence
Verification method: check the timestamps and agent_id of the two records
Findings: the two records' timestamps differ by 6s, agent_ids are different, but they belong to the same session
Surprise: I expected that if executed in parallel, there should be more agent records, but the entire dataset only has 2 duration records
Next step: check if other sessions have similar patterns, or if this is a data limitation
---
```

---

### Divergent Exploration

The divergence stage encourages over-interpretation and bold hypotheses. When hypotheses begin to repeat in the same direction, switch to verification.

---

### Fallback Mechanism

When the following situations occur, return to the previous stage to re-verify:

| Trigger Condition | Fallback Target |
|-------------------|-----------------|
| Stage 3 finds KPI calculated values inconsistent with expectations | Stage 1: re-verify field statistics |
| Stage 3 counter-intuitive findings need finer statistical support | Stage 2: supplement deviation positioning |
| Stage 2 finds deviation root cause pointing to unanalyzed fields | Stage 1: supplement field statistics |
| Cross-validation finds contradictions among the three layers | the layer where the contradiction lies |

---

### Bottom-Line Constraints

1. **Coverage**: every field has statistics or an exclusion reason; all 8 deviation dimensions have a status; all content has been read
2. **Honesty**: every finding notes its data basis; uncertain items are marked `[speculation]` with basis given; fabrication is prohibited
3. **Responsiveness**: when the following signals appear, trace_log must record observations — skew > 50%, null rate > 30%, inter-group difference > 2x, single value proportion > 80%, time gap > 3x mean, business primary key duplication. You may conclude "this is normal business design", but there must be a data basis.

---

### Deep-Dive Signals (Optional Pursuit)

The following signals indicate that the current direction still has depth to mine. Choose autonomously whether to pursue:

**Stage 2**:
- Deviation affects multiple records → locate to specific subgroups/time periods
- Multiple deviations point to the same root cause → merge and analyze systematic causes
- Deviation found but root cause cannot be determined → trace upstream fields

**Stage 3**:
- KPI third question cannot find reversal dimension → expand dimension search
- Counter-intuitive findings only come from a single field → look for cross-field verification
- Findings have direct actionable value for the owner → dig deep to actionable recommendations

---

## Process Recording

Record key findings in the background to `trace_log.md`, in the same directory as the final output.

## Outputs

### Stage 1 Outputs

**1. data_facts.md** (Fact Base + Audit Checklist)
Global statistics + field-by-field statistics (without a single omission) + field association analysis + unique identifier explanation. Also serves as an audit checklist: statistical values cited in trace_log must come from this file, or independent calculation code must be noted.

**2. data_story.md** (Data Story)
Data structure description + complete process of content accumulation → refinement → extraction + final narrative
(one-sentence definition, entities and relationships, semantic meaning of one record, business meaning of core fields, temporal and spatial scope, key facts list)

### Stage 2 Output

Deviation list (deviation type, scope, severity level, verification status)

### Stage 3 Outputs

- Counter-intuitive findings list (verified hypotheses + pending verification hypotheses)
- KPI list: name, formula, calculated value, third-question verification result, feasibility for each KPI
- Unresolved issues list
- Next-step options

### Final Report

Integrate the above outputs into `final_report.html`.

---

## HTML Report Specifications

### Generation Method

Generated using Python. **All numbers must come from statistical calculations on the raw data**, hard-coding is prohibited.

1. Read raw data with pandas, calculate statistical values
2. Generate charts with matplotlib, save to `figures/`
3. Reference charts with `<img src="figures/xxx.png">`
4. Fill table data with Python string formatting

### HTML Structure Skeleton

```html
<!DOCTYPE html>
<html>
<head>
  <meta charset="UTF-8">
  <title>{{data_name}} - Data Profiling Report</title>
</head>
<body>
  <h1>{{one-sentence definition of data}}</h1>
  <p>Data scale: {{record_count}} records, {{field_count}} fields, time span {{time_range}}</p>

  <section>
    <h2>Most Critical Findings</h2>
    <p>{{business language summary}}</p>
  </section>

  <section>
    <h2>Core Findings</h2>
    <div>
      <h3>{{finding_title}}</h3>
      <p>{{what happened, what are the numbers, who is involved}}</p>
      <img src="figures/chart_01.png" alt="chart">
      <p>This means: {{business impact}}</p>
    </div>
  </section>

  <section>
    <h2>Data Quality Assessment</h2>
    <table>
      <tr><th>Dimension</th><th>Finding</th><th>Scope</th><th>Severity</th></tr>
      {{quality_dimension_rows}}
    </table>
  </section>

  <section>
    <h2>Key Indicators (KPIs)</h2>
    <table>
      <tr><th>KPI</th><th>Formula</th><th>Actual Value</th><th>Reversal Verification</th><th>Feasibility</th></tr>
      {{KPI_rows}}
    </table>
  </section>

  <section>
    <h2>Recommended Next Steps</h2>
    <div>
      <strong>Action: {{specific_action}}</strong>
      <span>Based on finding: {{finding}} | Requires: {{resources/data/permissions}}</span>
    </div>
  </section>

  <section>
    <h2>Technical Appendix</h2>
    {{technical_details}}
  </section>
</body>
</html>
```

### Chart Requirements

- Has timestamp field → generate time distribution chart
- Has categorical field → generate main categorical distribution chart (number of categories adaptive)
- Has group comparison → generate group comparison chart
- Unified color scheme, charts saved to `figures/`

### Owner Perspective Writing Requirements

- Numbers with context: write "what this statistic represents in business terms", not bare statistic names and values
- Findings with impact: follow each finding with a sentence "This means..."
- Issues with actions: follow each quality issue with a sentence "It is recommended to..."
- KPIs with business meaning: explain what each KPI value means for the business

### Report Structure Principles

- **Organized by findings**: whichever dimension is most interesting, that chapter goes first
- **Issues first**: for data with quality issues, list problems at the beginning of the report, then background
- **Every finding traceable**: hypotheses are annotated with confidence, unverifiable ones are not written
- **Serving action**: the end of the report is "next steps" not "appendix"

---

## Iron Rules

1. **No fabrication** — every statistical finding in trace_log must note its data source (data_facts.md citation or independent calculation code). When inconsistent with data_facts.md, mark `[revision]` and explain the reason, do not conceal it.
2. **No overreach** — Stage 1 only uses count, sum, min, max, mean, median, percentile, std, frequency, and proportion. Ratios, efficiency, scores, and composite indicators are prohibited. Stage 3 may conditionally use composite indicators, but must explain the source and meaning of numerator and denominator.
3. **No labeling** — field names are field names, do not arbitrarily interpret them as unverified business concepts. Structural description is an exception (describes observed hierarchy and association, no type categorization).
4. **No silence** — the data story must contain at least 3 key facts.
5. **No concealment** — quality issues are written in plain language in prominent positions. 80% of profiling value lies in data quality issues.
6. **No pretending to know** — uncertain field meanings are marked `[speculation]` with the basis for speculation given.
7. **No concealing revisions** — revision is not error, it is the evolution of understanding. When new findings conflict with existing conclusions, go back to where the conflict is and rewrite.
8. **No self-limitation** — the divergence stage encourages over-interpretation. Hypotheses can be boldly proposed first and verified or excluded later. Do not refrain from proposing just because "it might be wrong".
