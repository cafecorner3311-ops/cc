# Cafe Corner website

A responsive QR menu + staff order dashboard for Cafe Corner.

## Included
- Customer menu based on the two menu images you supplied.
- Five table choices and QR-friendly links (`?table=1` through `?table=5`).
- Cart, quantity controls and order placement.
- Staff dashboard with incoming orders, new-order sound, complete/delete actions.
- Printable bill/receipt.
- Daily total, Cash total and PhonePe/UPI total shown separately.
- GST is not added.

## Preview locally
Open `index.html` in Chrome. If the browser blocks module imports when opening a file directly, run a local server from this folder:
- Windows: open Terminal in this folder and run `py -m http.server 8000`
- Then visit `http://localhost:8000`

Without Firebase, this runs in **local preview mode**. The demo PIN is `2468`. Orders are stored only in that browser and do not sync to other devices. Do not publish the demo PIN.

## Make it live with Firebase (recommended)
This is required for real QR orders to appear on the staff phone/computer in real time and for staff-only access.

1. Create a Firebase project at https://console.firebase.google.com/
2. Add a Web App and copy its Firebase config.
3. Enable **Authentication → Sign-in method → Email/Password**.
4. Create Firestore Database.
5. Publish the included `firestore.rules` in Firestore → Rules.
6. Create a staff login in Authentication → Users → Add user. Use a strong password.
7. Copy that user's UID. In Firestore create collection `staff`, then a document whose document ID is exactly that UID, with field `active` (boolean) = `true`.
8. Copy `firebase-config.js.example` to `firebase-config.js`, paste your config values, and include this script tag before the module script in `index.html`:
   `<script src="firebase-config.js"></script>`
9. In `index.html`, replace:
   `const firebaseConfig = window.CAFE_CORNER_FIREBASE || null;`
   with:
   `const firebaseConfig = window.CAFE_CORNER_FIREBASE || null;`
   (No other change is required; the script tag makes the config available.)
10. Host the folder on Firebase Hosting, Netlify, or your domain host. Use HTTPS.

## Table QR codes
After hosting, make one QR code per table pointing to:
- `https://YOUR-DOMAIN/?table=1`
- `https://YOUR-DOMAIN/?table=2`
- `https://YOUR-DOMAIN/?table=3`
- `https://YOUR-DOMAIN/?table=4`
- `https://YOUR-DOMAIN/?table=5`

Each QR link preselects its table.

## Important notes
- Browser audio must be enabled by a staff member clicking **Enable notification sound** once after opening the dashboard. Keep the dashboard open; browser/device sleep or closed tabs stop alerts.
- PhonePe is recorded as a payment method for staff reconciliation. This website does not initiate or verify PhonePe payments. Staff must confirm payment in the PhonePe app before marking the bill paid/completed.
- The included rules let anyone create QR orders but only authorised staff read, update, or delete orders. Do not loosen these rules.
- Review menu spellings/prices before publishing. The menu has been transcribed from the provided images; confirm any ambiguous text (e.g. "Sewzan", "Vennala", fried chicken portions).
- This starter does not add GST or tax.
