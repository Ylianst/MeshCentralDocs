# Mesh Agent for iOS

Mesh Agent connects your iPhone or iPad to your MeshCentral server for screen
sharing, file operations, and push-based login approval. Screen sharing requires
the device user's approval and the iOS screen broadcast controls. It does not
allow unattended remote control of the iPhone or iPad.

## Install and pair

You need an iPhone running iOS 15 or later, or an iPad running iPadOS 15 or later,
and a MeshCentral server the device can reach.

### Use a MeshCentral invitation

Use Mesh Agent 1.0.6 or later with a MeshCentral server that includes
[iPhone and iPad invitations][ios-invitations].

1. In MeshCentral, open the target device group's **Invite** dialog and select
   the iOS MeshAgent option. Send the HTTPS invitation to the intended recipient.
2. On the iPhone or iPad, open the invitation and install
   [Mesh Agent from the App Store][app-store] if needed.
3. Return to the invitation, tap **Open MeshAgent**, then check and confirm the
   server in the app.
4. Check that the device appears connected in MeshCentral.

The invitation also offers a QR code and **Copy Pairing String** as alternatives
to opening the app directly. Treat invitation links, QR codes, and pairing
strings as sensitive. Share them only with their intended recipients.

### Pair by QR code

Use this method if your server does not offer iPhone and iPad invitations, or if
you prefer to scan a code.

1. Install [Mesh Agent from the App Store][app-store].
2. Sign in to MeshCentral and open the device group where you want to add the device.
3. Select **Add Agent**, then **Mobile Device**, to display the pairing QR code.
4. Open Mesh Agent on the device and scan the QR code. Allow camera access if prompted.
5. Check that the device appears connected in MeshCentral.

Mesh Agent 1.0.3 and later connect directly to MeshCentral. The app no longer
requires a VPN of its own. Your device still needs network access to the server.

If **Mobile Device** is missing, ask your administrator whether the server is
running in [LAN-only mode][mobile-option]. That mode hides the option. Do not
change the server's network mode without reviewing your deployment requirements.

## Device name and information

In Mesh Agent 1.0.6 and later, choose a device name on first launch or edit it
in **Settings**, unless your organisation manages the name. **Settings** also
shows the device model, battery status, memory, and storage. The app shares
this device information with your MeshCentral server when you connect.

After a dropped connection, the app shows when it is trying to reconnect.

## Screen sharing and file transfers

When MeshCentral requests screen sharing, approve the request on your device
and start the iOS screen broadcast when prompted. In version 1.0.3 and later,
broadcasts can continue while you switch apps or return to the Home Screen.
Use the iOS broadcast controls to stop sharing. In the app's session list, swipe
left on a request to decline it or on an active session to disconnect.

In Mesh Agent 1.0.7, tap **Start Screen Sharing** on the pending desktop
request to open the iOS broadcast picker. Tap **Start Broadcast** in the picker
and wait for the countdown. For help, expand **How to share your screen** below
the request. Swipe between the three illustrated steps or use the navigation
buttons.

Use the file session in a supported MeshCentral client for uploads and downloads.
If transfers fail or file dates look wrong in the web interface, update Mesh Agent
to 1.0.5 or later before troubleshooting.

### Configure the iOS screen-sharing wait

On MeshCentral servers with the iOS screen-sharing wait feature, the standard
desktop relay gives the user 60 seconds to start the broadcast. The web
interface shows **Waiting for the user to start screen sharing** with a
**Cancel** button. Mesh Agent 1.0.7 clears the pending request on the device
when the operator cancels or the wait expires. Earlier app versions can use
the longer wait. If an earlier version still shows an expired request,
decline it before trying again.

To change the wait, merge `iosDesktopHoldSeconds` into your server's
`config.json`. A domain value overrides the server-wide value for that
tenant. Valid values are whole numbers from 15 to 300. If neither setting
is supplied, the wait is 60 seconds.

```json
{
  "settings": {
    "iosDesktopHoldSeconds": 60
  },
  "domains": {
    "field-support": {
      "iosDesktopHoldSeconds": 90
    }
  }
}
```

In this example, `field-support` has a 90-second wait and other domains
inherit 60 seconds. Restart MeshCentral after changing the configuration.

## Push notifications and two-factor authentication

Version 1.0.2 added push-based login approval. Allow notifications on your
device. When a MeshCentral login prompt arrives, check the username and approve
only requests you initiated. Deny unexpected requests.

### Configure the Firebase push relay

Check your server’s existing `firebase` settings before adding a relay.
MeshCentral uses a configured Firebase service account in preference to
`firebaserelay`. Legacy `senderid` and `serverkey` settings disable Firebase
push notifications and prevent the relay from loading.

Merge this top-level `firebaserelay` block into your MeshCentral server's
`config.json`. Keep your existing settings; do not replace the entire file.

```json
{
  "firebaserelay": {
    "url": "https://alt.meshcentral.co.uk/firebaserelay.aspx"
  }
}
```

This relay URL is from the 1.0.2 [App Store release notes][release-history].
Restart MeshCentral after saving the configuration and test that the device receives a login approval notification.
See the [setup video][relay-video] for a walkthrough. This relay is configured
on the server, not in the app's MDM configuration.

## Deploy with MDM

| App property | Value |
| --- | --- |
| Name | Mesh Agent |
| App Store ID | `6757406184` |
| Bundle identifier | `com.thedevryan.meshagent.ios` |

Add Mesh Agent to your MDM app catalogue, using Apps and Books in Apple Business
Manager if applicable. Assign it as a managed app to a pilot group.

Mesh Agent 1.0.6 and later can use managed app configuration to set and lock the
server connection, device name, and session settings. Enter the keys with the
types shown below. The values in the example are not defaults.

| Key | Type | What it configures |
| --- | --- | --- |
| `ConnectionString` | String | The MeshCentral pairing string for the intended server and device group. |
| `DeviceName` | String | The name shown for the device. |
| `AutoConnect` | Boolean | Whether the app connects automatically. |
| `AutoAcceptSessions` | Boolean | Whether the app automatically accepts incoming session requests. |
| `AllowScreenSessions` | Boolean | Whether the app allows screen sharing sessions. |
| `AllowFileSessions` | Boolean | Whether the app allows file sessions. |
| `ShowScreenSharingGuideOnLaunch` | Boolean | Shows the full-screen screen-sharing guide at launch when set to `true`. Available in Mesh Agent 1.0.7 and later. Defaults to `false`. |

Example managed app configuration dictionary:

```xml
<dict>
    <key>ConnectionString</key>
    <string>mc://mesh.example.com:8443,SERVER_CERTIFICATE_PIN,DEVICE_GROUP_ID</string>
    <key>DeviceName</key>
    <string>Field iPhone 01</string>
    <key>AutoConnect</key>
    <true/>
    <key>AutoAcceptSessions</key>
    <false/>
    <key>AllowScreenSessions</key>
    <true/>
    <key>AllowFileSessions</key>
    <true/>
    <key>ShowScreenSharingGuideOnLaunch</key>
    <true/>
</dict>
```

Replace the entire example `ConnectionString` with the real pairing string from
your MeshCentral invitation. Do not share the real value publicly. Keep
`AutoAcceptSessions` off if your organisation requires manual approval. These
settings do not remove iOS screen broadcast requirements.

With `ShowScreenSharingGuideOnLaunch` set to `true`, users can learn the
steps on a fresh launch before a support session is requested. The guide
appears when screen sharing is allowed and can be dismissed. An incoming
screen-share request closes it so the user can respond. Set the key to
`false` or omit it to keep the guide available on demand below pending
requests.

Verify that the app connects to the intended server and device group, shows the
managed name, and applies the session and launch guide settings on a test
device before deploying more widely.

## Troubleshooting

Update Mesh Agent and check that the device can reach the server before
collecting diagnostics.

| Symptom | What to check |
| --- | --- |
| Pairing fails | Camera permission, the selected device group's QR code, and server reachability. |
| Connection fails | The server address, network access, certificate validity, and any error code. |
| Notifications do not arrive | iOS notification permission and the server's push relay configuration. |
| Screen sharing fails | Whether the request was approved, whether the iOS broadcast is active, and any error code. |
| File operations fail | The app version, whether your MeshCentral client supports the operation, and whether the session is still connected. |

### Error codes

Use this reference to look up a code displayed by the app or its screen-sharing
extension.

| App message | Meaning |
| --- | --- |
| Error Code 1 | No pending screen-sharing request was available when the broadcast started. |
| Error Code 2 | iOS could not start screen capture. |
| Error Code 3 | The session tunnel failed or closed before setup completed. |
| Error Code 4 | An established session tunnel disconnected unexpectedly. |
| Error Code 5 | The TLS connection failed, for example because of a certificate trust or compatibility issue. |
| Error Code 6 | The MeshCentral authentication handshake failed. |
| Error Code 7 | The agent did not finish connecting or authenticating before its timeout. |
| Error Code 8 | Screen sharing or file sessions are disabled in the app settings. |
| Error Code 9 | The agent connection failed or closed, or the configured server address was invalid. |
| Error Code 10 | iOS screen capture was unavailable or busy. |
| Error Code 11 | iOS screen capture permission was denied. |

### Reporting an issue

Use the [MeshCentral issue tracker][issues]. Include the exact error code, your
Mesh Agent and iOS or iPadOS versions, and what you were doing when the error
appeared. If known, include the MeshCentral server version. The device model,
steps to reproduce, and expected and observed behaviour can also help.

You can attach the app's [encrypted support log export](#export-support-logs)
to a public GitHub issue. Remove pairing links and tokens from any log excerpts
you paste, and redact credentials and other sensitive details from issue text,
screenshots, or unencrypted attachments.

### Export support logs

Version 1.0.5 added encrypted log exports for connection, screen sharing, and
file transfer diagnostics.

1. Open **Settings** in Mesh Agent.
2. In 1.0.6 and later, tap **App Version** five times. In 1.0.5, tap **Device Name** five times.
3. Select the support log export option, then save or share the encrypted file.

You can attach the encrypted file to a public GitHub issue as exported.
Do not post decrypted logs.

## Release history

Versions 1.0.0 through 1.0.6 are summarised from the
[App Store version history][release-history].

### 1.0.7

- Completely redesigned the app with a new home screen, clearer connection
  status, and updated settings.
- Added a step-by-step guide for starting a screen share. **Start Screen
  Sharing** opens the native iOS broadcast picker.
- Expanded managed app configuration (MDM) with
  `ShowScreenSharingGuideOnLaunch` so organisations can show the guide at launch.
- Added in-app update checks.
- Improved support logs and added a local network permission check to help
  troubleshoot connection issues.
- Clear pending screen-share requests when an updated MeshCentral server
  reports cancellation or expiry.

### 1.0.6 (12 December 2026)

- Choose a device name on first launch and edit it in **Settings** if unmanaged.
- View the exact iPhone or iPad model, battery status, memory, and storage in
  **Settings**. The app shares this device information with MeshCentral when it connects.
- See when Mesh Agent is reconnecting after a dropped connection.
- Share encrypted support logs with more detail about connection issues.
- Use MDM to configure and lock the server connection, device name, and session settings.
- Fixed how MeshCentral displays accents, curly apostrophes, and emoji in device names.

See [Install and pair](#install-and-pair) for HTTPS invitation support and
[Export support logs](#export-support-logs) for the five-tap shortcut.

### 1.0.5 (30 November 2026)

- Improved uploads and downloads via MeshCentral.
- Fixed file renaming and folder creation from supported MeshCentral clients,
  and corrected file timestamps in the web interface.
- Fixed downloads appearing as additional sessions on the iPhone.
- Added encrypted support log exports for connectivity, screen sharing, and file transfers.

### 1.0.4 (25 November 2026)

- Tightened server identity and certificate validation for screen sharing and file transfers.
- Fixed the connection indicator during screen sharing when **Auto Connect** is off.
- Made alerts and device diagnostics available during broadcasts from the Home
  Screen or another app.
- Added numeric error codes for connection and screen sharing problems and removed
  pairing URLs and push tokens from diagnostic logs.

### 1.0.3 (23 November 2026)

- Replaced the app's VPN dependency with a direct MeshCentral connection.
- Kept broadcasts running when switching apps or returning to the Home Screen.
- Improved video streaming and fixed blank video when starting a subsequent share.
- Reconnected to MeshCentral and refreshed the connection status after screen sharing.
- Added a left-swipe action to decline or disconnect a session.

### 1.0.2 (20 January 2026)

- Added push notifications for two-factor authentication. Login prompts show the
  username and let the user approve or deny the request.
- Added visible alignment guides and shading around the QR scanner's scan area.
- Improved foreground and background state reporting and notification handling.

### 1.0.1 (17 January 2026)

- Improved locked-device alerts and background notifications for desktop and file requests.
- Fixed cleanup of desktop sessions ended by the server and improved live session-list updates.
- Made screen sharing permission checks more reliable and clarified why requests were blocked.
- Improved background connectivity and network extension stability.

### 1.0.0 (14 January 2026)

- Initial App Store release. Apple lists no separate patch notes for this version.

[app-store]: https://apps.apple.com/gb/app/mesh-agent/id6757406184
[release-history]: https://apps.apple.com/gb/app/mesh-agent/id6757406184
[relay-video]: https://youtu.be/luLZKcma9l0
[issues]: https://github.com/Ylianst/MeshCentral/issues
