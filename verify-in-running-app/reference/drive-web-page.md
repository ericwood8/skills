# Drive a web page in the built-in browser

Read this when: you click through a React, Angular or Blazor page with the browser pane, or a form check needs the browser.

- Override dialogs first (they reset on every navigation): `window.__alerts=[]; window.alert = m => window.__alerts.push(String(m)); window.confirm = () => true;`, and read `__alerts` after each action; that is how error paths (400 bad value, 400 in use) are seen.
- **Angular `ngModel`:** set `el.value = v; el.dispatchEvent(new Event('input',{bubbles:true})); el.dispatchEvent(new Event('change',{bubbles:true}))`; click with `.click()`; `await` about 1 s after each server call.
- **React controlled input:** use the native setter of the element's own prototype (`HTMLInputElement`, `HTMLTextAreaElement` or `HTMLSelectElement`; the wrong one throws "Illegal invocation"): `Object.getOwnPropertyDescriptor(HTMLInputElement.prototype,'value').set.call(el, v)`, then dispatch `input` / `change`. A text field generated as a `<textarea>` looks like an input.
- **After every write, query the database** (`sqlcmd`, `psql`) to confirm the row changed; the grid can lie (updated client-side) and an un-subscribed HTTP call changes nothing. A cleared date must be `NULL`, not an empty string.
- Screenshots time out when the window is behind others; prefer `innerText`, `get_page_text`, `getBoundingClientRect()`, `getComputedStyle`, `querySelectorAll`, `fetch`. A hidden or minimized pane cannot take clicks: drive with `javascript_tool`.
- **Set the viewport first** (`resize_window` 1280x900) and reset it with the `desktop` preset; a collapsed pane makes every element measure width 0. A closed `<dialog>` or hidden tab also measures zeros: find `dialog[open]` and check ancestors for `hidden`.
- A script that sets `location.href` is cut off: use the navigate tool, then a second script. The console buffer keeps errors from earlier loads: reload before concluding an error is current. Editing an HTML file can move the pane to the local file: navigate back to the app URL, and do the browser step after the edits. The token survives `navigate` within the app; log in through the form once.
- Use test values the server's own validation accepts; a rejected value proves the error path only, so follow it with a valid one.

## Form validation in the browser

- **`form.querySelector(':invalid')` returns the `<fieldset>` around an invalid input** (a fieldset matches `:invalid` too); read `form.checkValidity()` and the input itself (`querySelectorAll('input:invalid')`) when the check names the field.
- **Test the add path with every required field of the parent**, not only the child: a blank required field elsewhere refuses the Submit, which looks like a failed save until `checkValidity()` says so.

## A Save that sends nothing (WebKit, or a browser you only have in CI)

- **WebKit on Linux keeps a stale `:invalid` mark on a cleared date box:** `validity.valid` is true, no flag is set, the message is empty, yet `matches(':invalid')` is true and the form silently does not submit. `setCustomValidity('')` removes the mark. Pages with `noValidate` (and Angular `ngSubmit` forms) never see it; a Blazor `EditForm` does. Playwright's Windows WebKit has no date box at all, so it cannot reproduce this.
- **When a browser fails only in CI,** make the failing check report the evidence in its one message: `validity` (the flags and `valid`), `matches(':invalid')`, `outerHTML` of invalid fields, the requests sent and console errors. Add an experiment that tries the suspected fix and reports the outcome, without letting the check pass. Remove both once the cause is fixed.
- A CI job with `continue-on-error` can fail while the run shows as passed: open the job.

## Blazor in the browser pane

- **Blazor in the browser pane:** set a value with the native setter and dispatch `input` and `change` (an `InputSelect` and `InputNumber` bind on `change`), click with `.click()`, wait about a second, then read the rows back from the SQLite file with Python.

## Uno (browser head) in the accessibility tree

Playwright drives the Uno WebAssembly head through its accessibility ("semantics") tree, not the DOM of the controls. With Uno.Sdk 7 and net11.0-browserwasm:

- Dialog tabs are `role="option"`, not `tab`, and are 0 x 0 pixels: wait for them with `state="attached"`, not visible.
- A grid row is one `role="option"` labelled by the row object's `ToString()`; its cells and Edit, Clone and Delete buttons are not exposed. Give the row class a `ToString()` that joins the shown cells (the generated list and child-grid rows do) and reach a row's buttons by focusing the row and pressing Tab.
- A deleted row's element lingers after the grid is empty: prove a delete with the paging bar's "Nothing found.", not with the row's absence.
- `main` tags are `[role="main"]` here.
- When a CI walk fails but the local one passes, run the same command as the workflow (`Test-FrontEndPages.py --stack uno --build-cli`, and again with `--schema owner_scoped`) from a clean checkout state; the owner-scoped schema has no tenant table.

- **A walk that passes locally and fails only in CI is a fixed pause that is too short.** After a Save the API call, the dialog closing and the grid being read again take longer on a shared runner. Poll for what the step produces (the row in the API, the dialog gone, the row in the grid) with an `until(condition, seconds)` helper instead of `wait_for_timeout`, and give a focus on a grid row 30 s, not Playwright's 5 s. The Angular and Uno walks of `Test-FrontEndPages.py` are fixed this way.
- **The browser pane's `form_input` sets React-controlled boxes and selects reliably by `ref`.** Setting `value` through the native setter in `javascript_tool` threw "Illegal invocation" on some elements; use `form_input` (several in one `browser_batch`) and keep `javascript_tool` for reading the DOM.
- **A React reload on focus does not run from `element.focus()`** in a pane that is hidden or already focused: dispatch `new FocusEvent("focusin", {bubbles: true})` on the control, then read its options again, before calling the reload broken.
