# Individual practice — 30 minutes total

These are independent exercises, not part of your capstone or a new app. Work in `wad-labs-<rollno>/week-01/exercises`. Use the examples as references; type your own work before opening the answers.

## Exercise 1 — Library membership form (15 minutes)
A college library needs a small membership request page. Design it with Bootstrap's container, form controls and buttons. Add a heading and short explanation. Include name, roll number, college email, department dropdown, regular/reference radio choices, a checkbox agreeing to the rules, submit and reset. Pair every input with a visible label. Make name and roll number sit side by side on desktop and stack on mobile using `row` and `col-md-6`. Required fields should use HTML `required`; email should use `type=email`.

**Check:** Open at desktop and phone widths. Click submit with empty fields, then with `student@` and then with fictional valid details. The browser should stop the first two; valid submission simply reloads the page with a query string. Reset clears the form. No database, JavaScript or real personal data. [Reference answer](answers/exercise-01.html).

## Exercise 2 — Sports fixtures page (15 minutes)
The sports committee needs a responsive fixtures page. Create a header with event name and links to Fixtures and Rules sections. Use Flexbox to place the heading and navigation in a row that wraps on mobile. Build three fixture cards with sport, competing teams, time and venue. Use CSS Grid with three columns on desktop and one column at 650px or below. Use consistent padding, borders and spacing. Add a short list of rules.

**Check:** All three cards appear in one row at 1200px and stack at 390px; navigation links jump to the right section; no horizontal scrolling. [Reference answer](answers/exercise-02.html).

## Save your work
- `exercise-01.html`, `exercise-02.html` and any CSS you create. If using the bundled Bootstrap stylesheet in your own repo, copy it and its license from `1-examples/vendor` into your exercises folder and use a local relative link.
- Take screenshots of each page at desktop and mobile widths. In your lab record explain one HTML element, one CSS rule and one problem you solved. Add your own capstone contribution and commit reference later.
- Answers are reference implementations, not submission files. Your code can be different if it meets the checks.
