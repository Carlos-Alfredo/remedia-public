# SCOPE segment patterns

Git `57014fe1` · `build_scope_trigger_segment`

Emitted as `## SEGMENT [SCOPE]` when non-empty.

## Pass 1 (detection)

```text
## SEGMENT [SCOPE]
- Unit under review: pharmacotherapy for {health_problem} and its linked regimen as a whole (not one drug in isolation).
- Judge only agents linked to this health problem; other chart medications are background context.
```

## Pass 2 (detection)

```text
## SEGMENT [SCOPE]
- Unit under review: acquisition of drug therapy for {health_problem} (linked regimen evaluated as a whole, not one drug in isolation).
- Do not pivot to a different health problem or to disease-modifying therapy outside this acquisition scope.
```

## Pass 3 (detection)

```text
## SEGMENT [SCOPE]
- Unit under review: the target medication in the context of {health_problem} and its linked regimen — not the drug's other indications.
- Bound the review to this medication line and the active health-problem context.
```

## Pass 4 (detection)

```text
## SEGMENT [SCOPE]
- Unit under review: the target medication in the context of {health_problem} and its linked regimen — not the drug's other indications.
- Bound the review to this medication line and the active health-problem context.
```

## Pass 5 (detection)

```text
## SEGMENT [SCOPE]
- Unit under review: the target medication in the context of {health_problem} and its linked regimen — not the drug's other indications.
- Bound the review to this medication line and the active health-problem context.
```

## Pass 6 (detection)

```text
## SEGMENT [SCOPE]
- Unit under review: the target medication in the context of {health_problem} and its linked regimen — not the drug's other indications.
- Bound the review to this medication line and the active health-problem context.
```

## Pass 7 (detection)

```text
## SEGMENT [SCOPE]
- Unit under review: the target medication in the context of {health_problem} and its linked regimen — not the drug's other indications.
- Bound the review to this medication line and the active health-problem context.
```
