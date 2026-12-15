RECOVERY90 iPHONE WEB APP

WHAT THIS IS
A standalone-style Progressive Web App (PWA) for iPhone. It tracks daily cannabis and cigarette use, cravings, mood, sleep, symptoms, exercise, money saved, and milestones.

INSTALL ON IPHONE
1. Upload the contents of this folder to a static HTTPS host (for example, a private GitHub Pages site or Netlify site).
2. Open the HTTPS URL in Safari on your iPhone.
3. Tap Share > Add to Home Screen > Add.
4. Open Recovery90 from the Home Screen once while online. The service worker caches the app shell for offline use.
5. Then test by enabling Airplane Mode and reopening it.

IMPORTANT
- HTTPS hosting is required for service workers and reliable offline caching.
- It is not an IPA and does not need Xcode.
- Data is saved in browser localStorage on the device. It is not sent to the hosting provider.
- Export backups regularly. Clearing Safari website data can erase entries.
- A PWA added to the Home Screen may have separate storage from Safari tabs.
- This starter app does not include push notifications. iOS web push requires additional setup and user permission.
- Hosting is needed for initial install and app updates; once cached, the app shell works offline.
