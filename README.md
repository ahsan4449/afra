# AFRA

AFRA (Afghan Female Remote Academy) is a free, online academy that connects Afghan girls with volunteer tutors around the world for one-to-one and small-group lessons in Mathematics, English, and coding and web development basics. This repository holds the whole public website, published with GitHub Pages at https://ahsan4449.github.io/afra/

## What is in here

- `index.html` is the entire site. Layout, colours, both forms, the language switch and the dark mode switch all live in this one file.
- There is no build step and nothing to install. Tailwind CSS loads from a CDN inside the page, so opening `index.html` in any browser shows the real site.
- The AFRA logo is drawn inline as SVG, so it stays sharp at any size.

## Editing the words

Open `index.html` in any text editor and search for the sentence you want to change. The English text you see on the page is written directly in the HTML, so a plain search and replace works.

Two things are worth knowing:

- Every piece of text carries a `data-i18n` name, for example `data-i18n="mission"`. That name is how the other two languages find it.
- The Dari and Pashto versions sit in the same file, in the `STR` tables: `en`, `fa` (Dari) and `ps` (Pashto). Each entry is one line, `"mission": "..."`. To change a translation, edit the matching key in `fa` and `ps`. If you add new text, add its key to all three tables, or it will stay in English when a visitor switches language.

The page title and the description search engines read are in the `META` table, also in three languages.

## The two forms

The student form and the tutor form post to a small Google Apps Script web app. For every submission it does two things:

1. Adds one row to the **AFRA Applications** Google Sheet, one column per answer plus the full submission in the last column.
2. Emails the details to the people listed in the script.

The address the forms post to is the `ENDPOINT` value near the top of the script section in `index.html`. Leave it alone unless the Apps Script project is ever replaced.

### Adding someone to the notification emails

Open the Apps Script project called **AFRA form endpoint** at script.google.com. Near the top of the file is the line that decides who gets the notification emails:

```
var NOTIFY = ['someone@example.com'];
```

The addresses between the brackets are the recipients. To add someone, put their address in that list after a comma:

```
var NOTIFY = ['someone@example.com', 'someone-else@example.com'];
```

The real addresses live only in that line inside the script, never in this repository.

Save the file. The next submission emails everyone on the list. No other change is needed.

The sheet itself stays private to the account that owns the script. It is not shared with anyone, and the form address only accepts submissions, so it never shows the sheet.

## Publishing a change

1. Edit `index.html` (and the translations, if the change has words in them).
2. Commit the change to the `main` branch. On github.com you can do this without any tools: open `index.html`, click the pencil icon, make the change, then click **Commit changes**.
3. GitHub Pages rebuilds the site by itself. It usually takes a minute. Reload the site to see it.

If you upload a file rather than editing in the browser, use **Add file > Upload files** and commit to `main` the same way.

## Who this is for

The site is written for students, for volunteer tutors and for partners. Every message sent through it reaches a person. If something here is unclear, ask Ahsan, who looks after the website.
