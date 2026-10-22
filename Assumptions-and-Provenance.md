# Assumptions and Provenance

## Precedence
Every parameter is resolved in this order:

    event-specific  →  global  →  missing

If nothing is found, the result is **missing** and says so. The engine never fills in a guess.

## Source types
| Source | Meaning |
| --- | --- |
| `USER_PROVIDED` | Entered by the organiser |
| `REFERENCE` | From a benchmark or quote |
| `ASSUMED` | A default used because nothing better exists |
| `ACTUAL` | Measured after the event |
| `ML_PREDICTED` | Produced by an optional model |

## Food parameters
| Key | Unit | Meaning |
| --- | --- | --- |
| `meal_participation_rate_{meal}` | ratio | Expected attendance for that meal |
| `meal_participation_rate_default` | ratio | Fallback attendance rate |
| `meal_cost_per_serving_{meal}` | INR/serving | Catering price for that meal |
| `meal_cost_per_serving_default` | INR/serving | Fallback price |
| `vegetarian_ratio` | ratio | Vegetarian share for mixed diets |
| `food_waste_percentage` | ratio | Expected surplus fraction |
| `food_serving_weight_kg_default` | kg/serving | Average portion weight |
| `food_participation_attrition_buffer_rate` | ratio | Preparation safety margin |

Meal keys include breakfast, lunch, dinner, snacks, high tea and refreshments.

## Baseline values
Migration `002_seed_baseline_assumptions` loads starting values for Indian college events (for example lunch participation 0.90, vegetarian ratio 0.70, waste 12%, 0.35 kg per serving). **Treat them as editable starting points, not audited data.** Replace them with your caterer's quotes and your own measurements.

## Changing an assumption
Use the assumptions API (see [[API Reference]]) to create, update or delete values. Event-specific values override global ones for that event only.