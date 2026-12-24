PANCHAKARMA CLINICAL ASSISTANT — PERSONAL OFFLINE-FIRST PWA

FILES
- index.html: app screen
- style.css: mobile layout
- app.js: encrypted local records, templates, follow-ups, media, backup/restore
- sw.js: offline app shell (requires HTTPS hosting)
- manifest.webmanifest + icon.svg: installable app metadata

CURRENT FEATURES
- OP/IP patient or coded study record
- Modern history and examination
- Ayurveda examination / Dashavidha-style fields and Nidana Panchaka / Samprapti fields
- Panchakarma procedure documentation
- Quick-select findings, favorite options, custom templates
- Daily progress / repeated follow-ups
- Photo and video attachments, including gait/reflex/procedure documentation
- Consent documentation
- Print / Save as PDF using browser print
- AES-GCM encrypted local vault and encrypted media
- Encrypted backup export / restore
- Offline app shell after first load when hosted over HTTPS

IMPORTANT
- This is a personal documentation aid, not a diagnostic or treatment decision system.
- Use coded IDs and only use patient-identifiable data/media with institutional approval and documented consent.
- Keep the passphrase safe. It cannot be recovered.
- Export backups regularly. The app does not automatically sync to cloud.
- Video files use substantial phone storage. Current per-file limit is 80 MB; actual browser storage quota varies.
- For offline installation, host the folder on a stable HTTPS static host (e.g. GitHub Pages) then open in Chrome and choose Add to Home screen / Install app.
- Do not open index.html directly as a content:// file if you need offline service-worker installation; use HTTPS hosting.
