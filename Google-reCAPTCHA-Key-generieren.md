Für das Kontaktformular werden zwei API Keys von Google benötigt.
Diese Keys sind relevant damit Google reCAPTCHA für das Kontaktformular funktioniert.

1. Öffnet die Seite https://www.google.com/recaptcha

2. Klickt oben Rechts auf "My reCAPTCHA"

3. Ihr findet nun ein Feld zum registrieren einer neuen Website

4. Legt ein Label an damit Ihr die Website später wiederfinden könnt

5. Wählt nun `reCAPTCHA, Version 2` aus

6. In das Feld mit den Domains tragt Ihr nun eure Domain ein (bspw. savetheinternet.info)
_**ACHTUNG**_! Auch wenn Ihr auf eurem lokalem System entwickelt, _**muss**_ `localhost` in die Liste eingetragen werden!

7. Akzeptiert die Nutzungsbedingungen und Registriert eure Website

8. Nun kopiert den Inhalt von `Websiteschlüssel` in eure .env Datei unter `GOOGLE_RECAPTCHA_SITEKEY` hinein

9. Das gleiche tut Ihr mit dem Inhalt von `Geheimer Schlüssel` in `GOOGLE_RECAPTCHA_SECRETKEY`

Fertig, Google reCAPTCHA ist nun erfolgreich eingerichtet und das Kontaktformular kann benutzt werden!