# My Customer CRM — Starter Version

## What is included
- Mobile-first customer CRM for Android browsers
- Add/edit/delete customer records
- Search by customer name, phone, city, insurer, plan, status and notes
- Status tracking and follow-up due list
- One-tap calling
- JSON backup/restore and CSV export
- Local device storage and a service worker for offline use once hosted over HTTPS

## Important current limitation
This starter is **local-first**. Records are stored in this browser on this device. Online multi-device sync and cloud backup are not yet connected. Do not assume data is backed up online. Export JSON backups regularly.

## Run it
1. Upload the contents of this folder to an HTTPS static host (for example, a private web host you control).
2. Open the HTTPS address in Chrome on your Android phone.
3. Use Chrome menu → **Add to Home screen** / **Install app**.
4. Add a test customer and try search, follow-up, export and restore.

Service workers and installable PWA behavior require HTTPS (or localhost). Opening index.html directly may allow basic local use, but offline app installation is not guaranteed.

## Next build stage
Add secure sign-in and cloud sync (e.g. Supabase/Firebase) with row-level access restricted to your account, encrypted transport, and a tested backup/restore process. Configure authentication and database rules before storing real customer data. Avoid storing medical reports or unnecessary sensitive health information.
