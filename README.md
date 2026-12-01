Safe Water Collection Risk Calculator
A standalone, offline HTML application for assessing potential risks associated with collecting water. The calculator is intended for research screening, awareness and planning.
Overview
The application asks nine questions about water collection conditions and provides:
An overall risk score from 0 to 100.
A risk classification: Low, Moderate, High or Critical.
A breakdown across six risk domains.
The three highest-priority recommended actions.
Three vulnerability toggles that increase the calculated score.
A Reset to illustration control that restores the model's default assessment scenario.
A print option for the current assessment.
The application runs locally in a modern web browser. It does not require an internet connection, web server, database, account or installation process.
Files
The delivered prototype is a single self-contained file:
```text
Safe_Water_Collection_Risk_Calculator.html
```
The scoring model from `water_risk_model.json` is embedded in the HTML file. The JSON file is therefore not required at runtime.
Getting started
Download `Safe_Water_Collection_Risk_Calculator.html`.
Save it to a folder on your computer.
Open the file in a modern browser such as Google Chrome, Mozilla Firefox or Microsoft Edge.
Complete the nine assessment questions.
Select the vulnerability factors that apply.
Review the score, classification, domain breakdown and priority actions.
Select Print assessment if you need a paper or PDF copy.
To start another assessment, select Reset to illustration. This restores the default answers defined in the supplied model and clears all vulnerability toggles.
Assessment questions
The calculator uses these nine inputs from the supplied model:
Water source.
Round-trip collection time.
Load per trip.
How the water is carried.
Usual time of collection.
Who goes along.
Treatment at home.
Storage container.
Season.
Vulnerability factors
The following toggles can increase the calculated score:
Pregnant.
Collector is under 18.
Open wounds or current illness.
The factors are multiplicative. The combined multiplier is capped at 1.5.
Risk domains and weights
The model calculates six domain scores and applies the specified weights:
Risk domain	Weight
Waterborne disease	25%
Load and posture	20%
Vectors and wildlife	10%
Falls and drowning	10%
Personal safety	15%
Time and opportunity	20%
Each domain score is bounded between 1 and 5.
Scoring method
The application follows the scoring rules in the supplied `water_risk_model.json` file.
1. Domain score
For each domain:
```text
domainScore = clamp(max(selected base effects) + sum(selected add effects), 1, 5)
```
The base score defaults to 1 when no selected option supplies a base effect.
2. Weighted domain score
```text
weightedScore = sum(domain weight × domain score)
```
3. Vulnerability multiplier
The selected vulnerability factors are multiplied together. The result is capped at the model's `multiplierCap` of 1.5.
Vulnerability factor	Multiplier
Pregnant	1.20
Collector under 18	1.15
Open wounds or current illness	1.10
A factor not selected contributes a multiplier of 1.00.
4. Overall score
```text
score = clamp(
  ((weightedScore - 1) / 4 × 100) × vulnerabilityMultiplier,
  0,
  100
)
```
The displayed score is rounded to the nearest whole number. Risk classification is based on the calculated score before display rounding.
5. Risk classifications
Classification	Score
Low	0–30
Moderate	Over 30–50
High	Over 50–75
Critical	Over 75–100
The boundaries are inclusive at 30, 50 and 75 respectively.
6. Priority recommendations
The calculator ranks domains using:
```text
priority = domain weight × (domain score - 1)
```
It considers domains with a score of at least 1.5 and displays up to the three highest-ranked domain actions. If no domain reaches the threshold, the application displays that no priority action meets the threshold.
Privacy and data handling
Answers are held in the browser page while the application is open.
The application does not save assessment history.
The application does not send assessment answers to a server.
Closing or refreshing the page clears the current assessment and restores the model defaults.
Printing is initiated by the user's browser.
If research procedures require retaining assessment records, a separate data collection and storage process will be needed. This prototype does not provide that functionality.
Offline use
All application code, styles and model data are contained in the HTML file. After downloading the file, an internet connection is not required to use the calculator.
Research use and limitations
This calculator implements the supplied Safe Water Collection Risk Model, version 1.0.0. It is a screening estimate for awareness and planning, not a medical diagnosis.
The calculator does not independently establish the scientific validity of the model or its thresholds. Before using results as research measurements or drawing conclusions from them, the research team should document the scoring method, review the assumptions with relevant subject-matter experts, and conduct appropriate pilot testing and validation.
The calculator's output should not be interpreted as a laboratory test of water quality, a clinical assessment, or a definitive prediction of an individual's health outcome.
Technical notes
Technology: HTML, CSS and vanilla JavaScript.
Runtime: modern web browser.
Storage: none.
Network access: not required.
Model source: supplied `water_risk_model.json`, embedded in the HTML.
Model version: 1.0.0.
Updating the scoring model
The model is embedded in the HTML inside the element with the ID `risk-model`:
```html
<script id="risk-model" type="application/json">
  <!-- Embedded model JSON -->
</script>
```
To update the model, replace the JSON content inside that element with the revised model JSON. Keep the model structure compatible with the application's code, including `meta`, `domains`, `inputs`, `vulnerability`, `multiplierCap`, `tiers` and `recommendations`.
After changing the model, test representative scenarios and verify the calculations independently before distributing the updated application.
Suggested validation checks
Before research deployment, test at least:
The default illustration scenario.
Each water source option.
The lowest and highest collection-time options.
Each carrying method.
Each treatment and storage option.
Dry and rainy/flood season.
Each vulnerability toggle individually.
All vulnerability toggles together, confirming the 1.5 multiplier cap.
Scores at and around the tier boundaries: 30, 50 and 75.
The priority-action ordering where two or more domains have equal contributions.
Compare selected test cases with independent manual calculations based on the JSON specification.
---
Model disclaimer: Screening estimate for awareness and planning. Not a medical diagnosis.
