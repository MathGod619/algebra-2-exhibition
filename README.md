# life-and-car-exhibition
An interactive Algebra 2 exhibition (Exponential Functions Project) about buying a first car, credit, budgeting, and modeling with data.

**index.html** is the 8-step project, built around one question: *will you be underwater on your first car?*

1. **Paycheck**: a 15-question habits quiz about teen spending, with no dollar amounts and no mention of the car until it is finished, sets living costs, then a real San Diego job and rental give take-home pay and a monthly budget. The budget comes only from the quiz; students can't edit it
2. **Credit**: a simplified score simulator using FICO's five published category weights (the simulated tier sets the loan APR), 24% APR credit card checks, a doubling-time question, a payoff simulator, and research on a real card
3. **Car**: a real listing from 2016 or newer, plus insurance worked out from age and driving record (The Zebra 2026 California full-coverage averages), miles from commute and other driving, San Diego gas prices (AAA, Dec 4, 2026), tanks of gas, CO₂ (EPA 8,887 g/gal), and maintenance from miles (AAA 2025, 11.04¢ a mile, 9.75¢ for hybrids). Students with their own electric car enter kWh per 100 miles and range instead, pick where they charge (SDG&E home average 45.5¢/kWh, CPUC 2026; Electrify America California 66¢/kWh, Dec 2026), count full charges a month, and get grid CO₂ (EPA eGRID2023, 0.194 kg/kWh) and EV maintenance (AAA 2025, 10.07¢ a mile). Gas-price shocks in the stress test skip electric cars.
4. **Loan**: down payment, term, and tax and fees; the first two months of the payoff schedule worked by hand, which unlocks the rest of the schedule and the loan comparisons; a 3/5/7/10-year comparison; 20% down; and leasing, balloon and upside-down explainers. The payoff schedule is data set #1
5. **Value data**: asking prices for older model years of the same car. This is data set #2
6. **Model it**: exponential V(t) = a·bᵗ for value and quadratic D(t) = pt² + qt + c for the balance. Students guess with sliders, run both regressions in Desmos, enter the results, find V(3) by hand, and solve for the crossing before the site shows the underwater graph. The value model must match the regression on their own data; the loan model is judged by its biggest miss in dollars. Students whose plan is never underwater (or for under 12 months) get a fourth part, "Break it": build a loan that is underwater for at least a year, model it, and solve for its crossing
7. **Fix it & defend it**: what-if changes, original vs. now, a five-year true cost, a decision, and a visitor question
8. **Stress test**: the student's final plan runs through four real downturns (2001 recession, 2008 Great Recession, 2020 COVID shutdown, 2021–22 used-car boom and inflation) plus a 3-month layoff, each starting 6 months after the purchase. Only the student's savings line is saved each month; other leftover money is spent, and is cut first when pay drops. Students first find their car's value after a 6.3% drop, how many months their savings would cover, and the least they could save to get through the layoff (6s ≥ 3 × (costs − unemployment)), then see months without pay, lowest savings and months underwater for each. Market numbers are sourced (BLS, Cox Automotive Manheim index, EIA, AAA, California EDD, CARES Act); how hard each kind of job was hit is a classroom estimate based on BLS industry data (`CRISES` in the code)

The written questions from the original Google Doc are built into each step. **Project ▾ → My report** prints every answer and check for grading. **Exhibition board** is the poster, and its **Download graph** button saves the underwater graph as a PNG for Canva or Slides. **How you're graded** is a 20-point rubric (`RUBRIC` in the code), also printed at the end of the report.

Three teacher checkpoints sit at the end of steps 2, 4 and 6 with a checklist, questions to ask out loud, and a box for initials. The report shows each sign-off and the numbers at that moment. Initials are not secure and nothing is locked behind them.

`classic.html` is the previous 14-step version. `car-lab.html` is the standalone loan and value calculator and Desmos data page.

Photos: Wikimedia Commons, CC BY-SA 4.0 (MercurySable99, Elise240SX, Vauxford).

## License

The original project software and accompanying documentation authored by Anthony Putaro are available under the [MIT License](LICENSE). Third-party material, including Wikimedia Commons photographs embedded in the HTML, remains subject to its original licenses and attribution requirements; the MIT License does not relicense those materials or any external libraries, services, trademarks, or other third-party content.
