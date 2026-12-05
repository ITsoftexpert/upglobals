UP Global Markets - Gold Landing Page
=====================================

Files
- index.html   Landing page. Every "Trade now" button links to signup.html.
- signup.html  Lead form page (Zoho CRM Web-to-Lead form).
- assets/      Original images. Both pages already embed every image inline,
               so this folder is optional and only kept for reference.

Setup
1. Upload index.html and signup.html to the SAME folder (they link to each
   other with relative links: "signup.html" and "index.html").
2. If you rename signup.html, update the 4 "Trade now" links in index.html.
3. No build step, server code or database is needed. Plain static HTML.

Zoho CRM form (signup.html)
- Zoho Web-to-Lead form ID 6766076000002418019, posts to
  https://crm.zoho.com/crm/WebToLeadForm. Do not change the hidden inputs,
  field names or the action URL.
- Fields: First Name, Last Name (required by Zoho), Email, Phone, Country.
- On submit the lead is posted to Zoho in a hidden iframe, then the visitor
  is redirected to https://client.upforex.live/?tab=register
- Zoho web-form analytics script is included at the bottom of signup.html.

External resources loaded
- Google Fonts (Anton, Inter)
- three.js r128 from cdnjs (index.html, MT5 phone animation)
- Zoho CRM analytics script (signup.html)
