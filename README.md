# ArchViz Prompt Builder

`index.html` is the landing page that explains ArchViz and links to the builder. The builder itself is `builder.html`.

A single-page tool for architects and interior designers. Attach your view (SketchUp/Blender screenshot, clay render, room photo or hand sketch) in Gemini (Nano Banana), set the brief here, and paste the generated prompt. No API key, no backend.

## Features
- **Brief:** input type, room, style preset, light mood, and how much the AI may change (materials only / restyle furniture / full redesign).
- **Finish schedule:** material, NCS code, sheen and swatch per surface. Kitchen and bathroom add fronts, countertop and tiles. NCS codes are translated into plain colour names that the model understands.
- **Lighting, furnishing and styling, expert notes** in collapsible sections.
- **Text or JSON** prompt output with a one-click copy.
- The camera is always kept from the attached image. Set the view in your 3D software or photo before exporting.

## Feedback
A **Give feedback** button in the header, a "Did it work in Gemini?" check shown once after the first copy, and a **Rate this prompt** bar under the prompt. Answers (result, what went wrong, what to build next, who they are, a note, the current brief and an optional email) go to a Google Form, so they land in a Google Sheet with no backend.

To connect it:
1. Create a Google Form with eight **Short answer** questions: Result, Issues, Next, Who, Note, Brief, Email, Language. Set none of them as required.
2. Menu ⋮ › **Get pre-filled link**. Type each question's key as its answer: `result`, `issues`, `next`, `who`, `note`, `brief`, `email`, `lang`. Press **Get link** and copy it.
3. Paste the link into `FEEDBACK_FORM` near the end of `builder.html`.

Until a link is set, the feedback UI stays hidden. The live form is already connected.

## Run
Open `index.html` (the landing page) or `builder.html` (the prompt builder) in a browser, or publish with GitHub Pages (Settings > Pages > Deploy from branch `main`, folder `/`).

`architektura.html` is the previous version (v5), kept for reference.

## Roadmap
- [x] MVP prompt builder, live on GitHub Pages.
- [ ] **"Copy and open Gemini" button:** copies the prompt and opens gemini.google.com in a new tab; the user attaches their image there and pastes.
- [ ] **In-app generation via the Gemini API** (longer term): upload the image and generate directly from the builder, no copy-paste. Needs an API key and has a per-image cost.
- Parked: camera/viewpoint changes. Nano Banana keeps the original viewpoint, so the camera is set in the 3D software or photo instead.
