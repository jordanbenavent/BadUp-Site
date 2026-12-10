# BadUp-Site

Public pages of the BadUp app, served by GitHub Pages from `main` / `docs` (plain HTML, `.nojekyll`).

- On iPhone (the web version of the app): https://jordanbenavent.github.io/BadUp-Site/#iphone, the app itself at
  https://jordanbenavent.github.io/BadUp-Site/app/ (`docs/app`, built by `app/tool/publish_web.sh` in the app
  repository: do not edit by hand)
- Privacy policy: https://jordanbenavent.github.io/BadUp-Site/
- Account deletion: https://jordanbenavent.github.io/BadUp-Site/#suppression
- Data deletion (without deleting the account): https://jordanbenavent.github.io/BadUp-Site/#donnees

These are the links to give to the Play Store. The page is a single file, [docs/index.html](docs/index.html):
update its "mis à jour le" date when the content changes.

Keep it in step with the app: what the server stores (`supabase/schema.sql` in the app repository), the phone
permissions, and the services used. To revisit when session sharing and invitations reach the server, or when
sign-in emails go through another SMTP provider (Resend, Brevo…).
