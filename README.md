# Insurance Card App

A patient-facing SMART on FHIR app for HL7 Break the Code 2026 Fall. The patient signs in against the SMART Health IT R4 sandbox. The app displays a patient's insurance cards from health records and available data. It runs through GitHub Pages, reads synthetic patient data from the sandbox, and never changes records.

## Launch Instructions

First URL to open : https://brian-bogdanowicz.github.io/Insurance-Card-Project/
Sandbox : The app will send you to the SMART Health IT, FHIR R4 sandbox.
Launch Mode : Patient standalone (not EHR)
Settings to enter / values : None

## Steps

1. Open the app/URL
2. Select Sign In to Get Started, which moves to the sandbox's Patient Login page
3. Wait - patient list will fill
4. Select Mr. Abdul Koepp
5. Leave the password alone
6. Select Login
7. On Authorize App Launch, pick Approve. Then the browser routes back to the app.

## Successful Launch Display

The heading will show My Insurance Cards.
Below this, patient's name and date of birth.
Below this, two insurance cards: a blue medical card and green pharmacy card. Some values show "not listed" because the sandbox record for the patient does not include them.
There is a Sign Out button at page top.
Health Check at bottom of page.

## Requirement 1

Purpose = Patients have a backup to physical insurance cards, which get lost, damaged, etc. 

Intended User = Patients at appointments or pharmacies, for example.

Working/Functions = Sign in, view available cards, see unavailable details, and sign out.

Changes from starter app = The starter app was a basic patient record viewer in black and white. This app added viewing the Coverage resource with UI/UX features, primarily.

## Requirement 2

Patient Resource - requested through Patient/{id} - The app displays name and DOB at top of page and on the insurance cards

Coverage Resource - requested through Coverage?patient={id}&_include=Coverage:payor&_count=50 - The app displays the insurance cards 

ExplanationOfBenefit Resource - requested through ExplanationOfBenefit?patient={id}&_sort=created&_count=50 - The app pulls payor names from claims only when no Coverage is found

Relationships between resources are shown as a correct patient through {id} from client.patient.id with the access token from the sandbox during authorization process/workflow.
Also, Coverage is the main resource here, but EoB resource can supply a payer name.

## Requirement 3

Authorization Workflow --
1. FHIR.oauth2.authorize() in the launch code reads the SMART sandbox server's SMART config file to find its auth and token addresses established. Then it redirects the browser to the sandbox.
2. After we approve, the sandbox redirects to the index code with a short term code for auth and a state value.
3. In the index code, FHIR.oauth2.ready() finds the saved session, then trades the code for an access token. "PIXIE" links the code to the requesting browser.
4. The token shared includes the patient ID = app's patient context.
5. The library sends the access token with each FHIR data request and if reloading the page reuses the token.

Library = fhirclient 3.0.1 - this is at top of the launch/index codes

Settings = patient standalone launch type, SMART Health IT FHIR r4 server, redirects to my app index code on GitHub

Scopes = launching a specific patient, reading resources (patient, coverage, explanationofbenefit)

## Requirement 4

This app presents info clearly as separate medical cards based on available info with clearly labeled ID numbers, text labels, and coloring. Formatting overall is pleasing for improved UI/UX experience.
Missing data is never treated as proof that a patient has no insurance.
Missing data is also handled by several displays, such as "not listed" for empty data, "no medical insurance card on file for this sandbox patient" for no Coverage present, and more.
Data limitation is shown to patient as a message that this info presented is what the plan reported to the sandbox, isn't proof of coverage, and should be confirmed with the plan.

## Requirement 5

This app uses synthetic data/Synthea from the SMART health IT sandbox, which is a practice field, including fake patients.
Secret protection = no secrets/PWs/tokens in the repo, public client ID, access token is temporary, sign out requires a new auth as it clears the session.
Limitations = vision or dental plans will be labeled as Medical, is not a real time check, doesn't flag expired cards, cannot read more than 50 Coverage / claims records (if present)

## Requirement 6

Not applicable.

## Files

| File | Purpose |
| --- | --- |
| `index.html` | App home and OAuth redirect target. Shows insurance cards. |
| `launch.html` | Patient standalone launch. Calls `FHIR.oauth2.authorize()`. |
| `health.html` | Static hosting smoke check. |
| `.nojekyll` | Serves the files as-is on GitHub Pages. |
| `README.md` | Information and how to test. |
