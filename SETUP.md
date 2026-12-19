# MODCODE Studio setup

The GitHub Pages frontend cannot securely provide accounts or private uploads on its own. Studio uses Firebase Auth, Cloud Firestore, and Firebase Storage.

## Setup
1. Create a Firebase project at https://console.firebase.google.com/.
2. Add a Web app and copy its Firebase config into `firebase-config.js`.
3. In Authentication > Sign-in method, enable Email/Password.
4. Create a Cloud Firestore database.
5. Create a Firebase Storage bucket.
6. Publish the contents of `firestore.rules` in Firestore Rules.
7. Publish `storage.rules` in Storage Rules.
8. Commit and push these files to the MODCODE repository, then wait for GitHub Pages deployment.
9. Test registration, sign-in, sign-out, personal project saving, and upload/download using a separate test account.

## Security notes
- Firestore rules restrict each user's project documents to their own Firebase UID.
- Storage rules restrict upload paths to the user's UID and accept only .jar/.zip filenames with a 100 MB limit.
- Browser-side file checks are convenience only; Storage rules are the enforcement layer.
- Firebase public web config is not a server secret. Never publish service-account credentials or admin keys.
- This is an initial implementation. Review Firebase quotas, abuse controls, file scanning, and project export before opening uploads to the public.
- ZIP export and nested folder support are not yet implemented in this starter editor.
