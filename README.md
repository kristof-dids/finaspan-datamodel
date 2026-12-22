# Finaspan Datamodel, web version

Password-protected web version of an interactive data model editor.

GitHub Pages is static hosting, so the login cannot run on a server. The app itself is
**encrypted** (AES-256-GCM, key derived from the password with PBKDF2-SHA256, 600,000 iterations).
`index.html` only contains the login page and the encrypted app. The readable source is **not**
in this repository. With a short password the protection is basic: do not add sensitive data.

Changes are shared live between everyone who is logged in. Each change is encrypted in the browser
and stored in a Supabase project; the database only holds unreadable records. Access keys are part of
the encrypted app, so they are not in this repository.

## Update or change the password

```bash
DATAMODEL_PASSWORD='new-or-same-password' node build.mjs "<path to finaspan-datamodel.html>"
git add index.html && git commit -m "Update web version" && git push
```
