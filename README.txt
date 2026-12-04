OSS POS - START HERE
================================

Included files:
- index.html       Main application
- style.css        Design and responsive layout
- app.js           Products, inventory, sales, profit, expenses, reports and language
- manifest.json    Installable app settings
- sw.js            Offline cache / service worker

HOW TO OPEN ON A COMPUTER
1. Extract the ZIP file.
2. For offline/service-worker support, run it from a local web server (not by double-clicking index.html).
3. Easiest: install Visual Studio Code and the "Live Server" extension.
4. Open the extracted folder in VS Code.
5. Right-click index.html -> Open with Live Server.

HOW TO INSTALL ON A PHONE
1. Publish the folder to a secure HTTPS host (for example GitHub Pages or Netlify).
2. Open the website in Safari (iPhone) or Chrome (Android).
3. iPhone: Share -> Add to Home Screen.
4. Android: browser menu -> Install app / Add to Home screen.

IMPORTANT DATA NOTE
This version stores data locally in the browser on each device. It works offline after the first successful load.
It does NOT yet synchronize sales or products automatically between multiple phones/computers.
Use Settings -> Export backup / Import backup to move a backup between devices.
For automatic multi-device cloud sync, connect a database/backend (such as Supabase or Firebase) and configure its credentials.

The app is a working starter POS. Change the sample products and categories from Menu / Settings.
