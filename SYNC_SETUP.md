# Turning on Google sign-in and Drive sync

Wanderly syncs without any server of its own. After sign-in, the browser talks straight to Google Drive and keeps one small file (`wanderly-sync.json`) in the app's hidden "appDataFolder" in the signed-in person's own Drive. Wanderly can only see that one folder, not the rest of their Drive.

The button stays hidden until you add a Google OAuth client ID. This takes about 10 minutes and costs nothing.

1. Go to https://console.cloud.google.com and create a project (for example "Wanderly").
2. APIs & Services > Library > search "Google Drive API" > Enable.
3. APIs & Services > OAuth consent screen (Google Auth Platform):
   - User type: External. Add the app name, your support email and your email as developer contact.
   - Scopes: add `.../auth/drive.appdata` (plus the default openid, email and profile).
   - While the app is in "Testing", only emails listed under Test users can sign in. Click "Publish app" when you want everyone to be able to. Google lists drive.appdata as a non-sensitive scope, so publishing should not need a verification review; the consent screen will tell you if that is not the case for your project.
4. APIs & Services > Credentials > Create credentials > OAuth client ID:
   - Application type: Web application.
   - Authorised JavaScript origins: `https://wanderly-trips.vercel.app` (and `http://localhost:3000` if you test locally). No redirect URI is needed.
5. Copy the Client ID (it ends in `.apps.googleusercontent.com`) and paste it into `index.html`:

   `<meta name="google-client-id" content="PASTE_CLIENT_ID_HERE">`

   A client ID is public by design, so it is safe to commit. Never put a client secret in this app; it does not use one.
6. Deploy. A "Sign in with Google" button appears at the top right.

## How it behaves
- Changes are saved on the device first, then pushed to Drive a couple of seconds later.
- When you open Wanderly on another device and sign in, it pulls the newest copy. If both devices changed things, the newer copy wins, except that saved trips from both are kept.
- Google access tokens last about an hour and, without a server, cannot be silently renewed. After that the button says "reconnect" and one tap restores sync. Changes made meanwhile stay on the device and are sent when you reconnect.
- People can remove the synced file from the account panel ("Delete synced copy") or revoke access any time at https://myaccount.google.com/permissions.
