# SMART Patient App

This patient-facing app lets a signed-in SMART Health IT R4 sandbox patient review recent height, blood pressure, HDL, and LDL, or see the latest measurements taken during a selected shift. It is a static GitHub Pages app with no build step.

## Use the shift summary

[Open the app](https://ziweiliuweiwei.github.io/Smart-App_FHIR_ZL/) · [Start sandbox sign-in](https://ziweiliuweiwei.github.io/Smart-App_FHIR_ZL/launch.html)

The launch checklist and request table follow the documentation approach in the [HIE Search Tool reference](https://github.com/JesusLopezCalvo/FHIR_Test). This app focuses on a single signed-in patient and a shift window.

1. Open the GitHub Pages app and choose **Sign in**. Use a synthetic patient in the SMART sandbox.
2. Review the identity and recent results. Choose a shift start and end in your device’s time zone, then select **Show shift summary**.
3. Try a window around a recorded result and an empty window. For historical sandbox data, choose **12 hours ending near latest result** to find a window based on the latest timed measurement. Choose **Show recent results** to return to the unfiltered view.

The shift includes its start and excludes its end. It uses `effectiveDateTime` with an explicit time zone. Date-only records and release times do not establish when a measurement happened and are excluded from the shift view. **Not recorded** means a usable value was unavailable in the selected view. A failed search is shown separately. The app covers four measurements, so it cannot replace a clinical handoff or the full chart.

## FHIR requests

| Resource | Read request | Where to look |
| --- | --- | --- |
| Patient | `Patient/{authorized patient ID}` | `start()` and `showPatient()` in `index.html` |
| Observation | `Observation?patient={authorized patient ID}&code={comma-separated LOINC codes}` | `loadResults()` and `showResults()` in `index.html` |

## SMART configuration

- **Standalone launch and issuer.** `launch.html` builds the SMART Health IT R4 simulator FHIR base URL. The library discovers authorization endpoints using the server’s SMART configuration. The sandbox picks a patient and supplies the patient context.
- **Public client and redirect.** `my_web_app` is the sandbox client identifier. It is public and does not grant access on its own. The redirect is the deployed `index.html` URL, which must match the client configuration. `FHIR.oauth2.authorize()` starts the redirect and `FHIR.oauth2.ready()` handles the return. The SDK exchanges the authorization code for an access token when needed and attaches that token to authorized FHIR requests.
- **Scopes.** `launch/patient` requests patient context. `openid` and `fhirUser` request identity information. `patient/Patient.read` and `patient/Observation.read` support the identity and measurements. The inherited AllergyIntolerance, Condition, MedicationRequest, and Immunization read scopes remain in the launch configuration, although the app makes no requests for them. The server can grant fewer permissions than requested.
- **Requests and display.** `index.html` calls `client.patient.read()` and runs the Observation search using `client.patient.id` and the six LOINC codes. The app reads all result pages, uses `valueQuantity` and blood pressure components, and uses the shift window to select the latest matching measurements.
