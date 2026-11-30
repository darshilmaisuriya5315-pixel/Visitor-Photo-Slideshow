# AI interaction log

This log records the prompts and implementation decisions that materially changed the solution, including mistakes caught during review.

1. **User prompt — initial product request:** Asked for a visitor photo slideshow and specified React + Vite, Firebase, and responsive CSS. I asked for the actual product brief rather than guessing what “build an application” meant.
2. **User prompt — product brief:** Specified visitor names/photos, returning visitors, public display, consent, and persistent storage. I scaffolded a polished local demo and a Firebase configuration file.
3. **Mistake caught — Firebase was only scaffolding:** When the acceptance requirements were restated, I inspected the implementation and found uploads still went only to `localStorage`; `firebase.js` was not connected to the upload or slideshow flow. I added Firebase Auth, Storage uploads, Firestore batched writes, live listeners, and deployable rules. Firebase mode is now explicitly distinguished from the local demo.
4. **Mistake caught — one shared local visitor identity:** The first demo helper reused one local identity for every visitor in a browser. That would merge unrelated people on a shared device. I replaced cloud identity with Firebase Anonymous Auth UIDs and gave demo mode a stable browser-local UUID; the same-browser limitation is now explicit in `ASSUMPTIONS.md`.
5. **Review interaction — consent and validation:** I noticed the admin control could switch consent off, despite the gallery being public. I made consent mandatory and enforced consent on each Firestore photo. I also found HEIC/HEIF extensions could pass selection even though the image processor could not decode them; I aligned validation, UI copy, and Storage rules on JPEG/PNG/WebP and added size/count/dimension limits.
6. **Mistake caught — stale Vite module state:** While splitting Firebase code so demo mode would not download the Firebase SDK, Vite hot reload briefly reported an import of `firebaseEnabled` from the wrong module. I checked the imports, moved the flag to `firebaseConfig.js`, reloaded the page, and verified the app mounted again.
7. **Testing interaction — browser fixture:** The first Playwright upload attempts assumed `Buffer` and `atob` were available in the runner; neither was. I switched to the existing `src/assets/hero.png` fixture, then verified successful upload, consent rejection, unsupported SVG rejection, slideshow display, and returning-visitor prefill. I removed the test visitor from browser storage afterward.
8. **Mistake caught — transitive dependency audit:** `npm audit --omit=dev` reported a vulnerable `@grpc/grpc-js` pulled in by Firestore. Rather than apply the suggested breaking Firebase downgrade, I checked the dependency tree and added a compatible `@grpc/grpc-js` override. The production audit then reported zero vulnerabilities.

## Key prompts/interactions summarized

- Define the app and technical stack before implementation.
- Clarify returning-visitor identity and how it survives a revisit.
- Recheck actual behavior against the user’s stricter upload/slideshow requirements.
- Review consent as an invariant, not an optional organizer setting.
- Check the Firebase dependency graph and avoid a breaking forced downgrade.
- Use browser-driven scenarios to verify both successful and rejected uploads.
