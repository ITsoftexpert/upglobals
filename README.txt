UP Global Markets - Gold Landing Page (registration + OTP update)
=================================================================

Files
- index.html      Landing page (unchanged). Every "Trade now" button opens signup.html.
- signup.html     "Register Now" form: First Name*, Last Name, Email*, Country*,
                  Trading Experience, Phone Number* with OTP verification.
                  Account details (leverage etc.) are shown below the form.
- thank-you.html  Shown after a successful sign-up. Replaces the old redirect
                  to client.upforex.live.
- assets/         Original images (pages embed them inline; optional).

Upload all three HTML files to the SAME folder.

Settings: open signup.html and search for UPGM_CONFIG.
1. Phone OTP  (otpProvider)
   - 'test'     NO SMS IS SENT. Code is always 123456 and a yellow
                "Test mode" notice is shown. Do not go live like this.
   - 'firebase' (current, project upgm-landing) Firebase Phone Authentication. Keys filled in;
                add your domain under Firebase >
                Authentication > Settings > Authorized domains.
   - 'endpoint' Your own server / SMS gateway (Twilio Verify, MSG91...).
                POST {"phone"} to sendUrl, POST {"phone","code"} to verifyUrl,
                both answer {"ok": true}.
   Sign Up stays blocked until the phone number is verified.

2. Zoho CRM (lead saving)
   - Same Zoho Web-to-Lead form as before (ID 6766076000002418019).
   - Phone is sent in international format, e.g. +971501234567.
   - Zoho requires Last Name: if the visitor leaves it empty, "-" is sent.
   - Trading Experience is sent in "Description" as
     "Trading Experience: Beginner". To store it in its own field, add a
     "Trading Experience" field to the Zoho web form and put its field name
     in tradingExperienceField.

3. Confirmation email
   - Sent by Zoho CRM, not by the page. Set it up in Zoho CRM: Setup >
     Automation > Workflow Rules (module Leads, on Create, action Email
     Notification to the Lead), or the web form's acknowledgement email.

Note: OTP is checked in the browser; a determined user could bypass it and
post to Zoho directly. For strict enforcement, verify server-side.

3. Meta Pixel + Conversions API (added 2026-12-07)
   - Meta Pixel 2299168244265764 is on all three pages (PageView).
   - thank-you.html fires CompleteRegistration with an Event ID created on
     signup.html. The same Event ID goes to Zoho in the "Meta Tracking" lead
     field, and the Zoho function meta_capi_registration sends the server
     event to Meta, so Meta de-duplicates the two.
   - signup.html > UPGM_CONFIG > metaTrackingField = the Zoho web form name
     of the "Meta Tracking" field (e.g. 'LEADCF7'). Empty = server part off.
   - Client IP is read with api64.ipify.org (free, no key).
   - The access token is ONLY in the Zoho function, never in these pages.
