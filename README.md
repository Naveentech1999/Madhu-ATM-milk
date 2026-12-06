# MADHU ATM MILK

Mobile-first milk billing PWA built with HTML5, CSS3, Bootstrap 5 and Vanilla JavaScript. Firebase Authentication and Cloud Firestore are used for per-user data storage.

## Included
- Email/password Firebase sign-in and account creation
- Customer and brand/type/rate management
- Daily milk entries with saved historical rate and calculated amount
- Customer ledger calculated from all milk entries less all payments
- Period invoices with previous balance, period sales, period collections and closing balance
- Advance balances (overpayments result in a negative ledger balance)
- PNG bill image generation and native file sharing where supported
- CSV report export
- Firestore offline persistence, service worker cache and installable PWA manifest

## Setup
1. Create a Firebase project at https://console.firebase.google.com/.
2. Register a Web App and copy its Firebase config into `firebase-config.js`.
3. In Firebase Authentication, enable **Email/Password** sign-in.
4. Create a Cloud Firestore database.
5. Publish `firestore.rules` from Firebase Console > Firestore > Rules.
6. Host this folder on HTTPS (Firebase Hosting, GitHub Pages, or another static HTTPS host). PWA installation and service workers do not work from a `file://` URL.
7. Open the hosted URL, create an account, and start entering customers and deliveries.

## Default milk price note
The application seeds Heritage and Vijaya with TM, CM, WM and SM at ₹0.00/L only when a new account has no brands. Set your actual rates before recording deliveries; zero is used because no rates were supplied in the brief. Historical entries retain the rate recorded at the time of delivery.

## Data model
Each authenticated user has a private namespace under `users/{uid}/` with separate `customers`, `brands`, `entries`, `payments`, and `invoices` subcollections. Monetary transaction amounts are stored in integer paise to avoid floating-point currency errors. Invoice documents are statements, not separate ledger transactions; balances are computed from entries and payments, preventing invoice double-counting.

## Important operating notes
- Never delete customer or brand records that have associated transactions. The UI blocks these deletions to preserve historical references.
- A bill period is unique per customer and date range; generating the same range again opens the existing invoice instead of creating a duplicate.
- Payments are applied to the customer's running ledger. Any overpayment appears as an advance and offsets later deliveries automatically.
- WhatsApp native share is available only when the browser/device supports file sharing. Otherwise the bill image is downloaded and WhatsApp opens with a message; attach the downloaded image manually.
- Firestore security rules restrict each signed-in user to their own data. Do not use permissive test-mode rules in production.

## Files
- `index.html` — app structure and views
- `style.css` — responsive blue/light-blue design
- `script.js` — app logic, billing, ledger and reports
- `firebase-config.js` — Firebase credentials placeholder
- `manifest.json`, `icon.svg`, `service-worker.js` — PWA assets
- `firestore.rules` — user-isolated Firestore rules

## Deploy to Vercel
1. Push this folder to a new GitHub repository (for example, `MADHU_ATM_MILK`).
2. Sign in at https://vercel.com/ and choose **Add New → Project**.
3. Import the GitHub repository.
4. Choose **Other** as the framework preset. Leave Build Command and Output Directory empty; the project is a static HTML site.
5. Deploy. Vercel will publish `index.html` from the repository root.
6. In Firebase Console > Authentication > Settings > Authorized domains, add the exact Vercel hostname (for example, `madhu-atm-milk.vercel.app`).
7. Test account registration, sign-in, customer creation and Firestore writes on the deployed URL.

`vercel.json` sets safe static-host headers and prevents the service worker script from being cached as stale. After changing the app, increment the cache name in `service-worker.js` so installed PWAs fetch the new files.