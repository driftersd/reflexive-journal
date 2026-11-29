# reflexive-journal

The Sociological Tenth Step: a reflexive practice journal.

Be mindful that the curriculum content is © Dean Thomas Hall even while the codebase is MIT licensed.

## What it is

A single-page, installable journal for students finishing a sociology course. It guides a daily practice through a short breathing exercise and three sections: Inventory, Dialogue, and Integration. Answers save automatically, past entries are listed by date, and entries can be downloaded or copied.

## Where the writing lives

Entries are stored in the browser's localStorage on the student's own device. Nothing is sent to a server, submitted, or graded. Students can export their entries from the History screen. Clearing browser data removes them, so the app prompts students to add it to their home screen and to keep a copy.

## Files

- `index.html` contains the entire app: markup, styles, and scripts.
- `manifest.json`, `sw.js`, and the PNG icons make it installable and usable offline.

## Running it locally

Open `index.html` in a browser, or serve the folder:

```sh
python3 -m http.server 8080
```
