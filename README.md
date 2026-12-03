# Split-Smart — original Java logic connected to a web frontend

## Run on Windows
Open CMD in this folder (the folder containing `src`, `public`, and `README.md`), then:

```cmd
javac --add-modules jdk.httpserver -d out src\SplitSmart.java src\SplitSmartWebServer.java
java --add-modules jdk.httpserver -cp out SplitSmartWebServer
```
Open http://localhost:8080. Keep the terminal open while using the app.

## What is preserved
`SplitSmart.java` retains the original console workflow, `Expense` data model, amount validation, member ordering, paise-based equal split and remainder distribution, balance calculation, and category report calculation. The web server calls the same public calculation methods (`parseAmount`, `calculateShares`, `calculateBalances`, `calculateCategoryTotals`) rather than maintaining a second copy of the money-splitting rules.

## Web functionality
- Working Overview / Expenses / Balances / Reports navigation
- Multiple groups, group switching, group creation, rename and delete
- Add, edit and delete expenses
- Select payer and participants; custom category names supported
- Balances and category reports recalculate after changes
- Groups and expenses persist in `data/splitsmart.ser` across server restarts

## Notes
This is a local single-user demo server. It does not include authentication or internet deployment. Group member lists are locked after creation so existing expense participant shares are not silently corrupted. To change membership safely, create a new group.
