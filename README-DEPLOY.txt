AgriStudy Hub — static PWA deployment

DEPLOY
1. Upload the CONTENTS of this folder to a static hosting project (Vercel, Netlify, Cloudflare Pages, or any HTTPS static host).
2. Set the project root/output directory to this folder and deploy. No build command is required.
3. Keep index.html, manifest.webmanifest, sw.js, and the icons folder together at the same path.
4. HTTPS is required for browser installation and service workers.

AUTHENTICATION / ADMIN
- The admin email is prefilled as khamamark20@gmail.com.
- The password is deliberately NOT embedded in the HTML or JavaScript. Create/confirm this user in Supabase Authentication with the password you specified.
- Ensure the Supabase is_admin() database function securely returns true for that authenticated user only. The browser cannot grant itself admin access.
- Never publish a Supabase service_role/secret key in this site. The sb_publishable key in index.html is intended for browser use.
- Do not use a universal shared password for every student. A shared password can be copied and cannot identify or revoke individual users. Use individual accounts or a server-validated invitation/access code instead.

PREVIEW
- PDF, images and text files preview in the site.
- DOCX files use Mammoth.js from jsDelivr and preview in the site. An internet connection is needed for that library.
- Legacy DOC, PPT/PPTX and XLS/XLSX preview is not included in this static version; download those formats to open them.

PWA
- On Android Chrome: open the deployed HTTPS site, use the browser menu, then Install app / Add to Home screen.
- The service worker caches only the app shell. Supabase authentication, materials and uploads still require internet.
- The app remains a web app/PWA, not a native Play Store APK.
