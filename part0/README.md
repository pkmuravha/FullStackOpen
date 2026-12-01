# Full Stack Open — Part 0

This folder contains my sequence diagrams for exercises **0.4, 0.5 and 0.6**.

The diagrams describe what happens between the browser and the example application's server when a note is submitted, when the single-page application is opened, and when a note is added from the SPA.

## Files

- `exercise0.4.md` — submitting a note with the traditional HTML form.
- `exercise0.5.md` — loading the single-page application and its notes.
- `exercise0.6.md` — adding a note from the SPA without a full page reload.

## Viewing the diagrams

Open any `.md` file in VS Code and use **Markdown: Open Preview**. The preview needs Mermaid support to render the sequence diagrams. The Mermaid source is also readable as plain text.

## Key difference

In exercise 0.4, the form submission causes a page navigation after the server responds with a redirect. In exercise 0.6, JavaScript handles the form submission and sends the note in the background; the page can then update its displayed notes without reloading.
