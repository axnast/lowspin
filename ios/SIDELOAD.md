# Installing Lowspin on one iPhone for free

This uses **Sideloadly**, a free Windows/Mac tool that signs an IPA with your own
Apple ID and installs it over USB. No paid Developer Program is needed. The app
is installed on **one device only**, is not on the App Store, and makes no
network calls itself.

## You need

- The unsigned IPA: `Lowspin-unsigned.ipa` (in the project root, or the artifact
  of the latest "Build unsigned device IPA" run at
  `https://github.com/axnast/lowspin/actions/workflows/ios-ipa.yml`).
- A Windows PC (Windows 10/11 recommended) and a USB cable.
- An iPhone with iOS 17 or later.
- An Apple ID. **Use a spare/free Apple ID if you have one** — you are entering
  its credentials into a third-party signing tool. Sideloadly states the
  credentials are sent only to Apple, but a spare account limits the exposure.
- On Windows, Sideloadly needs the **web versions** of iTunes and iCloud from
  Apple (not the Microsoft Store versions). Sideloadly's site links to them.

## Steps

1. Download Sideloadly from **https://sideloadly.io** (download only from the
   official site) and install it.
2. On the iPhone, go to **Settings → Privacy & Security → Developer Mode** and
   turn it on. The phone will restart. This is required on iOS 16+.
3. Connect the iPhone by USB, unlock it, and tap **Trust This Computer**.
4. Open Sideloadly. Drag `Lowspin-unsigned.ipa` into the IPA field.
5. Enter your Apple ID and click **Start**.
   - Two-factor accounts: enter the verification code Apple sends if asked.
   - If sign-in is rejected, generate an **app-specific password** at
     `https://account.apple.com` → Sign-In and Security → App-Specific
     Passwords, and use that instead of the account password.
6. When Sideloadly reports success, on the iPhone go to
   **Settings → General → VPN & Device Management**, tap your Apple ID under
   Developer App, and tap **Trust**.
7. Open Lowspin from the Home Screen.

## The free-account limits (important)

- The app **stops opening after 7 days**. Open Sideloadly, load the same IPA,
  and sign again with the **same Apple ID** — this overwrites the app but keeps
  your library, playlists, and settings.
- Sideloadly can auto-refresh the app before it expires if the PC is reachable
  over USB or Wi-Fi. Enable that in Sideloadly if you want to avoid doing it
  manually each week.
- A free Apple ID allows at most **3 sideloaded apps** on the device at once,
  and a limited number of new App IDs per week. If you hit that limit, remove
  another sideloaded app or wait a few days.
- Switching to a different Apple ID installs a **second, empty copy** rather
  than updating the first. Keep using the same Apple ID.

## Good to know

- The IPA contains the Lowspin widget extension, so the sleep-timer Live
  Activity / Dynamic Island should be present. Some sideload tools struggle
  with app extensions; if the widget fails to install, tell me and I'll build a
  no-widget variant of the IPA.
- Lowspin itself has no network permissions, no analytics, and no third-party
  dependencies. Network access is only used by Sideloadly to talk to Apple
  when signing.
- Your music stays on the device: use **Files → import folder** in the app to
  grant access to your songs.

## If it fails

| Problem | Fix |
|---|---|
| Device not detected | Unlock the phone, tap Trust, try another cable/port; reinstall the web versions of iTunes and iCloud. |
| "Untrusted Developer" when opening | Settings → General → VPN & Device Management → your Apple ID → Trust. |
| "maximum number of installed apps" | Remove another sideloaded app; free accounts allow 3. |
| Sign-in rejected | Use an app-specific password from `account.apple.com`. |
| App stops opening after a week | Re-sign the same IPA with the same Apple ID. |
