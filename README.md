# AccoladeVentures – Sri Lanka Expo 2027 · Visitor Feedback Page

Single-page mobile/PC feedback form, same file layout as the Digital Invitation: `index.html` + `assets/`. No installation, no build, no Firebase.
- **Event:** 14–17 January 2027 · BMICH, Colombo

## Publish free (GitHub Pages)
1. Create a repository on GitHub and upload everything in this folder (keep `assets` next to `index.html`).
2. Settings → Pages → Branch: `main` / root → Save.
3. Your link: `https://<your-username>.github.io/<repo-name>/` – share it in WhatsApp, or make it a QR code for the stall.

## Where do responses go?
Every response is emailed automatically to the company the visitor selects (no WhatsApp, no buttons to tap). The list is in the `/* EDIT HERE */` block (`emails`).
- Each response goes to the company the visitor selects: Accolade Engineering → info@accoladeengineering.com · RP Polymers → info@rppolymers.lk · Corefab → info@corefabindustries.lk · FRP → info@frp.lk · Auto Foam → info@autofoam.lk · All Companies → info@accoladeventures.com. If a mailbox is not activated yet, the response is sent to the backup Gmail (`backupTo`) with the company in the subject.
- **One-time activation (free, FormSubmit):** after you publish the page, submit one test feedback. The Gmail inbox receives an "Activate" email from FormSubmit – open it and click the link once. After that, every response arrives automatically.
- The page must be opened from its published link (GitHub Pages), not by double-clicking the file on a computer.
- The visitor's email is collected automatically from their Google sign-in (verified). There is no email box on the page, so the visitor cannot see or type it; it appears only in the email you receive, and *Reply* answers the visitor directly.
- The visitor also gets an automatic copy of their response (FormSubmit autoresponse).

## Google sign-in = verified email (REQUIRED for email collection, needs a free Google Client ID)
When the page opens, Google's sign-in prompt appears; once the visitor accepts, their name and Gmail address are filled into the form (returning visitors are signed in automatically). To switch it on:
1. Go to console.cloud.google.com → create a project → *APIs & Services* → *OAuth consent screen* (External; fill the app name and your email; **Publish app**).
2. *Credentials* → *Create credentials* → *OAuth client ID* → type *Web application* → under *Authorized JavaScript origins* add your page address, e.g. `https://<your-username>.github.io` → Create.
3. Copy the Client ID and paste it into `googleClientId:''` in `index.html`, then upload the file again.
Once the Client ID is set, visitors must sign in with Google before they can submit (like Google Forms "Collect email addresses: Verified"). With an empty Client ID no email is collected.

## Company links (company auto-selected)
Use one link or QR code per company; opening it selects that company automatically (visitors can still change it):
- `https://YOUR-LINK/?c=accolade-engineering` · `?c=rp-polymers` · `?c=corefab` · `?c=frp` · `?c=auto-foam` · `?c=all`

## Before you send it
- **WhatsApp preview picture:** replace `YOUR-LINK` in the `og:image` line near the top of `index.html` with your live address.

## Edit
Everything is in the `/* EDIT HERE */` block: company, event, company list, categories and company emails. Logo: overwrite `assets/accolade-logo.png`.
Winter rain: the page always opens in the icy blue winter theme with falling rain (no buttons or options). To remove it, delete the `/* winter rain */` block at the end of the script and the `body.winter` / `.rn` lines in the style.
Spam protection built in: hidden honeypot field and a 4-second minimum fill time.

## Fast submit
The thank-you screen appears immediately after pressing Submit; the email is sent in the background. If the network fails, the response is saved in the visitor's browser and retried automatically (every minute and when the connection returns).

## Email copy to the visitor
The form has an Email Address box (required). The company receives the response, and the visitor automatically gets a thank-you email with a copy of their response (FormSubmit autoresponse). No Google sign-in or SMS is needed. The visitor's email also appears in the email you receive, so *Reply* answers them directly.

## Mandatory Google sign-in
Once `googleClientId` is filled in, the visitor sees only the "Continue with Google" button first. After signing in, the form opens, their verified email is collected automatically, and both the company and the visitor receive the response. The Email box is hidden in this mode.
