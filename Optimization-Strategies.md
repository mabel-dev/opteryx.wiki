
Strategy                     | Type         | Status
:--------------------------- | :----------- | :----------
[Split Conjunctive Predicates](#split-conjunctive-predicates) | Heuristic    | Implemented
[Predicate Pushdown](#predicate-pushdown)                     | Schema-Aware | Implemented
[Projection Pushdown](##projection-pushdown)                  | Schema-Aware | Implemented
[Morsel Defragmentation](#morsel-defragmentation)             | Heuristic    | Designed
[Predicate Rewriter](#predicate-rewriter)                     | Heuristic    | Considered
[Aggregate Pushdown](#aggregate-pushdown)                     | Schema-Aware | Considered
[Literal JOIN rewrite](#literal-join-rewrite)                 | Schema-Aware | Considered
[Use Heap Sort](#use-heap-sort)                               | Heuristic    | Considered
[Use pass-thru DISTINCT](#use-pass-thru-distinct)             | Heuristic    | Considered
[Limit Pushdown](#limit-pushdown)                             | Heuristic    | Considered
[IN (subquery) to JOIN](#in-subquery-to-join)                 | Schema-Aware | Considered
[CTE rewrite](#cte-rewrite)                                   | Heuristic    | Considered
[Subquery flattening](#subquery-flattening)                   | Schema-Aware | Considered
[JOIN ordering](#join-ordering)                               | Cost-Based   | Considered
[Predicate Ordering](#join-ordering)                          | Cost-Based   | Considered
[Predicate Flattening](#predicate-flattening)                 | Schema-Aware | Attempted


### Split Conjunctive Predicates

### Predicate Pushdown

### Projection Pushdown

### Morsel Defragmentation

### Predicate Rewriter
- demorgans laws
- negative filter reduction

### Aggregate Pushdown
into SQL sources

### Literal JOIN rewrite

### Use Heap Sort

### Use pass-thru LIMIT

### Limit Pushdown

### IN (subquery) to JOIN

### CTE rewrite

### Subquery flattening

### JOIN ordering

### Predicate Ordering

### Predicate Flattening