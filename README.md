# Your Digital Diary

A pink pixel-art personal diary dashboard that runs in the browser. Write entries, add photos and music, track tasks, and save everything as a page.

## Features
- **Diary entries:** write a titled entry and save the whole board as a page
- **Photodump:** upload photos or take them with your webcam
- **Camera filters:** 8 live filters (Normal, Pink blush, Dreamy, Vintage, B&W, Pixel, Hearts, Pixel frame) drawn with the HTML canvas
- **Spotify player:** paste a track, album, or playlist link to embed it
- **Little Wins:** a to-do list with check-off and delete
- **Quotes:** a rotating set of quotes
- **Saved pages:** reopen, edit, or delete earlier pages
- **Per-user pages:** each demo account only sees its own saved pages
- **Responsive and accessible:** one-column layout on phones, keyboard focus styles, and ARIA labels

## Built with
HTML, CSS, and vanilla JavaScript. Photos and entries are stored in the browser using IndexedDB. No frameworks or backend.

## Technical notes
- **Why IndexedDB:** localStorage is too small to hold photos, so saved pages, including images, are stored in IndexedDB.
- **Camera filters:** each filter is built from canvas blend modes and drawing, so the live preview and the saved photo look identical.
- **Spotify links:** pasted links are checked to make sure they come from open.spotify.com before the player loads.
- **Safe rendering:** user text is inserted with `textContent` instead of `innerHTML`, so typed text cannot inject HTML into the page.

## Limitations
- The login is a **demo only**. It stores a name in the browser and is not secure authentication. Do not store private information in it.
- Data stays in one browser. Clearing browser data deletes saved pages.
- The webcam needs a secure (HTTPS) page and camera permission.

## How I built it
I designed the concept, the pixel-art look, and the feature set, and built the project with AI-assisted tools. I refined the layout and styling through repeated testing and adjustments.

## Run it locally
1. Download or clone this repository.
2. Open `sakuraa.html` in a browser.
3. Log in from the start page, then open the diary.
## Author
Aishwarya, Class 11 student, Chennai
## What I would improve next
- A real backend with secure accounts
-
