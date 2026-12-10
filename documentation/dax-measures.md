# DAX measures

Assignment 2 report documents the following measures (formatting normalized):

```dax
Total Units = SUM(Fact_Sales[UnitsSold])
Total Revenue = SUM(Fact_Sales[Revenue])
ASP = DIVIDE([Total Revenue], [Total Units])
5G Units = CALCULATE([Total Units], Fact_Sales[Has5G] = TRUE())
% 5G = DIVIDE([5G Units], [Total Units])
Market Share by Brand = DIVIDE([Total Revenue], CALCULATE([Total Revenue], ALL(Fact_Sales[Brand])))
```

Assignment 3 describes a price multiplier and promotion multiplier, each ranging from 0.90 to 1.10. The following pseudocode expresses the documented scenario logic; parameter and measure names must be checked against the actual model before execution:

```text
Units_Scenario = Units * Promotion_Parameter
ASP_Scenario = ASP * Price_Parameter
Revenue_Scenario = Units_Scenario * ASP_Scenario
```

These formulas were transcribed from reports, not extracted from or executed against the PBIX semantic model. The brand-share denominator depends on filter context and should be tested before reuse.
