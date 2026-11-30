# Test plan and results

## Executed

| Test | Result |
| --- | --- |
| `npm run build` | Passed. Vite reports the lazy Firebase chunk is over its 500 KB warning threshold (about 178 KB gzipped); the build completes successfully. |
| `npm run lint` | Passed. |
| `npm audit --omit=dev` | Passed: zero vulnerabilities after pinning the compatible patched `@grpc/grpc-js` range. |
| Browser: upload a valid PNG, enter a name, consent, and submit | Passed in local demo mode; success confirmation and a visitor ID were shown. |
| Browser: reload in the same profile after upload | Passed; the name was prefilled and the returning-visitor message appeared. |
| Browser: open slideshow after upload | Passed; the uploaded photo/name appeared in the slideshow queue. |
| Browser: submit without consent | Rejected with a consent-required message. |
| Browser: select an SVG | Rejected as an unsupported file type; no preview was added. |
| Browser: open `/?view=slideshow`, then choose Upload | Passed; slideshow opened directly and navigation removed the query parameter. |

The browser-created test visitor/photo was removed from local demo storage after verification.

## Firebase verification plan (not run)

No Firebase project credentials were available, so cloud integration has not been exercised against a live project. After setting up Firebase as described in `README.md`:

1. Enable Anonymous Authentication, deploy `firestore.rules` and `storage.rules`, then open the uploader in two separate browser profiles.
2. Upload one consented image from each profile at nearly the same time. Verify distinct photo documents and Storage paths exist and neither upload replaces the other.
3. Keep `/?view=slideshow` open in a third profile and verify both consented images appear without a refresh.
4. Verify an upload with no consent is rejected, a non-image/oversized upload is rejected, and an unauthenticated Storage/Firestore read is denied.
5. Remove a visitor’s browser data and confirm it receives a new anonymous identity; confirm a revisit in the original profile retains its identity.
