# Class examples — Campus Tech Day

All eight pages use a single familiar setting: a college technology event. They are small enough to explain, but meaningful enough to reuse the ideas in a real site. Start with [the browser index](index.html). Open it using VS Code Live Server, or directly in Chrome. Everything works offline. No installation beyond a browser is required.

| File | Learn | You should see | Try changing |
|---|---|---|---|
| [01](01-html-structure.html) | HTML document, header/main/section/footer, heading hierarchy, strong, lists | Event details, bulleted equipment and numbered steps | Add an eligibility section with a heading and paragraph |
| [02](02-links-images.html) | `href`, relative links, fragment, `src`, `alt` | Image, working page links, jump to workshop | Add a link to the schedule; remove the image temporarily and observe alt text |
| [03](03-tables.html) | `table`, caption, `thead`, `tbody`, `th`, `td` | Three sessions in rows, four columns | Add a fourth session, maintaining the column order |
| [04](04-forms.html) | `form`, label/input pairing, text/email, select, radio, textarea, checkbox, required | A real registration form, browser-native required and email checks | Add a preferred lab slot select; test empty and invalid email inputs using fictional data |
| [05](05-css-basics.html) | External CSS, element/class/ID selectors, font, color, border, padding, margin | Two notices with the deadline highlighted | Increase padding, then change margin; observe the difference |
| [06](06-flexbox.html) | Flexbox, direction, alignment, gap and wrapping | Header and navigation side by side; teams wrap | Narrow the browser; change justify-content and compare |
| [07](07-grid-responsive.html) | Grid, fractions, gaps, media queries | Six workshop cards: 3 columns desktop, 2 tablet, 1 phone | Change the desktop layout to two columns and restore it |
| [08](08-bootstrap.html) | Container, row, columns, cards, buttons, form-control | Three workshop cards, stacked on mobile | Add a fourth card and inspect wrapping |

## Foundations in plain language
- HTML describes the meaning and structure of the page. An element is a tag plus its content, and an attribute adds information to a tag. Most elements have opening and closing tags; an input or image does not need a closing tag.
- CSS controls presentation. A selector chooses elements, a property names what changes, a value specifies how. The box model is content, padding (inside the border), border and margin (outside the border).
- Flexbox arranges items mainly along one axis. Grid arranges items in rows and columns. A media query applies CSS only when its condition matches.
- Bootstrap is a CSS library. `container` constrains width, `row` groups columns, `col-md-4` occupies four of twelve grid columns at medium widths and above. `card`, `btn` and `form-control` apply predefined styles. The included `vendor` stylesheet is library code; do not study or edit it.
- A label's `for` must match its input's `id`. `name` identifies a field when submitted. `required` and `type=email` provide browser-native checks, not JavaScript or server security. The forms in this week are previews only; use fictional values. No record is stored. Example 02 and 03 contain tiny CSS presentation rules, explained fully in Example 05.

## What to demonstrate in class
Focus on 01, 04, 05, 07 and 08 (show selected sections, not every line). Use the remaining pages as quick references and self-study. Do not ask students to type all eight during the teaching hour. The capstone is the main construction activity.
