<div align="center">
<a name="readme-top"></a>

![Vibrant Wellness](./cover.png)

<img src="./logo.svg" width="60" height="60" alt="">

# Vibrant Wellness

A wellness studio concept that brings together a soundscape, a tabbed treatment guide and a booking dialog.

[Quick start](#quick-start)  ·  [Walkthrough](#walkthrough)  ·  [Source guide](#source-guide)  ·  [Production build](#production-build)

[Visit website](https://ilrksy-therapy-landingpage.vercel.app) · [Portfolio](https://ilrksy.com/)

<kbd>Vite</kbd> <kbd>React</kbd> <kbd>TypeScript</kbd> <kbd>Motion</kbd>

</div>

<!-- tour -->
## Preview

[![Vibrant Wellness](./tour.png)](./sample.mp4)

[Watch the sample video](./sample.mp4) · [Open the full preview](./tour.png)

Local preview with external requests blocked. Remote media and account data may be absent.

### How to use this project

1. Browse the treatment list and select a service.
2. Try the audio control and open the booking form.
3. Use sample details to inspect the form, then close it without sending a booking.

<!-- /tour -->

---

## Quick start

Use Node.js 22 and npm from the repository root.

```sh
npm install
npm run dev
```

Open the URL printed in the terminal.

## Walkthrough

Try the audio controls and booking dialog. Use sample information when testing the form.

## Source guide

| File | Responsibility |
| :--- | :--- |
| [`src/App.tsx`](src/App.tsx) | Page composition |
| [`src/components/AudioSoundscape.tsx`](src/components/AudioSoundscape.tsx) | Sound playback |
| [`src/components/ui/vertical-tabs.tsx`](src/components/ui/vertical-tabs.tsx) | Service navigation |
| [`src/components/BookingModal.tsx`](src/components/BookingModal.tsx) | Booking form |

## Production build

Run `npm run build` to generate the production files in `dist/`.

<p align="right"><a href="#readme-top">↑ Back to top</a></p>
