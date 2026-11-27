# textwise.turnaworks.com

Static site for TextWise (landing page, Privacy Policy, Terms of Use, Support) in English.
Plain HTML + one CSS file, no build step. Published with GitHub Pages.

| URL | File |
|---|---|
| `/` | `index.html` |
| `/privacy/` | Privacy Policy |
| `/terms/` | Terms of Use |
| `/support/` | Support |

The apps link to `https://textwise.turnaworks.com/privacy/` and `/terms/`.

## Publish on GitHub Pages

1. Create a GitHub repository (e.g. `textwise-site`) and push this folder:
   ```bash
   git remote add origin git@github.com:<you>/textwise-site.git
   git push -u origin main
   ```
2. Repository → Settings → Pages → Source: **Deploy from a branch**, Branch: `main` / `(root)`.
3. Custom domain is already set by the `CNAME` file (`textwise.turnaworks.com`).
4. At your DNS provider for turnaworks.com, add:
   `textwise  CNAME  <you>.github.io.`
5. After the certificate is issued, enable **Enforce HTTPS** in the Pages settings.

## Preview locally

```bash
python3 -m http.server 8080
```
Then open http://localhost:8080 (pages use absolute paths, so open them through a server, not as files).

## Before going live (legal)

These texts were drafted from how the app works today; have them reviewed by a lawyer.

- **Company details:** replace "TurnaWorks, Istanbul, Türkiye" with the registered company name and address.
- **Firebase Analytics retention:** set data retention to 14 months (or less) in the Firebase console to
  match the policy.
- **Facebook SDK / tracking consent:** the policy says tracking happens only with ATT consent on iOS and
  with consent where required (EU). Implement the ATT prompt and, for EU users, a consent choice before the
  Facebook SDK and analytics start.
- **Firebase Performance and Facebook SDK** are listed as used; make sure they're integrated before release
  (or remove them from the policy).
