CY CONNECT V1.0 — PWA prototype
Open index.html for a local dashboard preview. Installation requires HTTPS hosting.
1. Create a GitHub repository (e.g. cy-connect), upload all files in this folder to its root.
2. Enable GitHub Pages under Settings > Pages, choose main branch / root.
3. Open the published HTTPS address on Android Chrome or iPhone Safari and use Install app / Add to Home Screen.
4. Edit apps.json to set company-wide links. Device-local overrides made via Settings take precedence; Use defaults clears them. Add entries with unique IDs, name, desc and HTTPS URL to extend the dashboard.
Existing app authentication stays independent. This launcher does not enforce roles or protect access to destination apps. Links open separately; return to the launcher using device navigation. Do not store passwords in apps.json.
Prototype monogram is not the official company logo. Replace both PNG icons with approved branding when available.
Yacht Inspection and JobTread URLs are prefilled; remaining links are intentionally blank. Destination connectivity and installation on physical phones have not been tested. Offline cache applies to the launcher only, not linked applications.
