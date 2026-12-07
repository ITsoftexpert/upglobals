UP Global Markets registration microsite
=======================================

Deploy the OTP fix
------------------
For an existing copy, replace signup.html in the registration site's current
folder. If the host/CDN caches HTML, refresh that page's cached copy. All of
the updated registration JavaScript is inside signup.html.

For a fresh deployment, serve index.html, signup.html and thank-you.html
from the same folder on your HTTPS host. The original image assets are in
assets/. The Firebase SDK and its verification challenge require internet
access from the visitor's browser.

Why OTP could fail
------------------
The old page added the selected country code a second time when someone
pasted a full international phone number. It also remembered a failed SDK
download until the page was refreshed. A single error message hid service
configuration, browser verification and network errors.

The updated page sends one international number, allows a retry after an SDK
load failure and starts a fresh browser verification for each SMS request.
When the provider reports an error, the page displays a reason and reference
code where available. Editing the number invalidates the old verification.

Configure real SMS for this alternate site
------------------------------------------
The supplied Firebase project is upgm-landing. Find UPGM_CONFIG in signup.html
to review the public Firebase web configuration.

1. In Firebase Console, open Authentication > Sign-in method and enable Phone.
2. In Authentication > Settings > Authorized domains, add the exact hostname
   on which visitors open the registration form. Include each hostname you serve.
   Keep the existing Firebase authDomain setting from the project's web config.
3. Under Authentication > Settings > SMS region policy, allow the destination
   countries you serve.
4. Confirm the project has active Blaze billing and SMS quota. If its Google
   Cloud API key has website restrictions, check that the registration site's
   origin is allowed. Keep restrictions in place.
5. Open the deployed HTTPS URL for a delivery test. Use a number you control.
   To exercise the Firebase flow without a billable SMS, use a fictional number
   and its test code configured in the Firebase console.

Error guide
-----------
auth/unauthorized-domain or auth/app-not-authorized
    Check the registration hostname and the web API key's restrictions.
auth/operation-not-allowed or auth/sms-region-not-allowed
    Check the Phone sign-in method and the destination country's SMS policy.
auth/billing-not-enabled, auth/quota-exceeded or auth/too-many-requests
    Check billing or quota as indicated. For throttling, wait before retrying.
otp/sdk-load or auth/network-request-failed
    Check the browser's network connection and that your host's content policy
    allows the Firebase SDK and verification challenge. Then retry Get OTP.
auth/captcha-check-failed or auth/invalid-app-credential
    Retry the browser challenge on the authorized HTTPS host.
auth/invalid-verification-code or auth/code-expired
    Use the six digits from the latest SMS, or request a new code after expiry.

Registration and Zoho
---------------------
After the displayed phone is verified, the standard Zoho Web-to-Lead form
receives that number along with the original lead fields. Zoho controls the
redirect to thank-you.html after submission. The page does not create an MT5
account; the client portal is a separate step. Confirmation emails are managed
by Zoho. Optional Trading Experience is sent in Description unless a custom
Zoho field is configured. An empty last name is sent as a hyphen.

This static page checks the phone in the registration browser. If OTP must
be enforced for every lead at the CRM boundary, a trusted server must verify
the phone credential before creating the lead.

Optional SMS endpoint
---------------------
The active provider is firebase. To use an existing verification server, set
otpProvider to 'endpoint' and configure endpoint.sendUrl and endpoint.verifyUrl.
Send accepts POST JSON {"phone":"+..."} and responds {"ok":true}. Verify
accepts {"phone":"+...","code":"......"} and returns {"ok":true} only for a
correct, unexpired code issued to that phone. Use {"ok":false} for a mismatch.
An optional challengeId returned by send is included in the verify request.
Keep SMS gateway credentials on the server.

References
----------
https://firebase.google.com/docs/auth/web/phone-auth
https://firebase.google.com/docs/auth/limits
