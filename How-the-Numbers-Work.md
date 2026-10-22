# How the Numbers Work

EcoPlan reports physical units (servings, kg, items, ₹). Nothing is scored or rated, and no value is invented. These are estimates, not measurements.

## Food

For each meal:
- **Servings** = attendees × participation rate, rounded up to a whole number.
- **Vegetarian servings** (mixed diet) = servings × vegetarian ratio, rounded; non-vegetarian is the remainder.
- **Potential waste (servings)** = servings × food waste percentage.
- **Potential waste (kg)** = waste servings × serving weight (kg).

### Three ways to get the cost
| Approach | You provide | Total cost |
| --- | --- | --- |
| A | A known total | That total, shared across meals by servings |
| B | A known unit cost | Unit cost × quantity |
| C | Nothing (assumptions) | Sum of servings × cost per serving, per meal |

If any needed price is missing under C, cost is reported as **unavailable** instead of guessed. If the serving weight is missing, waste is reported in servings only.

### Budget comparison
- Remaining budget = food budget − total cost
- Over budget when total cost > food budget
- Variance = total cost − food budget

## Worked example (illustrative arithmetic)
100 attendees, one lunch, baseline defaults: participation 0.90, ₹140 per serving, waste 12%, 0.35 kg per serving, vegetarian ratio 0.70.

| Step | Calculation | Result |
| --- | --- | --- |
| Servings | 100 × 0.90 | 90 |
| Vegetarian / non-vegetarian | 90 × 0.70, then the rest | 63 / 27 |
| Catering cost | 90 × ₹140 | ₹12,600 |
| Potential waste (servings) | 90 × 0.12 | 10.8 |
| Potential waste (kg) | 10.8 × 0.35 | 3.78 kg |

All defaults can be changed per event.

## Waste
Waste is **counted in items**, with no forced conversion to kilograms. Four streams:
1. **Food waste:** taken from the food module, or overridden by you.
2. **Packaging:** plate, cup, spoon, fork, glass, other.
3. **Plastic:** water bottle, plastic bag, wrapper, plastic cup, other.
4. **Other:** decorations, broken items, mixed waste, food containers, other, plus custom items.

Quantities can be based on **per person, per meal, per event, or custom** counts. The reusable vs single-use split comes from assumptions you can override. Paper waste is deliberately not implemented yet.

## Rules and recommendations
- A vegetarian-only requirement is flagged as violated (if required) or a warning (if preferred) when any meal contains non-vegetarian servings.
- A budget deficit produces a recommendation with the exact shortfall.
- A buffer-calibration suggestion appears only when its assumption exists and participation is high relative to it.
- Redistribution of surplus food and reusable serviceware are waste-module recommendations.

## Plan alternatives
Three plans (*Cost-First Ledger*, *Pragmatic Balance*, *Maximum Circularity*) are generated from the same engines, so every figure traces back to the rules above.

Full derivations are in `docs/modules.md` in the repository.