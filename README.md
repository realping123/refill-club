The Refill Club — camera site
The Refill Club app as its own web page, so the in-app camera works. (Phones block the camera
inside Google's app page.) It uses the same Apps Script as before for Google Drive and Slack.
One-time setup (about 10 minutes, free)
GitHub: open your launcher repository (or create a new public repository, e.g. `afterstock`).
Add file → Upload files, drag in everything from this folder (`index.html`, `config.js`,
`manifest.webmanifest`, `README.md` and the `icons` folder) → Commit changes.
If your repository already has a `config.js` with your app link in it, you can keep that one.
config.js: open it on GitHub → pencil icon → paste the Apps Script Web app URL
(Deploy → Manage deployments; it ends in `/exec`) between the quotes → Commit changes.
Settings → Pages → Source: Deploy from a branch → Branch: main / (root) → Save.
After a minute or two the site is live at `https://YOUR-USERNAME.github.io/REPOSITORY-NAME/`.
Apps Script: paste that site link into `APP_SITE_URL` in Code.gs, then
Deploy → Manage deployments → pencil → Version: New version → Deploy.
(The deployment must stay "Execute as: Me" and "Who has access: Anyone".)
On each phone
Open the site link. When the phone asks to use the camera, tap Allow.
iPhone (Safari): Share → Add to Home Screen → Add. To stop the camera question every time:
tap aA in the address bar → Website Settings → Camera → Allow.
Android (Chrome): ⋮ → Add to home screen (or Install app).
People who still open the old Google link get a button that brings them to this site when they tap Take photo.
