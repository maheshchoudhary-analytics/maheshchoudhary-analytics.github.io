# Certificates

Upload PDF, PNG, JPG, JPEG or WEBP files directly to this folder (not nested folders). Name them clearly, e.g. Power-BI-Certificate.pdf. The portfolio discovers supported files using the public GitHub repository contents API. PDF previews depend on the browser's PDF support; the View certificate button opens the original.

## Optional metadata / offline fallback
Edit manifest.json to list files and add nicer titles or credential information, e.g.:

```json
[{"file":"Power-BI-Certificate.pdf","title":"Your exact certificate title","issuer":"Issuing organization","date":"December 2026","verificationUrl":"https://example.com/credential"}]
```

Use actual values; delete unused fields. If the GitHub API is unavailable, the manifest still displays the entries. Do not include names or credential details you do not want publicly accessible.
