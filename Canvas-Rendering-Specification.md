# Canvas Rendering Specification

## 1. Purpose

This document defines the deterministic layout rules for rendering structured assurance cases on a GUI canvas.

The layout defined in this document represents the primary and general-purpose layout approach. It is intended to support assurance case structures broadly, not only Goal Structuring Notation (GSN), although GSN terminology and examples may be used for illustration.

Future versions of the system may introduce additional layout strategies. This document focuses on the first and main layout model.

The rendering system is NOT a free-form drawing tool. It is a structured layout engine that converts a semantic safety case model into a visual representation using strict, repeatable rules.

---

## 2. Scope

This specification covers:

- General assurance case elements (using GSN as illustrative examples where needed)
- Flow-based layout system (row progression with relative horizontal alignment)
- Deterministic positioning rules
- Parent-child relationships
- Horizontal distribution and vertical flow behavior

Out of scope (for now):

- Edge routing
- Styling and visuals
- User interaction (dragging, editing)
- Persistence format

---

## 3. Element Types

To keep the description in this document clear and manageable, elements are categorized into two groups. This grouping is introduced to separate elements with different placement behavior in the layout.

Within each group, all elements follow identical placement logic, while the placement rules differ between Group 1 and Group 2.

### 3.1 Group 1 (Structural Elements)

These define the argument flow:

- Claim
- Strategy
- Solution

### 3.2 Group 2 (Contextual Elements)

These provide supporting information and attach to Group 1 elements:

- Context
- Assumption
- Justification

In the initial version of the layout system, Group 2 is limited to these elements to keep complexity manageable.

In future extensions, additional element types such as defeaters (counter-claims) may be introduced. These are expected to follow similar layout behavior as Group 2 elements. However, defeaters are explicitly out of scope for this version of the specification.

---

## 4. Layout Model

The canvas uses a computed layout with row-based hierarchy and relative horizontal positioning.

- Group 1 elements define the main argument structure
- Child Group 1 elements move to a new row below their parent
- Multiple Group 1 children are placed on the same child row and separated horizontally
- Group 2 elements are attached to the left or right side of a Group 1 element
- Group 2 elements do not create a new child row for decomposition, but multiple Group 2 elements on the same side are stacked vertically on that side

Positions are computed, not manually assigned.

---

## 5. Root Node (Top Claim)

- The safety case always starts with a single top-level Claim
- This node has no parent

Position:

- row = 0
- column = 0

The top claim may have:

- Group 1 children (below)
- Group 2 attachments (side)

---

## 6. Vertical Layout Rules

Two distinct vertical behaviors exist in the layout system: one for Group 1 decomposition and one for Group 2 stacking.

### 6.1 Group 1 Vertical Progression (Decomposition)

Vertical progression for Group 1 represents argument decomposition.

Rule:

- A Group 1 child node is placed one row below its parent

child.row = parent.row + 1

- Multiple Group 1 children share the same row and are distributed horizontally

### 6.2 Group 2 Vertical Stacking (Side Attachments)

Group 2 elements also use vertical placement, but only within their assigned side (left or right of the parent).

- Group 2 elements do NOT create new decomposition rows
- Instead, they increase the vertical space required for the parent row
- Additional Group 2 elements on the same side are stacked vertically relative to each other

This means:

- Row height is dynamic and depends on Group 2 stacking
- Increased row height pushes all subsequent rows downward

---

## 7. Group 1 Child Placement

There is no special placement rule for Strategy.

Strategy follows the same placement behavior as all other Group 1 elements.

Rules:

- If one Group 1 element is attached to a Group 1 parent, it is placed on the row below the parent
- If multiple Group 1 elements are attached to a Group 1 parent, they are all placed on the same row below the parent and separated horizontally

This means Claim, Strategy, and Solution all follow the same Group 1 placement rules.

---

## 8. Horizontal Layout Rules

Horizontal placement defines how multiple Group 1 child elements are arranged when they share the same child row.

This layout model does NOT use subtree width or tree balancing algorithms.

Instead, horizontal placement is based on simple, deterministic distribution relative to the parent.

### 8.1 Basic Horizontal Distribution

When a Group 1 parent has multiple Group 1 children:

- All children are placed on the same row below the parent
- Children are distributed horizontally around the parent
- The distribution must be deterministic

### 8.2 Distribution Rules

- 1 child → placed directly below the parent

  child.column = parent.column

- 2 children → split evenly left and right

  left child.column = parent.column - 1\
  right child.column = parent.column + 1

- 3 or more children → distributed evenly around the parent

  - children are placed in a symmetric or near-symmetric pattern
  - spacing is implementation-defined but must be consistent
  - ordering must be deterministic

No subtree width calculations are used.

---

## 9. Parent Centering Rule

There is no strict mathematical centering requirement for parent nodes.

Parent positioning emerges naturally from the deterministic placement of children.

Implementations may visually center nodes if desired, but this is not required by the layout rules.

A parent node must be horizontally centered over its children.

This is achieved implicitly via subtree width calculation and column assignment.

---

## 10. Group 2 Attachment Rules

Group 2 elements attach to Group 1 elements as side attachments.

They do not behave like Group 1 child decomposition. Instead, they are distributed to the left and right side of their parent Group 1 element.

### 10.1 Basic Behavior

For a given Group 1 parent:

- Group 1 attachments become child elements on a new row below the parent
- Group 2 attachments remain attachments to the parent itself
- Group 2 attachments are placed to the left and right of the parent

### 10.2 Side Distribution

If a parent has N Group 2 attachments, they are distributed across the left and right side.

Current intended behavior:

- The elements are balanced across the two sides as evenly as possible
- If the number is odd, the left side receives the extra element
- The distribution must be deterministic and must not depend on runtime or iteration order unless a formal ordering (e.g., insertion order or explicit index) is defined and preserved

### 10.2.1 Deterministic Placement Pattern

Placement follows a deterministic alternating/balancing pattern:

- 1 → left
- 2 → left, right
- 3 → left, left, right
- 4 → left, left, right, right
- 5 → left, left, right, right, left

This pattern continues, always keeping the layout balanced while remaining deterministic.

Examples:

- 1 attachment → 1 left, 0 right
- 2 attachments → 1 left, 1 right
- 3 attachments → 2 left, 1 right
- 4 attachments → 2 left, 2 right

### 10.3 Stacking on Each Side

If multiple Group 2 elements exist on the same side of a parent:

- They are stacked vertically on that side
- The side stack order must be deterministic

Example:

- 3 Group 2 elements attached to one parent
- 2 elements placed on the left side, stacked vertically
- 1 element placed on the right side

Conceptual example:

```
Context
Assumption     Claim     Justification
```

### 10.4 Interaction with Group 1 Children

Group 2 attachments belong to the parent Group 1 element.

Group 1 child decomposition is still placed on the next row below the parent. If there are multiple Group 1 child elements, they are all placed on that same child row and separated horizontally.

Conceptual example:

```
Context
Assumption     Claim     Justification
             Strategy
        Claim   Claim   Claim
```

### 10.5 Constraints

- Group 2 elements do NOT count as Group 1 children
- Group 2 elements do NOT define decomposition depth
- Group 2 placement must be deterministic
- Group 2 stacking order must be deterministic
- Group 2 placement must not overlap the main Group 1 child layout

---

## 11. Spacing Constraints

To avoid collisions:

- Minimum horizontal spacing between columns must be defined
- Recommended: each logical column maps to at least 2 visual units

---

## 12. Layout Algorithm

### Step 1: Build Tree

- Parse input model (e.g., SACM)
- Construct hierarchical structure

### Step 2: Compute Layout Structure

- Identify Group 1 parent-child relationships
- Identify Group 2 attachments per node

---

### Step 3: Assign Positions (Top-Down)

Pseudo:

function layout(node, column, row): node.position = (row, column)

```
# Layout Group 1 children
children = node.group1_children

if len(children) == 1:
    layout(children[0], column, row + 1)

elif len(children) == 2:
    layout(children[0], column - 1, row + 1)
    layout(children[1], column + 1, row + 1)

elif len(children) > 2:
    # distribute evenly around parent
    for i, child in enumerate(children):
        child_column = column + offset(i, len(children))
        layout(child, child_column, row + 1)
```

---

### Step 4: Attach Group 2 Elements

- For each Group 1 element, count attached Group 2 elements
- Distribute them between left and right sides
- Stack multiple attachments vertically on the same side
- Keep the placement deterministic and non-overlapping relative to the parent and its Group 1 child row

---

## 13. Determinism Requirement

Given the same input model:

- The layout must always produce identical positions
- No randomness or manual adjustment is allowed

---

## 14. Future Extensions

To be defined later:

- Edge routing rules
- Expand/collapse behavior
- Away-goal rendering
- Multi-canvas navigation
- Interaction model

---

## 15. Layout Examples (Normative)

The following examples illustrate expected layout behavior.

Note on representation:

- ASCII diagrams are used for quick reference but can be hard to read for complex cases
- Implementations SHOULD provide visual diagrams (e.g., draw\.io, SVG, or embedded images) alongside these examples
- The visual diagrams are considered the primary reference for layout intent, while ASCII remains a simplified fallback
- Where possible, each example SHOULD include a linked or embedded diagram in the repository (e.g., draw\.io files stored in GitHub)

This ensures clarity when interpreting stacking, alignment, and spacing behavior.

### Example 1: Single Group 2 + Single Group 1 Child

A Group 1 element has:

- one Group 2 attachment
- one Group 1 child

Expected layout:

```
    G2     G1
           G1
```

Explanation:

- The single Group 2 element is placed on the left side of the parent
- The Group 1 child is placed on the next row below the parent
- Group 2 does not affect the child row positioning

---

### Example 2: Two Group 2 + Single Group 1 Child

A Group 1 element has:

- two Group 2 attachments
- one Group 1 child

Expected layout:

```
    G2     G1     G2
           G1
```

Explanation:

- Two Group 2 elements are distributed evenly: one left, one right
- The Group 1 child is placed on the next row below the parent
- Group 2 attachments do not shift the Group 1 child row

---

### Example 3: Three Group 2 + Single Group 1 Child

A Group 1 element has:

- three Group 2 attachments
- one Group 1 child

Expected layout:

```
    G2
           G1     G2
    G2     
           G1
```

Explanation:

- Three Group 2 elements are distributed as two on the left and one on the right
- The two left-side elements are stacked vertically
- The additional stacked element increases the vertical space required for the parent row
- This causes the Group 1 child row to be pushed further down
- Group 2 stacking therefore affects vertical spacing, but does not change Group 1 decomposition rules

Additional rule clarification:

- There is no fixed limit to the number of Group 2 elements
- Distribution continues in a balanced manner (left/right)
- When one side receives multiple elements, they are stacked vertically in order

---

---

### Example 4: Three Group 2 + Two Group 1 Children

A Group 1 element has:

- three Group 2 attachments
- two Group 1 children

Expected layout:

```
    G2
           G1     G2
    G2
       G1       G1
```

Explanation:

- Three Group 2 elements are distributed as two on the left and one on the right
- The two left-side elements are stacked vertically
- The Group 1 children are placed on the same row below the parent
- The children are split horizontally and distributed evenly
- The vertical stacking of Group 2 elements increases the height of the parent row
- This pushes the child row further down, but does not affect horizontal distribution

---

---

### Example 5: Nested Application (Rules Apply Recursively)

A Group 1 element has:

- three Group 2 attachments
- two Group 1 children

Each child Group 1 element also has its own Group 2 attachments.

Expected layout (conceptual):

```
        G2
              G1     G2
        G2

  G2     G1     G2         G1
  G2
```

Explanation:

- The same rules apply recursively to all sub-claims (Group 1 nodes)
- Each Group 1 node independently distributes its own Group 2 attachments (left/right with stacking)
- Each Group 1 node computes its own child row for Group 1 children
- Vertical space expansion caused by Group 2 stacking at any level pushes all descendant rows further down
- Horizontal distribution of siblings remains local to each parent and is not affected by ancestor siblings

---

## 16. Summary

This specification defines a deterministic mapping from a GSN model to a grid-based layout.

The system prioritizes:

- Structural correctness
- Reproducibility
- Compatibility with formal safety case standards

This is not a diagramming tool, but a structured argument visualization engine.

