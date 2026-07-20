# TrackFlow Bug Report Form — Bug Analysis Report

This document outlines the six critical bugs identified in the TrackFlow Inc. Bug Report Form prior to remediation, along with their symptoms, observed behavior, and root cause analysis.

---

## Bug Summary Table

| Bug # | Name | Category | Primary Symptom |
| :--- | :--- | :--- | :--- |
| **Bug 1** | Empty Submission Allowed | Validation | Form submits successfully with all required fields left empty. |
| **Bug 2** | Double Submission & Active Button | State Lifecycle | Submit button remains active during pending API requests, allowing multiple submissions. |
| **Bug 3** | Form Not Cleared On Success | UX / State Reset | Form inputs retain stale data after receiving successful submission response. |
| **Bug 4** | Silent Server Errors | Error Handling | Server error rejections (e.g. 409 Conflict) vanish silently without feedback. |
| **Bug 5** | Missing Field-Level Error Messages | UI / Validation | Invalid fields do not display error text or red highlight borders in JSX. |
| **Bug 6** | Invalid Steps Count Accepted | Validation Rules | "No. of Steps" accepts 0, negative integers (-5), and non-numeric inputs. |

---

## Detailed Bug Reports & Root Cause Analysis

### Bug #1: Empty Submission
- **Observed Behavior:** Clicking the "Submit Bug Report" button when all fields (Title, Severity, Component, Description, Steps Count) are blank immediately succeeds and adds an empty bug entry to the "Filed This Session" list.
- **Root Cause:**
  1. The `validate()` function unconditionally returns `true` without executing any field check logic.
  2. Inside `handleSubmit()`, `validate()` is called without capturing or evaluating its return value (e.g., `validate()`), allowing submission logic to execute regardless of form completeness.

---

### Bug #2: Double Submission & Missing Loading State
- **Observed Behavior:** Clicking the submit button triggers an immediate submission, but the button stays fully interactive during the 1.8-second mock API latency period. Rapidly clicking the button fires multiple parallel network requests and logs duplicate bug entries.
- **Root Cause:**
  1. `setLoading(true)` is omitted prior to awaiting `submitBugReport(form)`.
  2. `setLoading(false)` is absent from the submission completion path (`finally` block).
  3. The submit `<button>` element in JSX does not include a `disabled={loading}` attribute or dynamic loading indicators (e.g., "Submitting…").

---

### Bug #3: Form Not Cleared After Successful Submission
- **Observed Behavior:** Upon receiving a successful response from the server, the green success notification banner (`✓ Bug BUG-XXXX filed successfully!`) appears, but all input fields retain their previously entered text.
- **Root Cause:**
  - `handleSubmit()` does not call `setForm(EMPTY_FORM)` or reset the form state object upon resolution of `submitBugReport(form)`.

---

### Bug #4: Silent Server Errors
- **Observed Behavior:** Submitting a bug report with "login" in the title causes `submitBugReport()` to reject with a 409 Conflict status. However, no error banner appears, no field message is shown, and the user receives no feedback indicating failure.
- **Root Cause:**
  - The `catch (err)` block inside `handleSubmit()` is completely empty (`catch (err) {}`), swallowing all promise rejections silently. An empty catch block is particularly dangerous because it suppresses runtime failures and server errors without logging or notifying the user, leaving the UI in a permanently frozen or misleading state.

---

### Bug #5: Missing Field-Level Error Messages & Visual Indicators
- **Observed Behavior:** Even if validation errors were to be populated into the `errors` state object, invalid input fields display no error messages or visual styling (such as red borders).
- **Root Cause:**
  1. The JSX structure does not render error text elements (e.g. `{errors.title && <span ...>{errors.title}</span>}`).
  2. Input elements do not conditionally apply red border styles based on `errors[fieldName]`.
  3. `handleChange()` does not clear a field's error when the user starts typing to correct an invalid field value.

---

### Bug #6: Invalid Steps Count Accepted
- **Observed Behavior:** Entering 0, negative values (e.g., -5), or non-numeric characters into the "No. of Steps" input field passes submission without error.
- **Root Cause:**
  - `validate()` contains no logic or boundary checks for `stepsCount` to ensure it is a numeric value strictly greater than 0 (`stepsCount > 0`).

// Done by Harshit Mohanta