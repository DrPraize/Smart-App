<p align="center"><img src="logo.svg" width="120" alt="PocketChart logo"></p>

# PocketChart

**Your health record, in your pocket.** A patient-facing SMART on FHIR app.

HL7 Break the Code, Fall 2026 credential project by Dr. George Komolafe ([@DrPraize](https://github.com/DrPraize)).

A patient signs in through the SMART Health IT R4 sandbox and sees a clear summary of their own record: key measurements, active and past medications, active and resolved problems, allergies, immunizations, and recent results. With one click the patient can turn that summary into an International Patient Summary (IPS), encrypt it, and share it as a SMART Health Link and QR code, so a clinic can read their history instead of handing them a clipboard.

- **App (start here):** https://drpraize.github.io/Smart-App/ (welcome page with a **Sign in with SMART** button)
- **Direct sign-in link:** https://drpraize.github.io/Smart-App/launch.html
- **Repository:** https://github.com/DrPraize/Smart-App
- **Starter app:** forked from [samoanGuy7/Smart-App](https://github.com/samoanGuy7/Smart-App)

All data is synthetic. No real patient information is used.

---

## Launch instructions

1. Open **https://drpraize.github.io/Smart-App/** in a desktop or mobile browser. The PocketChart welcome page appears; click **Sign in with SMART**. (Opening `launch.html` directly does the same.)
2. The browser goes to the **SMART Health IT sandbox Patient Login** (launch.smarthealthit.org). No settings need to be entered: the sandbox, launch mode, and patient context are configured in `launch.html`.
   - **Sandbox:** SMART Health IT R4 sandbox.
   - **Launch mode:** patient standalone launch.
3. Keep the default patient, **Mr. Bret Abdul Hayes**, or choose another sample patient from the dropdown. The password box is for demonstration only; leave it empty (the sandbox accepts any password).
4. Click **Login**.
5. On **Authorize App Launch**, review the requested permissions and click **Approve**.
6. The browser returns to `index.html` and shows "Loading your record from the SMART sandbox…", then the summary.

**A successful launch shows:** the patient's name and birth date at the top, an "About this summary" notice, a Key measurements card (height, blood pressure, HDL, LDL with dates), Medications and Problems split into active and past, Allergies, Immunizations, Other results, and a **Create health link** button.

**To test the sharing feature:** scroll to SMART Health Link, click **Create health link**, wait for the QR code, then scan it with a phone camera or open the link shown under it. The SMART Health Card Viewer opens and shows the International Patient Summary.

To start again, click **Sign out** at the bottom of the page; it returns to the welcome page.

| Page | Purpose |
| --- | --- |
| `launch.html` | Starts the SMART standalone launch (`FHIR.oauth2.authorize()`) |
| `index.html` | Welcome page when signed out, and the redirect target. Completes authorization (`FHIR.oauth2.ready()`), reads FHIR data, shows the summary, builds the IPS and SMART Health Link |
| `health.html` | Static hosting check only |
| `logo.svg` | PocketChart logo (also the browser tab icon) |
| `docs/social-preview.png` | Repository social preview image |
| `launch/launch.html` | Optional patient browser from the starter app; not used in the demo |
| `prompts/` | Course prompt used for the Week 9 changes |

---

## Requirement 1: Working app and clear purpose

**Intended user:** a patient (or a caregiver helping them) who wants to understand their own record and bring it to a new clinic.

**Problem:** patients repeat the same history on paper forms at every visit, and portal views often mix old and current information or hide gaps.

**What the user can do:** sign in with SMART, see what is current versus past at a glance, check their latest key measurements, and share the full summary securely by QR code.

**What I added or changed beyond the starter app:**

- **Key measurements card:** the latest height, blood pressure (systolic/diastolic from the panel components), HDL, and LDL, each with its date, found with one coded Observation search.
- **Active versus past:** Problems are split by `Condition.clinicalStatus` (active vs. resolved/inactive); Medications by `MedicationRequest.status` (active/on-hold vs. completed/stopped). Past items sit in a collapsible list with a count.
- **Complete data:** the starter read only the first 20 records of each type. The app now pages through results (up to 500 per type) and warns if more exist. For the default patient that means 43 conditions, 48 medication requests, and 175 observations instead of 20 each.
- **Named medications:** requests that only reference a Medication resource were shown as "Medication". The app now requests `_include=MedicationRequest:medication` and shows the real drug name.
- **Its own identity:** an app name, tagline, welcome page, and author credit instead of the starter's generic labels.
- **Readable presentation:** a patient card (name, sex, birth date, age), measurement tiles, section cards with counts, and rows that show each item once with its start, resolution, or result date. Dates are written out (July 16, 1963), SNOMED tags such as "(disorder)" are removed from problem names, units are shown the way patients read them (°C, kg/m²), and the layout works on a phone.
- **Honest missing-data handling** (see Requirement 4) and a loading state.

The IPS builder and SMART Health Link feature came with the starter. I kept them and updated the IPS to include the referenced Medication resources and the latest result for each test.

AI tools were used to help write the code; I reviewed, tested, and can explain every part.

---

## Requirement 2: FHIR data retrieval and use

**Sandbox:** SMART Health IT R4 sandbox. The FHIR base URL is built in `launch.html` as `https://launch.smarthealthit.org/v/r4/sim/<launch options>/fhir`, where the encoded launch options tell the sandbox to run a patient standalone launch.

**Requests** (all made in `index.html` with the authorized `client` from `FHIR.oauth2.ready()`, so every call carries the access token and uses the patient ID from the token response, never a hard-coded ID):

| Resource | Request | Used for |
| --- | --- | --- |
| Patient | `client.patient.read()` | Name, gender, birth date, age |
| Condition | `Condition?patient={id}&_count=100` (paged) | Active and resolved problems |
| MedicationRequest + Medication | `MedicationRequest?patient={id}&_count=100&_include=MedicationRequest:medication` | Active and past medications, with names resolved from the referenced Medication |
| AllergyIntolerance | `AllergyIntolerance?patient={id}&_count=100` | Allergies |
| Immunization | `Immunization?patient={id}&_count=100` | Immunizations |
| Observation | `Observation?patient={id}&_count=100` (paged) | Other results: latest value per test |
| Observation (coded) | `Observation?patient={id}&code=http://loinc.org|8302-2,…&_sort=-date` | Key measurements |

**LOINC codes for Key measurements:** height `8302-2`; blood pressure panel `85354-9` / `55284-4` with systolic `8480-6` and diastolic `8462-4` read from `component`; HDL `2085-9`; LDL `18262-6`, `13457-7`, or `2089-1`. For each, the newest Observation by `effectiveDateTime` (or `issued`) is shown with its `valueQuantity` value and unit.

**How the resources relate:** every Condition, MedicationRequest, AllergyIntolerance, Immunization, and Observation points to the Patient through `subject`/`patient`. A MedicationRequest names its drug either in `medicationCodeableConcept` or by reference to a Medication resource, which the app resolves from the `_include` results. The same resources are assembled into the IPS document Bundle for sharing.

Key functions: `loadSummary()`, `search()`, `loadMeasurements()`, `medicationName()`, `showSummary()`.

---

## Requirement 3: SMART workflow and settings

**Library:** [fhirclient.js 3.0.1](https://docs.smarthealthit.org/client-js/) (`FHIR.oauth2.authorize()` and `FHIR.oauth2.ready()`).

| Component | Value in this app | Explanation |
| --- | --- | --- |
| Launch type | Patient **standalone** launch | The app starts on its own at `launch.html` (not from inside an EHR). Server information comes from the `iss` set in `launch.html`; patient context is chosen by the patient at the sandbox login and returned with the token. |
| FHIR server base URL (`iss`) | `https://launch.smarthealthit.org/v/r4/sim/…/fhir` | fhirclient reads the server's SMART configuration from `{iss}/.well-known/smart-configuration` to find the authorization and token endpoints. |
| Client ID | `my_web_app` | Identifies this app to the authorization server. It is a public identifier, not a secret. This is a public browser app, so there is **no client secret**; the access token is a separate, short-lived credential issued after sign-in. |
| Scopes | `launch/patient openid fhirUser patient/Patient.read patient/AllergyIntolerance.read patient/Condition.read patient/MedicationRequest.read patient/Immunization.read patient/Observation.read` | `launch/patient`: ask for a patient to be put in context. `openid fhirUser`: identity of the signed-in user. `patient/X.read`: read-only access to each resource type, limited to the patient in context. The server may grant fewer scopes than requested; the granted list is returned in the token response. |
| Redirect URI | `index.html`, resolved to `https://drpraize.github.io/Smart-App/index.html` | Where the browser returns with the authorization code. It must match the redirect registered for the client so that codes are only delivered to this app. |
| Starting authorization | `FHIR.oauth2.authorize({ clientId, scope, redirectUri, iss })` in `launch.html` | Discovers the endpoints, creates the `state` value and PKCE code challenge (S256), and redirects the browser to the sandbox authorization page. |
| Completing authorization | `FHIR.oauth2.ready()` in `index.html` | Reads the `code` and `state` from the return URL, checks the state, exchanges the code plus PKCE verifier at the token endpoint for an **access token** and the patient ID, and returns a `client` that sends `Authorization: Bearer <token>` on every FHIR request. |

**End to end:** `launch.html` → redirect to the sandbox authorize endpoint → patient logs in and approves → redirect back to `index.html?code=…&state=…` → `ready()` exchanges the code for the access token (authorization-code flow with PKCE) → the app calls the FHIR API for that patient.

---

## Requirement 4: Accurate and understandable information

- **Plain-language layout:** identity first, then key measurements, then current items, with past items collapsed and counted.
- **Missing data is never turned into "none":**
  - If a request fails, the section says *"Could not load this section from the sandbox. Missing here does not mean none."*
  - If the patient has no allergy records, the app says *"No allergy records were returned. This does not mean the patient has no allergies; confirm with the patient."* It never says "no known allergies".
  - A measurement with no result shows *"Not recorded"* and *"No result in this record"*; a failed measurement search shows *"Unavailable"*.
  - Results with no single value say so (for example, panels are marked "see details in the shared summary").
  - Medication requests with no name are counted ("N more with no name recorded") rather than hidden.
- **Shared-sandbox safeguard:** for measurements and results, the app prefers observations the source system categorized (for example `vital-signs` or `laboratory`). Uncategorized entries, such as test values other sandbox users add, are shown only if nothing categorized exists for that test.
- **Status fields respected:** records marked `refuted` or `entered-in-error`, cancelled observations and immunizations marked `not-done` are left out of the summary and the shared IPS. A diagnosis recorded as provisional, or an allergy recorded as unconfirmed, is labelled **(not yet confirmed)**.
- **Old results are marked:** a measurement or result more than a year old shows **over 1 year old** next to its date, so the patient does not read it as current.
- **Incomplete lists are flagged:** if more than 500 records of a type exist, the list shows a warning that it may be incomplete.
- **About this summary notice** on every load: synthetic data, only what the sandbox returned, missing does not mean it does not apply, not for treatment decisions.
- **Data limitations:** the app shows what the record says. For example, Synthea data marks some one-time hospital medications as "active", and the app reports that status as recorded.

---

## Requirement 5: Responsible development

- **Synthetic data:** the app only connects to the SMART Health IT sandbox, whose patients are Synthea-generated. The demo uses sample patient Bret Abdul Hayes.
- **Secrets:** there are no secrets in this repository. The client ID is public and the app needs no client secret. Access tokens are issued at runtime, held by fhirclient in the browser's `sessionStorage`, never written to code, logs, or the README, and cleared on **Sign out**. The SMART Health Link key is generated in the browser for each link and travels only inside the link.
- **Limitations:**
  - Works only with the SMART Health IT R4 sandbox configuration in `launch.html`; it has not been tested against a production EHR.
  - The public sandbox is shared, so other testers can add records; values can change between sessions.
  - Reads up to 500 records per resource type.
  - Read-only: the patient cannot correct or add data.
  - The sharing feature uses public demo services (api.vaxx.link for hosting and viewer.tcpdev.org for viewing). A real deployment would host links on its own server and set expiry and access controls.
  - Not a medical device; the summary is for review and sharing, not diagnosis.

---

## Requirement 6: "Kill the Clipboard" feature

**What it shares:** an International Patient Summary FHIR document Bundle containing a Composition plus the patient's Patient, Condition, AllergyIntolerance, MedicationRequest, Medication, Immunization, and the latest Observation for each test.

**How it works** (button **Create health link**, function `createHealthLink()`):

1. **Retrieve:** the FHIR reads above, made with the SMART access token.
2. **Assemble:** `ipsBundle()` builds the IPS document Bundle with Problems, Allergies, Medications, Immunizations, and Results sections.
3. **Encrypt:** in the browser, the jose library encrypts the Bundle as a JWE (`alg: dir`, `enc: A256GCM`) with a new random 32-byte key.
4. **Upload:** the app creates a link record at `api.vaxx.link/api/shl` and uploads only the encrypted file using the returned management token.
5. **Share:** the app builds the SMART Health Link payload (`url`, `key`, `label`), encodes it as `shlink:/…`, and shows a QR code for the viewer URL.

**What the recipient sees:** scanning the QR code (or opening the link) loads the SMART Health Card Viewer, which downloads the encrypted file, decrypts it with the key from the link, and displays the International Patient Summary.

**How it reduces repeated data entry:** the patient shows one QR code at check-in instead of writing out problems, medications, allergies, and immunizations by hand; the clinic receives structured FHIR data rather than a paper form.

**What works now:** end-to-end creation and viewing of the link with sandbox data.

**Planned improvements:** link expiry and passcode, letting the patient choose which sections to share, hosting on a dedicated server, and returning visit records to the patient in the same format.

---

## How AI was used

AI assistants helped draft code and wording. I set the requirements as a physician (what a patient needs to see first, how missing data must read), reviewed every change, and tested each build against the SMART Health IT sandbox before publishing. I can explain each part of the code.

---

## Future improvements

These are plans, not features of the current app: link expiry and a passcode for health links, choosing which sections to share, hosting links on a dedicated server instead of the public demo service, and letting the patient flag a medication they no longer take.

---

## Second credential app

My other Fall 2026 app is **ChartBrief**, a clinician-facing pre-rounding and handoff brief: [app](https://drpraize.github.io/ChartBrief/) · [repository](https://github.com/DrPraize/ChartBrief).

---

## Responsible use

This project is for education. It does not handle real patient data and must not be used for clinical decisions.
