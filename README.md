# MCAT Study Tracker

A static, local-first MCAT planning and progress tracker built with React, TypeScript, and Vite.

## Run locally

1. Install Node.js 20 or later.
2. In this folder, run `npm install`.
3. Run `npm run dev`.
4. Open the local URL printed by Vite.

## Build

Run `npm run build`. The production site is generated in `dist/`.

## Deploy to Vercel

1. Push this folder to a GitHub repository.
2. Import the repository into Vercel.
3. Framework preset: Vite. Build command: `npm run build`. Output directory: `dist`.
4. Deploy.

## Data and privacy

Progress is stored in this browser's LocalStorage. It does not sync across devices. Use Download backup to export a JSON file and Import backup to restore it.

## Curriculum notes

- The course navigation follows Khan Academy's 15-unit MCAT structure.
- Khan Academy maintains its lesson list and lesson URLs. Open a unit to access the current lesson list on Khan Academy.
- The project currently tracks completion at the Khan Academy unit level; it does not claim to contain a verified local copy of all 518 skills.
- Blueprint chapter lists are populated from the chapter titles supplied by the user.
- Blueprint-to-Khan Academy associations are suggested starting points, not verified exact mappings. Review them against the textbook and lesson content before relying on them.
- AAMC category codes are cross-reference labels. Detailed subtopic coverage still needs a careful mapping pass.
- Anki and Jack Westin are included every calendar day in the generated plan, including rest days. Content assignments are scheduled only on selected study days.
- UWorld and AAMC practice performance can be logged manually. The app does not connect to those services or import their scores automatically.

## Official course

https://www.khanacademy.org/test-prep/mcat
