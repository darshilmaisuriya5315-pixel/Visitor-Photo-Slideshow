# FrameFlow Visitor Photo Slideshow

FrameFlow lets visitors submit photos with public-display consent and adds them to a live slideshow for an event display. Returning visitors are recognized in the same browser profile, and their previous consented photos remain in the gallery.

**Stack:** React 19, Vite 8, CSS, Firebase Anonymous Authentication, Cloud Firestore, and Firebase Storage. See [ARCHITECTURE.md](./ARCHITECTURE.md), [ASSUMPTIONS.md](./ASSUMPTIONS.md), [AI_LOG.md](./AI_LOG.md), and [TESTING.md](./TESTING.md) for design decisions, development record, and test evidence.

**Deployment:** Not deployed; there is no public deployment URL yet.

## Run locally

```bash
npm install
npm run dev
```

With no Firebase environment configured, the app runs in a local demo mode using this browser's storage. Demo data and uploads are not shared across browsers or devices.
For a display device, open the app with `?view=slideshow` (for example, `http://localhost:5173/?view=slideshow`).

Run the project checks with:

```bash
npm run lint
npm run build
npm audit --omit=dev
```

## Enable shared Firebase storage

1. Create a Firebase project and register a web app.
2. Enable **Cloud Firestore**, **Cloud Storage**, and **Anonymous** sign-in in Firebase Authentication.
3. Copy `.env.example` to `.env.local` and populate the Firebase web app values.
4. Publish [firestore.rules](./firestore.rules) to Firestore and [storage.rules](./storage.rules) to Storage.
5. Restart the Vite server.

Firebase anonymous authentication provides a stable visitor ID in the same browser profile. Firestore listeners keep consented uploads synchronized with the slideshow. Firestore writes use unique per-photo IDs and a batch for photo metadata; separate Storage objects prevent concurrent visitors from overwriting one another. Live Firebase use requires a Firebase project; it has not been configured or verified against a deployed project here.

## Demo admin PIN

The local dashboard PIN is `2024`. It is only a demo gate; do not treat it as production authorization.
