# ft-engineering-website

Statische Firmenwebsite für https://www.ft-engineering.org (GitHub Pages, Domain bei Namecheap, DNS über Cloudflare).

- `index.html`: komplette Seite (Spanisch), Inline-Styles, kein Build-Schritt.
- **Login:** Das Formular schickt per POST an das Kundenportal (`https://status.ft-engineering.org/login`).
  Das Portal erlaubt diesen POST ohne CSRF-Token nur von den Origins in `LOGIN_ALLOWED_ORIGINS`
  (Standard: www.ft-engineering.org und ft-engineering.org).
- **Kontaktformular:** Formspree (`https://formspree.io/f/xvkaegjd`) mit Cloudflare Turnstile
  (Site-Key im HTML, Secret Key nur bei Formspree), Honeypot `_gotcha` und "Restrict to Domain".
  Keine Mailadresse im Quelltext; alternativ Kontakt per WhatsApp-Link.
- `kontakt-test.html`: Testseite für das Formular (`noindex`), kann gelöscht werden.
- `login.css`, `brand/login-ship.svg`, `brand/login-wave.jpg`: Reste der früheren Login-Startseite, derzeit ungenutzt.
- `brand/ft-logo-white.png`: Logo.
