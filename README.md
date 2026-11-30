# ft-engineering-website

Statische Startseite für https://www.ft-engineering.org (GitHub Pages).
Das Login-Formular schickt per POST an das Kundenportal
(`https://status.ft-engineering.org:8443/login`); falsche Zugangsdaten
werden dort angezeigt.

Das Portal erlaubt diesen POST ohne CSRF-Token nur von den Origins in
`LOGIN_ALLOWED_ORIGINS` (Standard: www.ft-engineering.org und ft-engineering.org).

Bilder/CSS stammen aus `Kundenportal/static` (login.css, brand/). Bei Änderungen am
Portal-Login ggf. hier nachziehen.
