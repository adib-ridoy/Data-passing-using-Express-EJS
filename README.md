# EJS Form Data Demo

An Express + EJS example that takes a first and last name from a form, computes the total letter count, and renders the result on the same page.

## What it does
- Renders a form for `fName` and `lName` on GET `/`.
- On POST `/submit`, parses the form, counts total characters, and re-renders the page with the result.
- Shows a prompt when no data is submitted; shows the computed count once data is posted.

## Tech stack
- Node.js + Express (ES modules)
- EJS templates
- `body-parser` for URL-encoded form parsing

## Setup
1. Install dependencies
   ```bash
   npm install
   ```
2. Run the server
   ```bash
   node index.js   # or nodemon index.js
   ```
3. Open http://localhost:3000

## How it works
- Middleware: `body-parser.urlencoded({ extended: true })` parses POST bodies.
- `GET /`: renders `views/index.ejs` without `nameLength`, so the page prompts for input.
- `POST /submit`: reads `fName` and `lName`, sums their lengths, and renders `index.ejs` with `nameLength`.
- The EJS template uses a conditional to either show the prompt or the calculated message.

## Routes
- `GET /` – show the form.
- `POST /submit` – process form input and display letter count.

## Files
- `index.js` – Express server, routes, and data passing to EJS.
- `views/index.ejs` – template with conditional rendering for the result vs prompt.

## Notes
- Default port is `3000`; adjust the `port` constant in `index.js` if needed.
- Inputs are simple text fields; length is a direct character count with no trimming/validation beyond what the browser provides.
