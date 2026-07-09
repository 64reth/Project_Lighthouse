# Appendix A

# Proof of Computational Feasibility

## Hypothesis

Visual Interactive Design can be represented as a constrained optimisation problem in which:

- the **Canon** defines a set of mandatory constraints,
- the **Imprint** defines a weighted preference model,
- the **Renderer** searches for an Experience satisfying both.

This does **not** prove that a production-scale VID system exists today.

It demonstrates that the architecture is computationally expressible and therefore amenable to engineering.

---

## Example 1 — Canon as Boolean Constraints

```python
canon = {
    "species": "Idiran",
    "legs": 3,
    "arms": 3,
    "symmetry": "trilateral",
    "hooved": True,
}
```
