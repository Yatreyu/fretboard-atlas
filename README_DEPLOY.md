# Fretboard Atlas V17.1.1 — Vercel / Strikingly release package

## Contents
- `index.html`: Complete standalone, responsive Fretboard Atlas V17.1.1 app. No build step or npm dependencies.
- `STRIKINGLY_EMBED.txt`: iframe snippet. Replace the example URL with **your own real Vercel deployment URL**.
- `AUDIO_LICENSE.md`: source and licensing information for the external guitar samples.

## Deploy on Vercel
1. Open https://vercel.com/drop and sign in.
2. Drag this folder **or the ZIP file** onto Vercel Drop. Select the account, project and Deploy.
3. Confirm that the root URL loads Fretboard Atlas V17.1 and the circle-of-fifths setup appears for a new browser.
4. Test the sound after pressing Play, the Space shortcut, and the Jam stage's ii–V7–I call.
5. Keep the exact final `https://...vercel.app/` URL for the embed. A new project may have a different URL from a previous deployment. Redeploy to your existing Vercel project if you want to keep the same link.

## Embed in Strikingly
1. Edit your Strikingly site and add **App Store & HTML → HTML** (availability depends on the Strikingly plan).
2. Paste `STRIKINGLY_EMBED.txt` after replacing `YOUR-REAL-VERCEL-PROJECT` with your actual project address.
3. Turn on **Show in iFrame**, if shown by the editor, then publish and inspect the published page.
4. Adjust the height to your layout: about 1100–1250 px is a useful starting point; the app itself scrolls vertically and the guitar neck scrolls horizontally on small screens.
5. Provide a separate ordinary link to open the app in a full browser tab, particularly for mobile devices.

## What changed in V17.1
- Mark learned fades the active notes and opens the next exercise.
- The Next Key button displays a thermometer of in-key note-location coverage up to fret 12; completing all nine positions fills the bar. The five optional overlapping drills also contribute to coverage.
- String-group controls show the six strings, with the selected three illuminated.
- Inversion buttons illustrate whether the root is in the bass, middle, or treble voice.
- Previous Stage and Next Stage appear together. Returning to an earlier stage preserves its saved progress.
- Progression-library Save / Load / Export controls were removed; custom progression entry and learning-progress backups remain.

## Important behaviour
- Practice scores, review history, the selected key, and the currently selected custom progression are stored in **the browser's localStorage**. They are not synced between devices, browser profiles, or browsers.
- On some browsers, embedding an external site as a third-party iframe restricts storage. In that case, the standalone Vercel link is more reliable for saved progress. Use **Practice record → Export learning progress** to make a backup; import replaces the current local progress.
- The app plays recorded Meta Open Sound nylon-guitar samples when the network loads them successfully, with Web Audio synthesis as a fallback. **First-use sound requires a user-initiated Play action.**
- Rhythm/bass accompaniment is generated within the browser. The app does not listen to or score notes played on a physical guitar. Self-rated playing and objective in-app chord identification are reported separately.
- Before publishing widely, test both the standalone URL and the embedded page on a phone and desktop, especially audio, progress persistence, and loop transitions. No live hosting or end-to-end network playback verification was performed by ChatGPT.

- Testing Deploymentv2
