# Confidence Quantification and Propagation in Assurance Cases

## Executive summary

Argument-based assurance is standardized at the level of structure, not at the level of a universally accepted confidence calculus. The current standards and mainstream notations define what an assurance case is and how it is represented, but they do **not** prescribe a single numeric method for assigning or propagating confidence. The current standards baseline is the assurance-case standard from the entity["organization","International Organization for Standardization","standards body"] family, where the older 2011 edition specifies minimum requirements for top claim, argument, evidence, and assumptions and points to the current 2022 edition; the current mainstream graphical and metamodel ecosystems are GSN v3 and SACM 2.x from the entity["organization","Object Management Group","standards consortium"]. CAE remains a common alternative notation, especially in tooling and older literature. citeturn13view0turn39search8turn10search0turn4search8

The strongest conclusion from the literature is that **you should not treat a single propagated confidence number as the sole accept/reject criterion** for a safety or security case. The critical literature finds weak empirical validation for many published quantitative methods, while newer work argues that logical soundness, probabilistic strength, defeater analysis, and residual risk should be separated rather than collapsed into one scalar. In practice, the best engineering posture is a **hybrid approach**: first validate structure and reasoning; then assess confidence numerically or qualitatively; then explicitly track doubts, defeaters, residual assumptions, and sensitivity. citeturn13view7turn16view0turn17view0turn13view3turn13view4

For implementation, the most actionable choice is a **three-layer confidence stack**.  
At the **leaf layer**, score evidence and leaf claims using a rubric grounded in evidence type, recency, coverage, independence, expert quality, and toolchain assurance.  
At the **propagation layer**, use either a simple auditable tree calculus for everyday work or a Bayesian / Dempster–Shafer engine where dependencies, ignorance, or conflict matter.  
At the **challenge layer**, treat defeaters, counter-evidence, and contested assumptions as first-class objects that can suppress or discount propagated confidence until resolved. This combines the practical strengths of GSN/CAE/SACM tooling with the better-supported ideas from Bayesian, belief-function, eliminative, and Assurance 2.0 traditions. citeturn18view0turn19view1turn20view0turn13view5turn30view0turn14view0turn17view0

A robust tool should therefore assign values to **all evidence-bearing or reasoning-relevant elements**, but not indiscriminately to every graphic symbol. Evidence nodes, assumptions, side-claims, and reasoning/strategy nodes should have explicit assessed values. Parent claims should normally receive **computed** values, not directly elicited ones, except for unexpanded leaf claims. Pure definitional context should usually **not** be scored; when “context” actually expresses an applicability condition or environmental assumption, represent it as a scored assumption or side-claim instead. This recommendation is consistent with the tension in the literature: some approaches model “context appropriateness” as an uncertainty source, while others argue that definitional context is not the sort of thing to which confidence should be attached. citeturn18view0turn12search0turn12search3turn17view0

If you want one practical recommendation for a new tool today, it is this: **store both an ordinal label and a numeric distribution** for each scored node. For example, keep a five-level label (`Very Low`, `Low`, `Medium`, `High`, `Very High`) for UI and review, plus a latent numeric representation such as a probability, a beta distribution, or a subjective-logic opinion for computation. This preserves interpretability for human reviewers while allowing algorithmic propagation, calibration, and sensitivity analysis. citeturn17view0turn30view0turn31search3turn14view0

Calibration should be treated as a standing process, not a one-time model choice. The literature on structured expert judgment, probabilistic forecast evaluation, and inter-rater reliability gives a practical toolkit: evaluate experts on seed questions, use performance-based weights, track Brier-style scoring or other proper scoring rules for probabilistic predictions, inspect reliability diagrams, and measure rubric consistency with weighted kappa or intraclass correlation. Without this validation loop, numeric confidence values are precise-looking but weakly trustworthy. citeturn34view1turn33search0turn35search0turn35search4turn37search0turn37search2

## Foundations and design choices

An assurance case is typically defined as a structured argument from evidence to claims about a critical property such as safety, security, reliability, or performance in a stated environment. The older ISO assurance-case page states the minimum structural ingredients explicitly: top claim, subordinate claims, systematic argumentation, evidence, and explicit assumptions; the current edition is 2022. SACM defines a metamodel and graphical notation for auditable claims, arguments, and evidence, explicitly targeting information exchange among suppliers, acquirers, operators, and regulators. In parallel, the current GSN standard line is version 3, and CAE remains a common notation in guidance and tools. citeturn13view0turn13view1turn39search8turn4search8

The literature splits into four broad schools of confidence handling. The first is **qualitative confidence arguments**, exemplified by assured safety arguments and later Assurance 2.0 work, where confidence is discussed in natural language, with explicit deficits, defeaters, and side-claims. The second is **probabilistic propagation**, usually via Bayesian networks or local probability rules. The third is **evidential or belief-function propagation**, where belief, disbelief, and ignorance are represented explicitly. The fourth is **linguistic/fuzzy or subjective-logic approaches**, which attempt to keep the human meaning of confidence judgments visible. There is no consensus winner across domains. citeturn12search5turn18view0turn13view5turn20view0turn30view0turn14view0

The best practice question of **whether to assign confidence only to leaves or to all nodes** has a nuanced answer. Assigning values only to leaf evidence is simple, but it hides uncertainty in reasoning sufficiency, context applicability, decomposition completeness, and argument strategy. Denney and colleagues explicitly model several uncertainty sources beyond raw evidence, including uncertainty in sufficiency of subclaims and appropriateness of context. Assurance 2.0 likewise separates confidence in evidence from confidence in reasoning steps and requires explicit probability assignments to assumptions. A practical synthesis is therefore: elicit at leaves and reasoning-relevant non-leaves, propagate to derived claims, and preserve analyst overrides with justification where local formulas are clearly inadequate. citeturn18view0turn19view1turn16view0turn17view0

The most important structural modelling choice is how to treat **context**. Graydon’s work argues that the role of context in confidence is often poorly understood, while Rushby argues that an incoming “confidence claim” on a purely explicative context node has no real purpose because an explication simply fixes meaning. Yet Denney’s uncertainty model includes “appropriateness of context” as a relevant uncertainty source. The actionable policy is therefore:  
**do not score pure glossary/scope/definition context**;  
**do score applicability conditions, environmental assumptions, operational-profile assumptions, and domain-model commitments** by reifying them as assumptions or side-claims. citeturn12search0turn12search3turn19view1

Independence must also be modelled explicitly. The Bayesian multi-legged argument literature shows that adding a second argument leg can increase confidence, but also that a seemingly supportive second leg can sometimes reduce overall confidence, depending on dependencies and how the network is parameterized. That result directly motivates a tool design where common-cause tags, shared processes, shared datasets, common tools, and reused assumptions are recorded separately from simple “weights.” Independence is not just another multiplier; it is a structural property of the argument. citeturn26view0

## Model comparison table

The table below compares the main confidence models you are likely to implement or support.

| Model | Core assumptions | Typical inputs | Typical outputs | Advantages | Limitations | Runtime in a tree engine | Best fit | Key references |
|---|---|---|---|---|---|---|---|---|
| **Qualitative ordinal rubric** | Reviewers can place nodes into ordered categories consistently | Rubric scores for evidence strength, recency, independence, coverage, reasoning sufficiency | `Very Low` … `Very High`, sometimes with hidden numeric mapping | Easy to explain, easy to audit, fits regulated review workflows | Coarse; arithmetic on labels is weak unless mapped to latent numbers | Very low | Cross-domain baseline; first deployment; regulator-facing dashboards | citeturn13view6turn17view0 |
| **Baconian / defeater-based confidence** | Confidence rises as identified defeaters are eliminated | Catalogue of rebutting, undermining, and undercutting defeaters; elimination status | `i|n` style support, residual doubts, challenge maps | Excellent for explaining *why* confidence should increase; naturally aligns with review and adversarial challenge | Weak comparability across cases; no natural weighting of defeaters; not a probability | Low | Certification review, safety/security challenge sessions, confidence-case overlays | citeturn13view3turn29view0turn13view4 |
| **Bayesian network / BBN** | Dependencies can be represented explicitly; priors and CPTs are meaningful | Priors, CPTs, evidence likelihoods, dependency graph, optional historical data | Posterior probability for each claim and scenario | Handles mixed quantitative and subjective inputs; models dependency explicitly; good for “what-if” analysis | CPT elicitation burden; conditional independence assumptions are fragile; validation is hard | Moderate to high | Aerospace, autonomy, security cases with rich dependency structure | citeturn18view0turn27view0turn13view5turn26view0 |
| **Dempster–Shafer / belief functions** | Belief, disbelief, and ignorance should be distinguished; evidence can conflict | Basic belief assignments, conflict structure, frame of discernment | Belief / plausibility / ignorance; combined masses | Good for sparse, conflicting, or incomplete evidence; preserves ignorance explicitly | Combination can behave unintuitively under high conflict; elicitation is less intuitive than simple probabilities | Moderate | Early lifecycle, partial-evidence cases, conflict-heavy review | citeturn20view0turn13view6 |
| **Subjective logic / beta distributions** | Expert opinions and Bernoulli-like evidence can be expressed as belief / disbelief / uncertainty or alpha–beta parameters | Expert judgments, counts of successes/failures, confidence intervals | Opinion triples; beta distributions; expected probability plus uncertainty | Natural bridge between human elicitation and numeric propagation; uncertainty interval is explicit | Propagation conventions vary; still depends on human elicitation quality | Low to moderate | Evidence-heavy but human-judgment-dominated cases | citeturn30view0turn31search3turn31search4 |
| **Fuzzy logic / linguistic propagation** | Confidence is better expressed with vague but meaningful terms than forced precise probabilities | Membership functions, linguistic terms, user-defined propagation expressions | Fuzzy scores, defuzzified values, linguistic summaries | High interpretability for engineers; good when judgments are intrinsically vague | Membership design is subjective; weaker comparability across teams | Low to moderate | Automotive and software assurance workflows that favor linguistic review | citeturn14view0turn28academia31 |
| **Empirical confidence intervals and coverage statistics** | Some leaf evidence comes from measurable stochastic processes | Test counts, exposures, fault observations, statistical experiment results, coverage data | Confidence intervals, posterior intervals, pass/fail risk, exposure-based evidence strength | Strongest basis for leaf-node calibration; ties directly to test and operational evidence | Only covers measurable leaves, not whole-argument sufficiency or hidden dependencies | Low | Test campaigns, operational assurance, reliability claims | citeturn36view0turn18view0 |
| **Hybrid stack** | No single formalism is enough; structural validity, probabilistic strength, and challenge analysis should be separated | Rubrics + empirical leaves + dependency graph + defeaters + reviewer feedback | Score, uncertainty band, active defeaters, sensitivity ranking | Best tradeoff between rigor, explainability, and deployability | More moving parts; requires disciplined data model and governance | Moderate | General-purpose assurance tool support | citeturn13view7turn17view0turn20view0turn30view0turn14view0 |

The most important practical takeaway from the table is that **model choice should follow the dominant uncertainty mode** in your case. If the hard part is incomplete or conflicting evidence, Dempster–Shafer or subjective logic will generally be more informative than plain probabilities. If the hard part is dependency between multiple argument legs, Bayesian networks are stronger. If the hard part is reviewer alignment and explainability, ordinal rubrics and fuzzy/linguistic layers are more usable. For most real deployments, a hybrid stack is the most defensible default. citeturn20view0turn13view5turn30view0turn14view0turn13view7

## Practical scoring and propagation framework

The most implementation-ready design is a **hybrid rubric-plus-distribution model**. Treat every scored node as having:  
`label` = ordinal confidence label;  
`mean` = latent numeric confidence in [0,1];  
`uncertainty` = either beta parameters, subjective-logic opinion, or belief-function masses;  
`justification` = machine-readable explanation of why the value was assigned;  
`provenance` = the evidence assembly, methods, tools, and reviewers behind it. This aligns with the literature’s emphasis on evidence provenance, confidence in reasoning steps, and explicit treatment of assumptions. citeturn16view0turn18view0turn13view1

For **data inputs**, I recommend the following scored metadata for each evidence item and reasoning node. This is a synthesis rather than a standard, but it is grounded in the uncertainty categories used in the literature and in the assurance standards’ focus on evidence, assumptions, context, and tooling. When software-tool trust matters, incorporate the relevant domain standard factor directly rather than hiding it in an “expert opinion” bucket. citeturn19view1turn13view0turn7search5turn38search7

| Input factor | Node types | Suggested scale | Why it matters |
|---|---|---:|---|
| Evidence rigor | evidence | 0–1 | Formal proof and qualified test campaigns usually justify stronger support than informal review alone |
| Relevance | evidence | 0–1 | Evidence can be high quality yet only weakly connected to the claim |
| Recency / staleness | evidence, assumptions | 0–1 | Safety/security contexts drift; stale evidence should decay unless revalidated |
| Independence | evidence, strategy | 0–1 | Shared datasets, shared tools, common authors, or common assumptions reduce combined value |
| Coverage / completeness | evidence, claim | 0–1 | Tests may cover only part of the operational domain; hazard sets may be incomplete |
| Toolchain assurance | evidence | 0–1 | Qualified or trusted tool chains materially affect confidence in generated evidence |
| Expert calibration quality | evidence, review claims | 0–1 | Expert judgments should not all count equally if calibration data exist |
| Repeatability / reproducibility | evidence | 0–1 | One-off observations are weaker than repeatable results |
| Strategy sufficiency | strategy / reasoning node | 0–1 | Captures how well children really support the parent claim |
| Applicability assumption strength | assumptions / side-claims | 0–1 | Captures operational-profile, domain, and context-appropriateness risk |
| Active defeater burden | any challenged node | 0–1 penalty | Unresolved challenges should visibly suppress confidence |

A useful default **leaf scoring rubric** is to compute a latent mean confidence \( \mu \) from weighted factors, then store uncertainty separately with a “strength of knowledge” parameter \( \kappa \). One practical implementation is:

\[
\mu = \frac{\sum_i w_i f_i}{\sum_i w_i}
\quad\text{or}\quad
\mu = \exp\!\left(\frac{\sum_i w_i \ln(\max(\epsilon,f_i))}{\sum_i w_i}\right)
\]

where \( f_i \) are factor scores such as rigor, relevance, recency, independence, coverage, and toolchain assurance. Use the arithmetic form when you want compensating behavior; use the geometric form when you want weak factors to hurt more strongly. Then encode uncertainty with a beta distribution:

\[
\alpha = 1 + \kappa \mu,\qquad
\beta = 1 + \kappa(1-\mu)
\]

where \( \kappa \) is larger for well-understood leaves and smaller for leaves dominated by expert judgment. This is a proposed engineering synthesis inspired by the literature on Bayesian propagation, subjective logic, beta-distribution evidence representation, and confirmation/weight-of-evidence distinctions. citeturn31search3turn31search4turn30view0turn17view0

For **weighting schemes**, use different weight classes instead of one flattened weight.  
**Per-evidence weights** should capture rigor, relevance, recency, repeatability, and tool qualification.  
**Per-claim weights** should capture scope criticality and required assurance threshold.  
**Per-node weights** should capture reasoning sufficiency, completeness of decomposition, and independence discount.  
This separation matters because the literature repeatedly shows that argument sufficiency and independence are different from evidence strength. Denney’s uncertainty categories, the multi-legged Bayesian literature, and the Assurance 2.0 critique all support this separation. citeturn19view1turn26view0turn17view0

For **propagation in ordinary trees**, I recommend two local operators as your default engine, with more advanced BBN or D–S inference available as an override.

**Conjunctive support / AND-like strategy**  
Use a weighted geometric mean of child confidences, then apply explicit sufficiency and independence discounts:

\[
C_p = \left(\prod_{i=1}^{n} C_i^{w_i}\right)\, S\, I\, A
\]

where \(S\) is strategy sufficiency, \(I\) is independence discount, and \(A\) is applicability/assumption strength.

**Alternative support / OR-like strategy**  
If any child leg can independently establish the parent claim, use:

\[
C_p = 1 - \prod_{i=1}^{n} (1-\lambda_i C_i)
\]

with normalized sufficiency weights \( \lambda_i \in [0,1] \). This is appropriate only when the legs are genuinely alternative routes, not when they are jointly necessary.

**Defeaters / challenges**  
Apply an unresolved-defeater penalty after local propagation:

\[
C_p' = C_p \prod_{j=1}^{m}(1-d_j)
\]

where \(d_j\) is the confidence that defeater \(j\) materially undermines the node. If a defeater is confirmed, suppress the node entirely for review. These formulas are implementation proposals, but they are directly motivated by the literature’s separation of constructive support, defeaters, and residual doubts. citeturn17view0turn13view4turn29view0

When dependencies are complex, switch from local tree formulas to an explicit **Bayesian or belief-function engine**. Use Bayesian networks when you can write meaningful conditional dependencies between argument legs, tool confidence, review quality, and observable evidence. Use Dempster–Shafer when the key issue is ignorance or conflict and you want to preserve “unknown” distinctly from “low confidence.” Do **not** mix the two propagation styles invisibly. Your UI should show which engine produced which score. citeturn13view5turn20view0turn13view6

The storage model should preserve both elicited and derived values. A minimal schema is:

```json
{
  "case_id": "ac-001",
  "nodes": [
    {
      "id": "G1",
      "type": "claim",
      "operator": "AND",
      "score": {"label": "Medium", "mean": 0.61},
      "distribution": {"kind": "derived"},
      "weights": {"sufficiency": 0.90, "independence": 0.85},
      "status": {"logical_valid": true, "active_defeaters": 1}
    },
    {
      "id": "E7",
      "type": "evidence",
      "score": {"label": "High", "mean": 0.82},
      "distribution": {"kind": "beta", "alpha": 17.4, "beta": 4.6},
      "metadata": {
        "rigor": 0.95,
        "relevance": 0.90,
        "recency_days": 21,
        "coverage": 0.78,
        "toolchain_assurance": 0.90,
        "expert_calibration": 0.80
      }
    }
  ],
  "edges": [
    {"from": "E7", "to": "G1.2", "kind": "supports"},
    {"from": "D3", "to": "G1.2", "kind": "challenges"}
  ]
}
```

For APIs, the minimum useful set is:

```text
POST   /cases
POST   /cases/{id}/nodes
POST   /cases/{id}/edges
POST   /cases/{id}/score-leaves
POST   /cases/{id}/propagate
POST   /cases/{id}/sensitivity
POST   /cases/{id}/calibrate
GET    /cases/{id}/snapshot
GET    /cases/{id}/visualization/tree
GET    /cases/{id}/visualization/heatmap
GET    /cases/{id}/visualization/drilldown/{nodeId}
```

Store every propagation run as an immutable snapshot so reviewers can compare score drift over time. This is particularly important for dynamic or evolving assurance cases, which newer model-based assurance platforms increasingly support. citeturn31academia30turn13view10turn9search0

## Calibration, validation, and governance

Calibration must be designed into the process from the start. If experts supply leaf priors, weights, or linguistic ratings, use **structured expert judgment** with seed questions whenever possible. The classical model evaluates experts using statistical accuracy and informativeness, produces performance-based weights, and supports cross-validation by holding out calibration variables. That gives you a defensible way to avoid “all experts count equally” by default. citeturn34view1turn33search0

For numeric confidence values, use **forecast-style validation metrics**. If a node’s confidence predicts a future observable event — for example, whether a review finding appears later, whether a field failure occurs, or whether a test claim survives audit — score that prediction with a proper scoring rule such as the Brier score or log score. Then inspect reliability diagrams to see whether predicted probabilities match observed frequencies. Reliability diagrams are standard instruments for diagnosing miscalibration in probabilistic predictions. citeturn35search4turn35search0turn35search5

For rubric-based or ordinal scoring, validate reviewer consistency separately from predictive calibration. Use **weighted kappa** for ordered categories and **intraclass correlation** where raters assign numeric scores. Weighted kappa is specifically useful for ordinal categories, while ICC is a standard reliability index for inter-rater agreement on quantitative ratings. In practice, set minimum acceptable agreement thresholds for promotion of a rubric into production use. citeturn37search2turn37search0

Every confidence engine should also expose **sensitivity analysis**. Wang and colleagues use sensitivity analysis as a preliminary validation of D–S aggregation rules, and the Bayesian assurance literature similarly shows that apparently benign changes in dependency assumptions can materially alter conclusions. Your tool should therefore compute at least: local sensitivity, tornado ranking of influential leaves, and “dependency stress” scenarios where correlated legs are collapsed or weakened. A confidence score that is highly unstable under small plausible perturbations should be visually marked as fragile. citeturn20view0turn26view0turn19view1

Governance should separate three decisions that are often incorrectly collapsed together:  
the decision that an argument is **structurally/logically acceptable**,  
the decision that confidence is **sufficient for the claim**, and  
the decision that residual doubts are **acceptable for deployment**.  
This separation is a recurring theme in both the critique literature and Assurance 2.0. It is also what keeps the tool from turning a confidence number into an unexamined surrogate for engineering judgment. citeturn13view7turn16view0turn17view0

## Example calculations and visual patterns

The sample process below shows a recommended end-to-end traversal pipeline. It reflects the literature’s distinction between structural validity, confidence propagation, and defeater handling, while also matching what tool-supported workflows need in practice. citeturn17view0turn13view10turn9search0

```mermaid
flowchart TD
    A[Load case graph and metadata] --> B[Validate structure and typing]
    B --> C[Classify nodes: evidence, assumption, claim, strategy, defeater]
    C --> D[Score leaf nodes from metadata and rubrics]
    D --> E[Post-order traversal for propagation]
    E --> F{Propagation engine}
    F -->|Simple tree| G[Apply AND/OR local formulas]
    F -->|Bayesian| H[Run BN inference]
    F -->|Belief functions| I[Run D-S combination]
    G --> J[Apply assumption and context-applicability discounts]
    H --> J
    I --> J
    J --> K[Apply active defeater penalties]
    K --> L[Compute uncertainty bands and sensitivity]
    L --> M[Persist snapshot]
    M --> N[Render heatmap, overlays, drill-down]
```

A concrete branch-level calculation is below. Assume a parent claim `G1` is supported conjunctively by two children `C1` and `C2`. The leaf means were derived from metadata, and the strategy has its own sufficiency and independence terms.

- `C1 = 0.82`
- `C2 = 0.71`
- child weights `w1 = 0.6`, `w2 = 0.4`
- strategy sufficiency `S = 0.90`
- independence discount `I = 0.85`
- applicability assumption `A = 0.95`

Using the proposed weighted-geometric AND operator:

\[
C_{G1} = (0.82^{0.6} \cdot 0.71^{0.4}) \cdot 0.90 \cdot 0.85 \cdot 0.95
\]

\[
0.82^{0.6} \cdot 0.71^{0.4} \approx 0.774
\]

\[
C_{G1} \approx 0.774 \times 0.90 \times 0.85 \times 0.95 \approx 0.562
\]

If there is one unresolved defeater with burden `d = 0.20`, then:

\[
C_{G1}' = 0.562 \times (1-0.20) = 0.450
\]

The point of this style of calculation is not that `0.450` is “the truth.” The point is that the tool can show exactly *why* confidence dropped: weak alternative child, imperfect sufficiency, non-independence, or active challenge. That is much more useful than a bare red/yellow/green color. This caution is strongly supported by both the critique literature and newer Assurance 2.0 work, which emphasize that propagated values are best used comparatively and diagnostically. citeturn13view7turn17view0

A simple Dempster–Shafer example shows the added value of explicit ignorance. Suppose two evidence items support the same child claim “safe” on the binary frame \(\Theta=\{\text{safe}, \text{unsafe}\}\):

- \(m_A(\{\text{safe}\})=0.70,\ m_A(\Theta)=0.30\)
- \(m_B(\{\text{safe}\})=0.60,\ m_B(\{\text{unsafe}\})=0.10,\ m_B(\Theta)=0.30\)

The conflict is \(K = 0.70 \times 0.10 = 0.07\). After Dempster normalization:

\[
m(\{\text{safe}\}) = \frac{0.42 + 0.21 + 0.18}{1-0.07} \approx 0.871
\]

\[
m(\{\text{unsafe}\}) = \frac{0.03}{0.93} \approx 0.032
\]

\[
m(\Theta) = \frac{0.09}{0.93} \approx 0.097
\]

The result is informative precisely because it distinguishes strong support for “safe” from the remaining ignorance \(m(\Theta)\). A plain probability model would often hide that distinction unless you separately model epistemic uncertainty. citeturn20view0turn13view6

A tree-view mockup should combine color, numeric overlay, uncertainty band, and challenge status. Existing tools already exploit visual argument structures because they help reviewers see where attention is needed; the survey literature also shows that assessment features in tools vary widely, leaving room for significantly better confidence visualization. citeturn13view10turn9search0

```mermaid
graph TD
    G1["G1 Top claim
    score: 0.45
    band: [0.34, 0.57]
    defeaters: 1"] --> S1["S1 Decomposition strategy
    sufficiency: 0.90
    independence: 0.85"]
    S1 --> C1["C1 Test-based claim
    0.82
    High"]
    S1 --> C2["C2 Review-based claim
    0.71
    Medium/High"]
    C1 --> E1["E1 Qualified test campaign
    beta(17.4,4.6)"]
    C2 --> E2["E2 Expert review
    beta(6.4,3.6)"]
    G1 -. challenged .-> D1["D1 Defeater
    burden: 0.20"]
```

For the UI, I recommend five synchronized visual layers:

| Layer | Purpose | Recommended behavior |
|---|---|---|
| Heatmap | Rapid scan of weak areas | Color nodes by mean confidence; reserve striped fill for high uncertainty |
| Numeric overlay | Quantitative inspection | Show mean plus interval only on hover by default; pin on demand |
| Dependency overlay | Reveal false independence | Toggle shared-tool / shared-dataset / shared-author arcs |
| Defeater mode | Adversarial review | Show active, refuted, and residual doubts with different edge styles |
| Drill-down panel | Explain score formation | Display leaf metadata, rubrics, provenance, and sensitivity contribution |

A practical color policy is:

- **Green**: mean ≥ 0.80 and interval width small  
- **Amber**: 0.60–0.79 or interval width moderate  
- **Red**: mean < 0.60  
- **Purple stripe**: ignorance/conflict high even if mean is high  
- **Grey hatch**: logically invalid or challenged by open defeater

That last distinction matters. A node can have a numerically high score but still be unfit for acceptance because the argument is structurally unsound or actively challenged. The literature is clear that confidence propagation should not be allowed to conceal argument defects. citeturn13view7turn17view0turn29view0

## Step-by-step integration plan for your tool

The most effective rollout is incremental.

**Phase A — typed argument model.**  
Implement a typed graph with `claim`, `strategy`, `evidence`, `assumption`, `context`, `justification`, and `defeater` nodes, plus `supports`, `challenged_by`, and `in_context_of` edges. If you support multiple notations, keep a notation-independent internal metamodel and adapters for GSN, CAE, and SACM-like serialization. This follows the standardization trajectory from GSN/CAE toward SACM and modern model-based assurance work. citeturn10search0turn10search6turn31academia30

**Phase B — leaf scoring.**  
Create a metadata ingestion layer that computes initial leaf values from evidence records and reviewer rubrics. Pull directly from test repositories, coverage tools, issue trackers, simulation logs, formal-verification outputs, tool qualification dossiers, and review records. Require evidence assemblies to include method, provenance, tools used, reviewer identity or role, date, and operational scope. That recommendation is strongly aligned with Assurance 2.0’s emphasis on evidence assemblies and with model-based assurance approaches that trace to external engineering artifacts. citeturn16view0turn31academia30

**Phase C — propagation profiles.**  
Offer at least three selectable propagation profiles:  
`auditable-simple` for local tree formulas,  
`bayesian-explicit` for dependency-aware inference,  
`belief-ignorance` for D–S propagation.  
Do not force one engine on every project. Instead, let projects declare the default profile at case or subtree level. This mirrors the literature, where different kinds of uncertainty are better handled by different mathematical formalisms. citeturn13view5turn20view0turn30view0turn14view0

**Phase D — challenge management.**  
Make defeaters first-class artifacts. Allow reviewers to attach rebutting, undercutting, and undermining challenges to any node. Track each as `open`, `refuted`, `confirmed`, or `accepted residual doubt`. This directly operationalizes the eliminative and Assurance 2.0 lines of work and is one of the highest-value features you can add for practical review quality. citeturn29view0turn17view0

**Phase E — calibration service.**  
Add a service that periodically re-estimates expert weights, rubric mappings, and decay constants from historical data. This service should: store seed-question results; compute expert-performance weights; calculate reliability diagrams for probability-bearing nodes; and warn when calibration drifts. Confidence systems that are not recalibrated become legacy folklore very quickly. citeturn34view1turn33search0turn35search0

**Phase F — review and decision support.**  
Present three separate review outputs:  
`Structural status` — valid / invalid / challenged  
`Confidence status` — mean, band, model type  
`Decision support` — threshold comparison, residual doubts, dominant contributors  
This keeps the tool from smuggling policy decisions into arithmetic while still helping users prioritize work. citeturn13view7turn17view0

For storage, I recommend separating immutable evidence records from mutable review records and derived propagation snapshots:

```text
tables:
  case
  node
  edge
  evidence_record
  evidence_metric
  reviewer_assessment
  expert_profile
  propagation_profile
  propagation_snapshot
  defeater
  calibration_run
```

For eventing, publish updates like:

```text
evidence.updated
node.rescored
propagation.completed
defeater.opened
defeater.resolved
calibration.completed
snapshot.published
```

That design supports both batch recomputation and live “what-if” interaction.

## Prioritized bibliography and tools

The sources below are the most important starting set for rigorous implementation. Standards and primary/official sources are listed first; then the core research line; then tools.

| Priority | Source | Why it matters |
|---|---|---|
| Essential | **ISO/IEC/IEEE 15026-2** | Defines the minimum structure and content concept for assurance cases; use it as your interoperability baseline even if your notation is GSN or CAE. The ISO page for the withdrawn 2011 edition points to the current 2022 edition. citeturn13view0 |
| Essential | **GSN Community Standard v3** from the entity["organization","Safety-Critical Systems Club","assurance case standards"] ecosystem | Current mainstream graphical notation baseline. Use it to define node types, modularization rules, and editor behavior. citeturn39search8turn39search0 |
| Essential | **SACM 2.x** | Best standards-based metamodel for interchange, traceability, and model-based assurance integration. citeturn10search0turn13view1 |
| Essential | **Toward a Theory of Assurance Case Confidence** | Foundational eliminative-induction / defeater-based confidence framework. citeturn13view3 |
| Essential | **Measuring Assurance Case Confidence using Baconian Probabilities** | Best short primary source for rebutting / undercutting / undermining defeaters and the Baconian `i|n` idea. citeturn29view0 |
| Essential | **A New Approach to Creating Clear Safety Arguments** | Introduces assured safety arguments and the explicit confidence-argument idea. citeturn12search5 |
| Essential | **Towards Measurement of Confidence in Safety Cases** | Early and still influential GSN + Bayesian-network approach; very useful for metadata categories and uncertainty sources. citeturn18view0turn19view1 |
| Essential | **The Use of Multilegged Arguments to Increase Confidence in Safety Claims for Software-Based Systems** | Key source on diversity, multiple evidence legs, and why independence assumptions matter. citeturn26view0 |
| High | **A New Approach to Assessment of Confidence in Assurance Cases** | ARM/Toulmin/BBN bridge; useful when mapping notation structures to explicit probabilistic reasoning. citeturn27view0 |
| High | **A Model for Safety Case Confidence Assessment** | Belief-theory definition with Bayesian propagation; useful as a hybrid precursor. citeturn24view0 |
| High | **Safety Case Confidence Propagation Based on Dempster–Shafer Theory** | Strongest primary source for D–S propagation in structured GSN-like arguments. citeturn20view0 |
| High | **A Probabilistic Model of Belief in Safety Cases** | Important corrective work on probabilistic semantics, context, and large-scale BN representation. citeturn13view5 |
| High | **Confidence Assessment in Safety Argument Structure** | Newer synthesis covering quantitative belief-function propagation and qualitative capacity-based alternatives. citeturn13view6 |
| High | **An Investigation of Proposed Techniques for Quantifying Confidence in Assurance Arguments** | The key critique paper; essential for avoiding overclaiming. citeturn13view7 |
| High | **Confidence in Assurance 2.0 Cases** | Strong modern position that confidence assessment should combine logical, probabilistic, dialectical, and residual-risk perspectives. citeturn16view0turn17view0 |
| Useful | **A Subjective Logic-Based Approach for Assessing Confidence in Assurance Case** | Strongest direct source if you want belief/disbelief/uncertainty triplets and operator-specific propagation. citeturn30view0 |
| Useful | **Representation of Confidence in Assurance Case Evidence** / beta-distribution line | Useful when you want numeric distributions at evidence nodes rather than just point scores. citeturn31search3turn31search4 |
| Useful | **Certus: A domain specific language for confidence assessment in assurance cases** | Best current source for fuzzy/linguistic confidence with inspectable propagation expressions. citeturn14view0turn28academia31 |
| Useful | **Reasoning About Confidence and Uncertainty in Assurance Cases: A Survey** | Good secondary orientation across qualitative and quantitative schools. citeturn28search4turn28search6 |

For domain standards that should inform leaf scoring and toolchain-assurance inputs, the two most relevant are the automotive requirement on **confidence in the use of software tools** in ISO 26262 supporting processes, and the aviation acceptance of **DO-330 Software Tool Qualification Considerations** referenced by the entity["organization","Federal Aviation Administration","us aviation regulator"] in AC 20-115D. If your tool turns test, static analysis, model checking, or theorem proving outputs into assurance evidence, these factors should appear explicitly in your scoring rubric. citeturn7search5turn38search7turn38search11

For tools, the current practical set to examine is:

| Tool / platform | Why it matters |
|---|---|
| **ASCE** from entity["company","Adelard","assurance case software"] | Mature commercial baseline; supports GSN v3 and newer Assurance 2.0-oriented features, including visual management of large cases. citeturn13view10turn39search3 |
| **D-Case Editor** | Long-running open typed editor supporting GSN, pattern libraries, consistency checking, and monitoring hooks. citeturn32search13turn32search7 |
| **PREMIS** | SACM/ISO-aligned modular GSN tooling with evidence repository integration and support for defeaters. citeturn32search19turn10search4 |
| **ACCESS / ACME research line** | Strong model-based assurance architecture with traceability to heterogeneous engineering artifacts and automated evaluation hooks. citeturn31academia30turn10search8 |
| **Assurance-case assessment tool surveys** | Use these to benchmark your feature set against prior tooling and avoid rediscovering basic assessment functions. citeturn9search0turn9search1 |

The disciplined implementation stance that emerges from the literature is straightforward: **treat confidence as a managed, explainable, and calibratable attribute of the assurance case, not as a magical number attached to a diagram.** If your tool makes structure, provenance, uncertainty, dependency, and challenge status all visible together, it will already be ahead of most published practice. citeturn13view7turn17view0turn9search0