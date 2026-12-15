# Automatic SMS setup (about 15 minutes)

After a visitor submits, the page silently sends their contact number to a small Cloudflare Worker, which sends:
- an SMS to the visitor (thank-you + company + rating)
- an SMS to you (optional, set `OWNER_PHONE`)

Visitors see nothing. Sri Lankan numbers like 0741333196 are converted to +94741333196. Visitors from other countries must type their number with +country code (e.g. +9715...), otherwise no SMS is sent.

## 1. Twilio (SMS provider)
1. Sign up at twilio.com, get a phone number or Messaging Service that can send to Sri Lanka (Messaging → Geo permissions → enable Sri Lanka).
2. Note: Account SID, Auth Token, and the sender (phone number, or Messaging Service SID).
3. Trial accounts can only SMS verified numbers - upgrade (a few dollars) for real visitors. Set a daily usage limit in Twilio to cap cost.

## 2. Cloudflare Worker (free)
1. dash.cloudflare.com → Workers & Pages → Create → Worker → deploy, then Edit code → paste `sms-worker/worker.js` → Deploy.
2. Settings → Variables and Secrets, add:
   - `ALLOWED_ORIGIN` = `https://accoladeventures.github.io`  (no trailing slash)
   - `TWILIO_SID` (Secret), `TWILIO_TOKEN` (Secret)
   - `TWILIO_FROM` = your Twilio number like +1415...  (or use `TWILIO_MESSAGING_SID` instead)
   - `OWNER_PHONE` = your own number like +94771234567 (optional)
3. Copy the Worker address (https://xxxx.workers.dev).

## 3. Connect the page
Paste the Worker address into `smsEndpoint:''` in `index.html` and upload the file to GitHub again.
