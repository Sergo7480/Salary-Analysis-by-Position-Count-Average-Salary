# Salary Analysis by Position (Count & Average)

This notebook analyzes wage data grouped by job position. It calculates:
- **count** — the number of records per position
- **avg** — the average monthly salary for each position (rounded)

The result is a clear table summarizing how many employees are in each role and what their average salary looks like.

## Key steps
1. Group data by `Посада` (Position) in the source DataFrame `df`.
2. Compute `count` and `avg` salary statistics.
3. Use `.agg()` for efficient computation, or fallback to manual calculation via `apply`.
4. Save results into `python_data` for easy review.
5. Display descriptive statistics of the salary averages using `describe()`.

```python
python_data = (df.groupby('Посада')
                 .agg(count=('Посада', 'size'),
                      avg=('Зарплата на місяць', 'mean'))
                 .assign(avg=lambda x: x['avg'].round(0)))
python_data['avg'].describe()
```

## What you get
- Quickly see the number of employees per position and their average salary.
- Identify top-earning roles and potential salary inequalities.
- Use aggregated data as input for visualizations or reports.

## Who this helps
- **Analysts** needing insights on company compensation patterns.
- **HR professionals** preparing wage distribution reports.
- **Data beginners** learning how to group, aggregate, and describe data in Pandas.
