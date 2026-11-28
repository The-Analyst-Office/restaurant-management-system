# Gabe's Restaurant Management System

An object-oriented programming project modelling restaurant brands, franchise locations, menus, serving hours and customer bills.

## Features
- Five menus across two restaurant brands and three locations.
- Calculate order totals using menu prices.
- Find available menus at a specified hour.
- Reject unknown menu items and support repeated purchases.

## Class design
| Class | Responsibility |
| --- | --- |
| `Menu` | Stores menu items, prices and serving hours; calculates bills. |
| `Franchise` | Stores a location and its menus; filters menus by time. |
| `Business` | Groups franchise locations under a brand. |

The classes demonstrate composition, constructors, instance attributes, methods, string representations, dictionaries and lists.

## Run locally
Open `restaurant_management.ipynb` in Jupyter Notebook or JupyterLab and run all cells from top to bottom. GitHub displays the saved notebook and its outputs without running it. The code uses standard Python only.

## Example results
- Breakfast order: 13.50
- Early bird order: 21.50
- Menus at noon: brunch, kids
- Menus at 17:00: early bird, dinner, kids

## Verification
The notebook includes ten executed assertion checks.

## Design decisions and limitations
- Times use 24-hour notation, with opening times included and closing times excluded.
- Unknown dishes raise `ValueError`; names must match menu keys.
- Prices use the exercise's numeric values without assuming a currency. Float arithmetic rounded to two decimal places is sufficient for this educational demo; production billing would use decimal or integer minor-unit arithmetic.
- The application is an in-memory notebook demonstration, not a production point-of-sale system. No database, tax calculation or payment processing is included.

## Acknowledgement
Based on Codecademy's *Basta Fazoolin' with My Heart* Python classes project. Includes a structured demonstration, documentation and assertion checks. Review and understand the implementation before presenting it as part of a learning portfolio.
