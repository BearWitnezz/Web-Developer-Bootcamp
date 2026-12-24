# Section 5 Roadmap: Race Registration Form

Follow the stages in order. Finish and test one stage before you start the next, and only build what that stage asks for.

This project builds a complete marathon registration form (`marathonForm.html`) using pure HTML—no CSS yet. It combines text inputs, connected radio buttons, email and password inputs, a dropdown menu, proper `<label>` accessibility connections, and built-in browser form validations.

The files in `section-5/` (`heaviest_birds.html`, `forms.html`, `marathonForm.html`) are in this folder.

## The big picture

```mermaid
flowchart TD
    begin([Open marathonForm.html]) --> names["Enter First Name and Last Name (required text inputs)"]
    names --> race["Select one Race option (connected radio buttons sharing name='race')"]
    race --> creds["Enter Email (type='email') and Password (type='password'), both required"]
    creds --> age["Choose Age Group from select dropdown"]
    age --> submit["Click Register! button inside form"]
    submit --> valid{"All required fields filled and email has @ pattern?"}
    valid -->|no| warn["Browser blocks submit and shows validation message"]
    warn --> names
    valid -->|yes| send["Browser submits form data as name=value pairs in URL query string"]
    send --> finish([Done])
```

**One stage at a time:** write a stage, save, refresh your browser, and test it before moving on. If something breaks, it is almost always in the stage you just wrote.

## Stage 1: Page Skeleton & Form Wrapper

Create `marathonForm.html` with the standard HTML boilerplate (`<!doctype html>`, `<html lang="en">`, `<head>`, `<body>`), set `<title>` to `Race Registration`, and put an `<h1>Race Registration</h1>` and a `<form>` element inside `<body>`. Leave `action` blank for now since there is no server yet.

Make sure `<h1>` and `<form>` live inside `<body>...</body>`, not outside it.

Test it: Open the file in your browser. Does "Race Registration" show up as a big heading with the matching tab title?

## Stage 2: First & Last Name Inputs

Inside `<form>`, add a `<div>` containing two `type="text"` inputs—one for First Name and one for Last Name—each paired with a `<label>` whose `for` matches the input's `id`. Give each input a `name` attribute (like `firstname` and `lastname`) and add `required`.

Test it: Click the "First Name" and "Last Name" labels in the browser. Does clicking each label focus the matching text box?

## Stage 3: Race Selection Radio Buttons

Add a `<p>Select a Race:</p>` prompt—closing `</p>` right after the text so it does not wrap the `<div>` elements below it. Then add three `<div>` blocks, each with one `type="radio"` input and its matching `<label>` for `Fun Run 5k`, `Half Marathon`, and `Full Marathon`.

Give all three radio inputs the exact same `name="race"` so only one can be selected at a time, give each a unique `id` (matching its label's `for`), and give each an explicit `value` (like `funrun`, `half`, `full`) so the browser sends the chosen race instead of `on`.

Test it: Click each radio label. Can you only pick one at a time?

## Stage 4: Email & Password Inputs

Add another `<div>` with labeled Email and Password inputs. Use `type="email"` for Email (so built-in email pattern validation kicks in) and `type="password"` for Password (so characters are masked). Give both matching `for`/`id` pairs, `name` attributes, and `required`.

Test it: Type into the password box—are the characters hidden as dots? Click each label—does it focus the right box?

## Stage 5: Age Group Dropdown

Add a `<div>` with a `<label>` connected to a `<select>` element (matching `for` and `id`, plus a `name` attribute). Inside `<select>`, add `<option>` elements for a few age groups (such as `Under 18`, `18-29`, `29+`), giving each `<option>` its own `value` attribute.

Test it: Open the dropdown in the browser. Do all your age-group choices show up cleanly?

## Stage 6: Register Button & Test

Add `<button>Register!</button>` inside `<form>` (a `<button>` inside a `<form>` submits by default).

Test it:
1. Click Register! with blank fields—does the browser block submission on the `required` fields?
2. Enter an email without an `@`—does the browser complain about the email pattern?
3. Fill everything out, pick a race, and submit—check the URL query string to confirm it sends your real `value` (like `race=half`), not `race=on`.

## Concepts used

- HTML boilerplate and keeping all visible elements inside `<body>`
- `<form>` wrapper and default `<button>` submission behavior
- `<label for="...">` paired with matching `id="..."` for click focus and accessibility
- Input `name` attributes for query-string key/value pairs on submit
- Grouping inputs with `<div>` and closing `<p>` before block elements
- Radio button groups sharing one `name` with unique `id` and explicit `value` attributes
- Built-in input types: `text`, `radio`, `email`, and `password`
- Dropdown menus with `<select>` and `<option value="...">`
- Built-in browser form validations: `required` and `type="email"` pattern checking
- HTML tables (`<table>`, `<thead>`, `<tbody>`, `<tr>`, `<th>`, `<td>`, `colspan`, `rowspan`) in `heaviest_birds.html`
