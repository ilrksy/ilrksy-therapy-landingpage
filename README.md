# Vibrant Wellness

A wellness studio concept that brings together a soundscape, a tabbed treatment guide and a booking dialog.

**Vite · React · TypeScript · Motion**

## Run locally

Use Node.js 22 and npm from the repository root.

```sh
npm install
npm run dev
```

Open the local URL printed in the terminal. Try the audio controls and booking dialog. Use sample information when testing the form.

## Where to make changes

| File | Responsibility |
| :--- | :--- |
| [`src/App.tsx`](src/App.tsx) | Page composition |
| [`src/components/AudioSoundscape.tsx`](src/components/AudioSoundscape.tsx) | Sound playback |
| [`src/components/ui/vertical-tabs.tsx`](src/components/ui/vertical-tabs.tsx) | Service navigation |
| [`src/components/BookingModal.tsx`](src/components/BookingModal.tsx) | Booking form |

Run `npm run build` to generate the production files in `dist/`.
