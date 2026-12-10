# Student Management & Registration Website

CampusConnect is a responsive, three-page student portal made with semantic HTML5 and plain CSS3. It is a beginner-friendly HTML Basics assignment project. It uses no JavaScript, frontend framework, paid API, or database.

## Project structure

```text
student-management/
├── index.html
├── students.html
├── register.html
├── style.css
├── README.md
└── images/
    └── education.jpg
```

## Run it on Windows

1. Download or clone this repository.
2. Extract the project folder if it was downloaded as a ZIP.
3. Open `student-management` in File Explorer.
4. Double-click `index.html` to open the homepage in a browser.
5. Use the Home, Students, and Register links to move between pages.

You can also open the folder in Visual Studio Code and use its Live Server extension. The site does not need a build step or an internet connection. The bundled campus photograph is `images/education.jpg`; to replace it, save a replacement image with that exact name in the `images` folder, or update the image path in `index.html`.

The photograph was selected from Unsplash image search. Replace it with an image you have permission to use if you redistribute the project.

## Pages and assignment questions

1. **Homepage and HTML elements — `index.html`:** Includes one main `h1`, section headings, introductory paragraphs, an image with descriptive `alt` text, links, and semantic sections. It demonstrates document metadata and attributes such as `lang`, `class`, `href`, `src`, and `alt`.
2. **Student information table — `students.html`:** Shows eight fictional student records in a bordered, responsive table. The markup uses `table`, `caption`, `thead`, `tbody`, `tr`, `th`, and `td`, with column headers scoped for screen readers.
3. **Registration form — `register.html`:** Demonstrates text, email, telephone, password, radio, date, select, checkbox, and textarea controls. Each control has a label and `name`; the multiple skills checkboxes share the `skills[]` name. Required fields and built-in constraints such as `required`, `minlength`, `maxlength`, and `pattern` use native browser validation. Submit and reset buttons are included. This static learning form does not save or send data to a database.
4. **Navigation and presentation — all pages and `style.css`:** Every page links to all three pages. One shared stylesheet supplies consistent typography, color, spacing, table and form styles, focus states, and responsive layouts for narrow and wide screens.

## HTML tags used

- `<!DOCTYPE html>` declares an HTML5 document. `<html lang="en">` sets the page language.
- `<head>` contains metadata, the page title, and the stylesheet link. `<meta charset>` sets text encoding; the viewport `<meta>` helps the page fit mobile screens; `<title>` names the browser tab; `<link>` loads `style.css`.
- `<body>` contains visible page content. `<header>`, `<nav>`, `<main>`, `<section>`, `<article>`, and `<footer>` describe the roles of page regions.
- `<h1>` through `<h3>` create a heading hierarchy. `<p>` contains paragraphs. `<a>` makes a link to a page or section.
- `<img>` displays an image; `src` gives its file path and `alt` describes it for people who cannot see it. `<figure>` groups media and `<figcaption>` supplies its caption.
- `<div>` groups content for layout where no more specific semantic element is suitable. `<span>` groups short inline content. `<strong>` marks important text. `<small>` presents supporting text. `<br>` creates a line break.
- `<table>` creates a data table. `<caption>` describes it. `<thead>` groups header rows and `<tbody>` groups data rows. `<tr>` creates a row; `<th>` creates a header cell and `<td>` creates a data cell. `scope="col"` associates each column heading with its cells.
- `<form>` groups form controls. `<fieldset>` groups related controls and `<legend>` names each group. `<label>` provides a control's accessible name. `<input>` creates a control, with `type` selecting its behavior and `name` identifying its submitted field. `<select>` and `<option>` make a dropdown. `<textarea>` accepts longer text. `<button>` creates submit and reset actions.
- `<span class="visually-hidden">`-style utility classes and ARIA labels add context where needed; CSS classes such as `class`, IDs such as `id`, and attributes such as `required`, `value`, `placeholder`, and `autocomplete` style or describe elements and controls.

## How the form validation works

The browser checks the required fields before a normal submission. The email control uses the browser's email format check. The password and address have minimum lengths. The phone input uses a pattern and a helpful title. The dropdowns start with an empty disabled option, so a department and study year must be selected. A gender radio option is required. Skills are optional checkboxes. The reset button returns the controls to their initial values.

This assignment intentionally uses no backend. Do not enter real personal information. A static page cannot register students or persist submissions.

## Test checklist

- [x] Confirm all three HTML documents are present and link to the shared `style.css`.
- [x] Confirm the homepage photo uses the local `images/education.jpg` path and has alternative text.
- [x] Confirm each header links to Home (`index.html`), Students (`students.html`), and Register (`register.html`).
- [x] Confirm the results table has five requested columns and eight sample records.
- [x] Confirm form controls cover every requested field and have associated labels and `name` values.
- [x] Confirm the required controls use browser validation attributes and the form includes Submit and Reset buttons.
- [x] Confirm the layout has mobile and tablet/desktop CSS breakpoints and horizontal table scrolling for narrow screens.
- [ ] In a browser, try submitting the registration form empty; the browser should focus a required field and show its validation message.
- [ ] Fill required controls with valid test values; submit, then verify that the page does not claim to store student data.
- [ ] Resize the browser to phone width and verify the menu, table, and form remain usable.

The last three checks are manual browser checks. They do not require a server or database.
