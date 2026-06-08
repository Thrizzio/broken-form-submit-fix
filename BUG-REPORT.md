# BUG REPORT - TrackFlow Bug Report Form

## Project

TrackFlow - Bug Report Form

## File Modified

`src/App.jsx`

---

## Bug #1 - Form submits with empty required fields

### Symptom

Users can submit the form without entering a title, severity, component, description, or step count.

### Root Cause

The `validate()` function always returns `true` and performs no validation checks.

Additionally, `handleSubmit()` calls `validate()` but ignores its return value, allowing the API request to continue regardless of form validity.

### Fix

* Implemented a real `validate()` function.
* Added validation rules for all required fields.
* Created an `errors` object containing field-specific messages.
* Prevented submission when validation errors exist.

---

## Bug #2 - Multiple submissions during API request

### Symptom

Users can click the Submit button multiple times while the API request is in progress, causing duplicate bug reports.

### Root Cause

The `loading` state existed but was never used.

* `setLoading(true)` was never called.
* Submit button was never disabled.
* No loading text was shown.

### Fix

* Added `setLoading(true)` before the API call.
* Added `setLoading(false)` inside `finally`.
* Disabled the submit button while loading.
* Changed button text to "Submitting..." during request execution.

---

## Bug #3 - Form not cleared after successful submission

### Symptom

After successfully filing a bug report, all previously entered values remain in the form.

### Root Cause

The success path updates the submitted list and success banner but never resets the form state.

### Fix

* Created an empty form object.
* Reset form state after successful submission.
* Cleared validation errors after success.

---

## Bug #4 - Server errors silently disappear

### Symptom

When the API rejects a request (for example, titles containing "login"), no error is shown to the user.

### Root Cause

The `catch` block catches errors but performs no action.

This completely hides server-side failures.

### Fix

* Display server errors using `serverError`.
* Route field-specific errors to `errors`.
* Route general errors to the error banner.

---

## Bug #5 - Validation messages never appear

### Symptom

Even when validation fails, users do not see which field caused the issue.

### Root Cause

The `errors` state existed but was never rendered in the UI.

Error messages were neither displayed nor connected to input styling.

### Fix

* Added conditional rendering for all field errors.
* Displayed field-specific messages below inputs.
* Added error styling support.
* Cleared field errors automatically when users begin correcting input.

---

## Bug #6 - Invalid step count accepted

### Symptom

The form accepts empty values, zero, and negative values for the number of steps.

### Root Cause

No validation rule existed for `stepsCount`.

### Fix

* Added validation requiring a positive integer.
* Rejected empty values.
* Rejected zero.
* Rejected negative numbers.

---

## Verification Checklist

### Validation

* [x] Empty form submission blocked
* [x] Title validation message displayed
* [x] Severity validation message displayed
* [x] Component validation message displayed
* [x] Description validation message displayed
* [x] Step count validation message displayed

### Loading State

* [x] Submit button disables during request
* [x] Loading text displayed

### Success Flow

* [x] Success banner displayed
* [x] Form resets after successful submission

### Error Handling

* [x] Server errors displayed
* [x] Field-specific errors displayed

### Step Count Validation

* [x] Empty values rejected
* [x] Zero rejected
* [x] Negative values rejected

---

## Final Result

All six reported production issues have been resolved while preserving the existing UI and application structure.
