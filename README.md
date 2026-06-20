# PortGlance Privacy Site

This folder contains the static privacy policy page for PortGlance.

Files:

- `index.html`: bilingual public privacy policy page.
- `privacy-policy.md`: plain-text source copy for App Store review records.
- `.nojekyll`: keeps GitHub Pages from running Jekyll processing.

Recommended hosting: GitHub Pages.

Suggested repository name:

`portglance-privacy`

After publishing with GitHub Pages, the URL will usually look like:

`https://<github-username>.github.io/portglance-privacy/`

After the page is deployed, update `PrivacyPolicyView.publicURLString` in:

`MacInspector/Views/SettingsView.swift`

Then use the same public URL in App Store Connect:

- App Privacy > Privacy Policy URL
- Version page > Support URL, if you want to reuse the same lightweight support page temporarily
