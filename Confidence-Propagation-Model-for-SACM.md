# Confidence Propagation Model for SACM

## 1. Purpose

This document defines a formal confidence propagation model for assurance cases represented in SACM (Structured Assurance Case Metamodel), along with a practical approach for encoding confidence-related data within SACM XML.

The goal is to:

- Introduce a **quantitative confidence layer** on top of SACM
- Maintain **full SACM compatibility** (optional feature)
- Enable **traceable, explainable confidence computation**
- Support future **AI-assisted confidence estimation**

---

## 2. Design Principles

### 2.1 Separation of Concerns

- SACM remains the **source of truth for argument structure**
- Confidence is an **overlay model**, not a replacement

### 2.2 Optional Activation

- Confidence modeling must be **opt-in**
- The tool must function fully without it

### 2.3 Transparency

- All confidence values must be:
  - Traceable
  - Explainable
  - Reproducible

### 2.4 Extensibility

- The model must support:
  - Different propagation strategies
  - Multiple confidence sources (expert, AI, evidence quality)

---

## 3. Core Concepts

### 3.1 Confidence Value

A normalized scalar value:

```
confidence ∈ [0, 1]
```

Where:
- 1.0 = Complete confidence
- 0.0 = No confidence

---

### 3.2 Confidence Types

Each element may contain multiple confidence dimensions:

| Type              | Description |
|------------------|------------|
| epistemic        | Uncertainty due to lack of knowledge |
| aleatory         | Inherent variability |
| evidence_quality | Strength of supporting evidence |
| review_confidence| Confidence from expert review |

---

### 3.3 Confidence Source

Each confidence value must declare origin:

- manual (expert judgment)
- computed (propagation)
- ai_estimated
- derived_from_evidence

---

## 4. Formal Propagation Model

### 4.1 Graph Definition

Let the assurance case be a directed graph:

```
G = (N, E)
```

Where:
- N = nodes (Claims, Artifacts, etc.)
- E = relationships (AssertedInference, etc.)

Each node has:

```
C(n) = confidence of node n
```

---

### 4.2 Propagation Rules

#### 4.2.1 AND (Conjunctive Support)

Used when all children are required.

```
C(parent) = Π C(child_i)
```

Alternative (less pessimistic):

```
C(parent) = min(C(child_i))
```

---

#### 4.2.2 OR (Alternative Support)

Used when any child is sufficient.

```
C(parent) = 1 - Π (1 - C(child_i))
```

---

#### 4.2.3 Weighted Contribution

Each child has weight w_i:

```
C(parent) = Σ (w_i * C(child_i))
```

Where:

```
Σ w_i = 1
```

---

#### 4.2.4 Evidence Confidence

If node is supported by evidence:

```
C(node) = C(evidence) * trust_factor
```

---

#### 4.2.5 Confidence Decay

Optional depth penalty:

```
C'(n) = C(n) * e^{-λ * depth}
```

---

## 5. Strategy Mapping

| SACM Element        | Confidence Rule |
|---------------------|----------------|
| AssertedInference   | AND / OR / Weighted |
| AssertedContext     | Multiplicative modifier |
| ArtifactReference   | Evidence confidence |
| Assumption          | Confidence penalty |
| Justification       | Confidence boost |

---

## 6. SACM XML Extension Design

### 6.1 Approach

Use **non-intrusive extension via properties**.

This avoids breaking SACM compliance.

---

### 6.2 Node-Level Confidence

```xml
<Claim id="C1" name="System is safe">
  <property name="confidence" value="0.85"/>
  <property name="confidence_source" value="manual"/>
</Claim>
```

---

### 6.3 Relationship-Level Rules

```xml
<AssertedInference id="AI1">
  <property name="confidence_rule" value="AND"/>
</AssertedInference>
```

---

### 6.4 Weighted Example

```xml
<AssertedInference id="AI2">
  <property name="confidence_rule" value="WEIGHTED"/>
</AssertedInference>

<Claim id="C2">
  <property name="weight" value="0.6"/>
</Claim>

<Claim id="C3">
  <property name="weight" value="0.4"/>
</Claim>
```

---

### 6.5 Evidence Confidence

```xml
<ArtifactReference id="E1">
  <property name="confidence" value="0.9"/>
  <property name="trust_factor" value="0.8"/>
</ArtifactReference>
```

---

## 7. Computation Engine

### 7.1 Evaluation Order

1. Identify leaf nodes
2. Assign base confidence
3. Traverse graph bottom-up
4. Apply propagation rules

---

### 7.2 Cycle Handling

- Detect cycles
- Either:
  - Reject model
  - Or use iterative convergence

---

### 7.3 Caching

- Cache computed confidence per node
- Invalidate on change

---

## 8. Tool Behavior

### 8.1 User Controls

- Enable/disable confidence modeling
- Select propagation strategy
- Override computed values

---

### 8.2 Visualization

- Color coding (e.g. red → green)
- Numeric labels
- Confidence heatmap

---

### 8.3 AI Integration

AI may:

- Suggest initial confidence values
- Detect weak argument structures
- Recommend additional evidence

---

## 9. Compliance Considerations

### 9.1 SACM Compatibility

- Core SACM model remains valid
- Extensions are optional metadata

### 9.2 Export Options

- Standard SACM (strip confidence data)
- Extended SACM (include confidence)

---

## 10. Future Extensions

- Bayesian confidence propagation
- Dempster-Shafer theory integration
- Sensitivity analysis
- Confidence uncertainty intervals

---

## 11. Summary

This model introduces:

- A formal, quantitative confidence framework
- A non-intrusive SACM extension mechanism
- A scalable approach for tool implementation

It bridges the gap between:

- Structural assurance arguments (GSN/SACM)
- Quantitative reasoning about confidence

This provides a strong foundation for advanced safety case analysis and AI-assisted assurance.

