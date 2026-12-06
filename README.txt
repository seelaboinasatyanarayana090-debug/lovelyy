# The Lovely Experience 💙

A personal birthday website for Lovely, made by Varshini.

## Run it on Windows (VS Code)
1. Extract `the-lovely-experience.zip` to a folder.
2. Open VS Code → **File → Open Folder** → choose `the-lovely-experience`.
3. Open `index.html`. If you have the VS Code **Live Server** extension, right-click `index.html` → **Open with Live Server**. Otherwise, double-click `index.html` to open it in Chrome.
4. Click **Open your little surprise**. This first click starts the background music (browsers require a user gesture before audio can play).
5. Password: `lovely` (lowercase). Complete the three-question quiz.

## Included
- All 14 uploaded friendship photos, with a cover photo selected from them
- Your uploaded `darling-bgm.mpeg` audio, saved as `assets/darling-bgm.mp3`
- Music ON/OFF control; the track loops for the full visit
- Password gate, 3-question quiz, photo gallery/lightbox, countdown, friendship letter, interactive cake, certificate, confetti and fireworks

## Personalise it
- **Photos:** replace `assets/memory-01.jpg` through `assets/memory-14.jpg`. Keep the same filenames, or update the image paths in `script.js` and `index.html`.
- **Cover photo:** change the image path in the `.cover-photo` element in `index.html` (currently `assets/memory-01.jpg`).
- **Music:** replace `assets/darling-bgm.mp3` with your own MP3 file, keeping the same filename.
- **Password:** edit the comparison to `'lovely'` in `script.js`. This is a fun surprise gate, not secure authentication.
- **Birthday date:** edit `new Date('2026-12-16T00:00:00+05:30')` in `script.js` if the date changes. It is currently set to 16 December 2026 at midnight India time.
- **Words:** edit the birthday letter and labels directly in `index.html`.

## Notes
- The countdown and automatic birthday reveal use the visitor's device clock, with the target fixed to midnight IST. Keep the device date/time correct.
- The 17-second background track loops continuously.
- Google Fonts are loaded from the internet; the site still works without them using fallback fonts.
- The password is visible in the client-side JavaScript and should not be used to protect private information.
- To share it online, upload the extracted folder to a static host such as GitHub Pages or Netlify. Keep `index.html`, `styles.css`, `script.js`, and the `assets` folder together.
