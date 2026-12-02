# Power BI DAX Patterns

Practical, reusable DAX measures for Power BI reports — time intelligence, ranking, running totals and more.
Each pattern assumes a simple star schema: a `Sales` fact table, a `Product` dimension and a marked `Date` table.

## Base measure

```dax
Total Sales = SUM ( Sales[Amount] )
```

## 1. Date table

A proper date table is the foundation of every time-intelligence calculation. Mark it as a Date Table in Power BI.

```dax
Date =
ADDCOLUMNS (
    CALENDARAUTO (),
    "Year", YEAR ( [Date] ),
    "Month", FORMAT ( [Date], "MMM" ),
    "MonthNo", MONTH ( [Date] ),
    "Quarter", "Q" & QUARTER ( [Date] )
)
```

## 2. Year-over-Year %

```dax
YoY % =
VAR PY =
    CALCULATE ( [Total Sales], SAMEPERIODLASTYEAR ( 'Date'[Date] ) )
RETURN
    DIVIDE ( [Total Sales] - PY, PY )
```

## 3. Running total

```dax
Running Total =
CALCULATE (
    [Total Sales],
    FILTER ( ALLSELECTED ( 'Date' ), 'Date'[Date] <= MAX ( 'Date'[Date] ) )
)
```

## 4. Dynamic Top N ranking

Ranks products by sales and respects slicer selections.

```dax
Product Rank =
RANKX ( ALLSELECTED ( Product[Name] ), [Total Sales],, DESC, DENSE )
```

## 5. Safe % of total

`DIVIDE` handles divide-by-zero without errors.

```dax
% of Total =
DIVIDE ( [Total Sales], CALCULATE ( [Total Sales], ALLSELECTED () ) )
```

## Tips

- Prefer `DIVIDE` over the `/` operator.
- Use variables (`VAR`) to make measures readable and avoid repeated calculation.
- Keep a single marked Date table and build all time intelligence on it.

---

More patterns coming soon. Suggestions welcome via Issues.
