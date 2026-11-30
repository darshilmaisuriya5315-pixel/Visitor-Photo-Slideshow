# Architecture

## Stack and rationale

- **React 19 + Vite 8:** a small client-rendered app with fast local development and a static production build.
- **CSS:** responsive layout and a TV-friendly slideshow without adding a component framework.
- **Firebase modular Web SDK:** Anonymous Authentication supplies a persistent per-browser visitor ID; Firestore stores visitor/photo metadata and broadcasts updates; Storage stores resized image files.
- **Browser storage fallback:** lets the demo run without credentials. It is intentionally not shared between devices.

## Components and data flow

```mermaid
flowchart LR
  Visitor[Visitor browser]
  Display[TV or display browser]
  App[React app]
  Auth[Firebase Anonymous Auth]
  Firestore[(Firestore)]
  Storage[(Firebase Storage)]

  Visitor -->|name, consent, images| App
  App -->|get persistent UID| Auth
  App -->|parallel JPEG uploads| Storage
  App -->|atomic metadata batch| Firestore
  Firestore -->|live query: consent = true| Display
  Display -->|download consented images| Storage
  App -. no Firebase config .-> Local[(localStorage demo)]
```

In Firebase mode, the app subscribes to the current visitor profile and to consented photo documents. Uploaded image objects are stored before a single Firestore batch records the visitor and all photo metadata. Unique IDs and per-photo paths avoid cross-visitor overwrites. If an upload or batch fails, the app attempts to remove uploaded objects and reports the error. A display opened at `/?view=slideshow` follows the same live Firestore query.

## Data model

| Location | Document/object | Fields |
| --- | --- | --- |
| Firestore `visitors/{uid}` | One visitor per Anonymous Auth UID | `name`, `consentGiven`, `updatedAt` |
| Firestore `photos/{photoId}` | One uploaded image | `visitorId`, `name`, `storagePath`, `consent`, `createdAt` |
| Storage `photos/{uid}/{photoId}` | Resized JPEG image | JPEG bytes and Firebase download metadata |
| Browser localStorage | Demo gallery/settings and fallback visitor ID | Local-only visitor list, photos, and slideshow duration |

Names are labels rather than identity keys. Firebase mode reads only documents with `consent == true`; the Firestore and Storage rules also enforce ownership, consent, image type, and size constraints. Images are limited client-side to 10 MiB originals, 10 files per submission, and 40 megapixels; they are resized to a 1600-pixel maximum edge and stored as JPEG.

## Boundaries and deployment notes

- Anonymous visitor identity is stable in the same browser profile. Clearing browser data or switching browsers/devices creates a new visitor.
- The default six-second interval is configured per display browser, not synchronized across TV clients.
- The dashboard PIN (`2024`) is a demo-only gate. Production moderation needs trusted organizer authentication and server-side authorization.
- Anonymous uploads have no rate limiting or App Check in this demo. Add abuse controls before a public launch.
- Firebase integration requires the variables in `.env.example`, Anonymous Authentication enabled, and the provided rules deployed. The app has not been connected to a live Firebase project in this workspace.
