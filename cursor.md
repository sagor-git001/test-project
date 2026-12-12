# Cursor project notes

This is a Node.js project built with TypeScript and Next.js. Keep changes small, clear, and easy to undo.

## Tech stack

- **Runtime:** Node.js
- **Language:** TypeScript
- **Framework:** Next.js (App Router)
- **UI:** React, with styling kept next to the components that use it
- **Package manager:** npm

Use TypeScript for all application code. Prefer Server Components, and add `"use client"` only when the component needs browser state, events, or browser APIs. Keep route handlers and server logic in Next.js, not in a separate backend.

## How to work here

- Explain what a change does before adding a lot of new files.
- Prefer editing an existing file over creating a new one when the task is small.
- Match the style of code that is already in the folder.
- Do not add dependencies, config, or extra docs unless the task needs them.
- Do not commit, push, or change git settings unless asked.

## Language

- Reply in the language the user writes in. Bengali or Banglish questions get a clear answer in that language.
- Code, file names, and commands stay in English.

## Files

- Keep this `cursor.md` as the short guide for the folder.
- Put experiments in their own files so they do not mix with finished work.
- Do not store secrets, passwords, or API keys in this folder.
