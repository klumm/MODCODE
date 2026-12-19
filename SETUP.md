# MODCODE Studio setup

The GitHub Pages frontend cannot securely provide accounts or private uploads on its own. Studio currently uses Firebase Auth, Cloud Firestore, and Firebase Storage in its starter implementation.

## Current account/project setup
1. Create a Firebase project at https://console.firebase.google.com/.
2. Add a Web app and copy its Firebase config into `firebase-config.js`.
3. In Authentication > Sign-in method, enable Email/Password.
4. Create a Cloud Firestore database.
5. Publish the contents of `firestore.rules` in Firestore Rules.
6. Commit and push these files to the MODCODE repository, then wait for GitHub Pages deployment.
7. Test registration, sign-in, sign-out, and personal project saving using a separate test account.

## File storage status

The current Studio upload feature still uses Firebase Storage. If Firebase Storage requires a paid billing plan for your project, do not enable billing just for this prototype.

TeraBox direct integration is being researched separately. It requires an official TeraBox Open Platform application registration and API credentials, plus a backend server. GitHub Pages cannot safely hold TeraBox app secrets or user tokens. Read `TERABOX_INTEGRATION.md` for the researched official OAuth/API path and implementation checklist.

## Security notes
- Firestore rules restrict each user's project documents to their own Firebase UID.
- Browser-side file checks are convenience only; backend/storage rules must enforce file type and size.
- Firebase public web config is not a server secret. Never publish service-account credentials or admin keys.
- Never store TeraBox client secrets, private secrets, or access/refresh tokens in frontend JavaScript or public repository files.
- This is an initial implementation. Review quotas, abuse controls, file scanning, and project export before opening uploads to the public.
- ZIP export and nested folder support are not yet implemented in this starter editor.
