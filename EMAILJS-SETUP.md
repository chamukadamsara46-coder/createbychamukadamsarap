# Email a copy to every visitor (EmailJS, free 200 emails/month)

1. Sign up at emailjs.com.
2. Email Services -> Add New Service -> connect your Gmail (or company mailbox). Copy the **Service ID**.
3. Email Templates -> Create New Template:
   - **To Email:** `{{to_email}}`
   - **Subject:** `Thank you for your feedback - {{event}}`
   - **Content:**
     ```
     Dear {{first_name}},

     Thank you for your valuable feedback at {{event}}! We sincerely appreciate your time and interest in {{brand}}.

     Here is a copy of your response:

     Company: {{company}}
     Category: {{category}}
     Rating: {{stars}} ({{rating}})
     Message: {{message}}
     Submitted: {{submitted}}

     Your feedback helps us improve and serve you better. We look forward to seeing you again.

     Warm regards,
     {{brand}}
     ```
   Save and copy the **Template ID**.
4. Account -> General -> copy your **Public Key**.
5. In `index.html` fill in:
   `emailjs:{service:'service_xxxx',template:'template_xxxx',key:'your_public_key'}`
6. Upload `index.html` to GitHub again and test with your own email.

When these three values are filled in, the old FormSubmit autoresponse is switched off automatically (so visitors do not get two emails). The company still receives its response through FormSubmit as before.

## Visitor does not get the email? Check these (most common first)
1. **Template -> Settings/To Email must be exactly `{{to_email}}`** (not empty, not your own address). Save the template.
2. **Email Services -> your Gmail service -> Reconnect**, and tick the permission *"Send email on your behalf"*. Without it EmailJS returns error 412.
3. Template ID / Service ID in `index.html` must match the dashboard exactly.
4. EmailJS Dashboard -> **Email History** shows every attempt and its error. Free plan = 200/month; if the limit is used up, sends fail.
5. Open the page with `?debug` at the end (e.g. `https://.../?debug=1`), submit a test: if EmailJS fails, an alert shows the exact reason.

## Company copy through EmailJS (recommended - FormSubmit needs activation and often fails)
1. EmailJS -> Email Templates -> Create New Template (a second one):
   - **To Email:** `{{to_email}}`
   - **Cc:** `{{cc_email}}`
   - **Reply To:** `{{reply_to}}`
   - **Subject:** `{{subject}}`
   - **Content:**
     ```
     New feedback received at {{event}}

     Company: {{company}}
     Category: {{category}}
     Name: {{name}}
     Email: {{email}}
     Contact: {{contact}}
     Country: {{country}}
     Rating: {{stars}} ({{rating}})
     Message: {{message}}
     Submitted: {{submitted}}
     ```
2. Copy its Template ID and paste into `companyTemplate:''` in `index.html`.
3. Each feedback now uses 2 EmailJS emails (visitor + company), so the free plan (200/month) covers about 100 feedbacks per month.
If EmailJS fails, the company copy falls back to FormSubmit automatically.
