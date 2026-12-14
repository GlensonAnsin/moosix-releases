# Moosix setup guide

Moosix works right after install: 30-second previews, free songs, your own phone music, lyrics, playlists and the sleep timer need no setup.

To hear **full songs through Spotify**, you connect your own Spotify account. This takes about 5 minutes and is free. Nothing is shared with anyone else: your keys stay on your phone.

## What you need

- A phone with the **Spotify app** installed and logged in.
- **Spotify Premium.** Moosix does not play the audio itself. The Spotify app does, and Moosix remote-controls it. Spotify only lets Premium accounts start a chosen song from another app. With a free account Moosix plays 30-second previews instead.

## Steps

1. **Install Moosix.** Open `app-debug.apk` and allow installing from this source when Android asks.
2. On your phone open <https://developer.spotify.com/dashboard> and log in with your own Spotify account. Accept the terms if asked.
3. Tap **Create app**.
4. Fill in:
   - **App name:** anything, for example `My Moosix`
   - **App description:** anything
   - **Redirect URI:** `moosix://spotify-callback` then tap **Add**
   - **Which API/SDKs:** tick **Android**
5. Accept the terms and tap **Save**.
6. Open your new app, then **Settings**.
7. Under **Android packages** add:
   - **Package name:** `com.moosix.app`
   - **SHA-1 fingerprint:** `AB:1E:C5:AE:16:5B:82:CD:89:FB:4B:58:00:C1:17:3A:78:3C:95:71`
8. Copy the **Client ID** shown in Settings.
9. On the same page tap **View client secret** and copy it too. This is the key that lets Moosix search all of Spotify, so the songs it shows are songs it can play. Without it some songs are reported as not found.
10. In Moosix go to **Settings, Your own accounts**. Paste the ID into **Spotify client ID** and the secret into **Spotify client secret**, then tap **Save**. The app restarts.
11. Play a song. The first time, Spotify asks you to allow Moosix. Tap **Agree**.

Use your own client ID and secret, never someone else's. They stay on your phone, so do not share a backup of the app's data. Moosix never needs your Spotify password.

Inside Moosix, Settings has the same guide with tap-to-copy values.

## Optional extras

- **Jamendo** (more free songs): create a free app at <https://devportal.jamendo.com> and paste the client ID.
- **YouTube** (video songs): create an API key in the Google Cloud console with YouTube Data API v3 enabled and paste it.

## If something goes wrong

| Message | Fix |
| --- | --- |
| "Spotify isn't installed" | Install the Spotify app and log in. |
| "Not authorized" | Check the package name and SHA-1 in your dashboard app, then try again. If you built the APK yourself, use the SHA-1 of your own signing key, not the one above. |
| Only 30-second previews play | You need Spotify Premium, and the client ID saved in Moosix. |
| A song says it was not found on Spotify | Save the client secret in Settings (step 9), then search for it again. A "not found" answer is only remembered for an hour. |
| "Spotify is waiting for approval" | Open the Spotify app itself, switch back to Moosix and play a song. Tap **Agree** when Spotify asks. |
| Spotify keeps playing after Moosix closes | Moosix pauses it when you leave normally. If Moosix was force-closed, open Moosix once and it pauses the song. Or pause it in Spotify. |
