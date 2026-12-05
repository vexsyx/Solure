# Solure Privacy Policy

Effective December 1, 2026

Solure is provided by Vex. This policy explains the personal information involved in using Solure and how you can make privacy requests. Contact us through the Sol's Sniper Discord at https://discord.gg/RPcPUp47YD.

## Information we handle

**Information on your device.** Solure keeps your preferences, saved routes, activity history, logs, and webhook addresses on your computer. If you enable diagnostics, it may also save diagnostic images there. Game detection runs on your device. Solure sends cumulative session statistics to its dashboard service: caught and missed fish, verified earnings, verified and unverified sales, biome and aura counts, NPC arrivals, disconnects, and time running. Linked Discord accounts can view their own statistics. Public pages show combined anonymous totals through the previous UTC day, never individual identities or active-user counts. Daily aggregate statistics are retained until removed manually; session deduplication records are kept for 90 days. Pending statistics snapshots are saved locally until delivered. If you enable remote controls, limited session status and requested Roblox snapshots are also handled by the dashboard as described below. Unrecognized aura and biome identifiers may be reported to improve detection data.

**Service information.** When you open Solure, our service receives a hashed device identifier, your computer name, the app version, and standard connection information such as your IP address and connection times. The computer name is stored alongside the identifier to distinguish your computers, including for device selection by future remote-control features. We use this information to provide the service, check availability, prevent misuse, and manage access.

**Discord information.** Linking a Discord account is optional. If you choose to link, we receive and store your Discord user ID, username, display name, and avatar information. The service associates the account with this device identifier and can recognize other devices linked to the same account across supported apps. A device or account ban can therefore affect those linked devices, globally or for a selected app. We do not receive your Discord password.

**Security signals.** A protected build may report when a debugger is attached. This is an unverified signal, not proof of decompilation. The service keeps a security report containing the app, version, device identifier, any linked Discord IDs, and the time. A notification to the administrator's Discord server may include linked Discord IDs and a private report link, but does not include device IDs. Security reports are kept for up to 30 days.

**Webhook notifications.** If you add a Discord webhook, Solure stores its address on your device and sends the notifications you enable to that Discord destination. Those messages may include fishing results, sales, and session status. Our service does not receive your webhook address.

## How we use and share information

We use service information to operate Solure, maintain access and security, and respond to support requests. We use linked Discord information to identify the account connected to your installation.

Discord receives information when you link your account or enable webhook notifications. Dashboard sign-in requests identity and server-list access. We store returned server names and your server permission flags to build your dashboard server list, refreshed when you sign in again. Discord access and refresh tokens are encrypted in PostgreSQL to verify server-management permissions. Server managers can require all-biome notifications and additional user/role pings for enabled detection webhooks in their own server; these settings cannot grant control of an installation. Solure also obtains public app data, artwork, and update information from GitHub; GitHub may receive standard connection information from those requests. These services handle information under their own privacy policies. The developer may access service records for operation and support.

## Retention and your choices

Information saved on your computer remains there until you delete it. Uninstalling Solure may leave its saved data behind. Service device records, optional Discord links, and access restrictions are currently kept until they are removed manually; there is no automatic deletion schedule for those records.

You can choose not to link Discord, disable webhook notifications, or remove locally saved data. To ask for access to, correction of, or deletion of a service record associated with your device or Discord account, contact us through the Sol's Sniper Discord at https://discord.gg/RPcPUp47YD. Deleting local data does not automatically remove service records.

## Children's privacy

Solure is intended for people aged 13 or older. We do not knowingly collect or maintain service information from children under 13. If we learn that a child under 13 has provided personal information, we will take steps to remove it. Contact us using the address below to report an under-13 account.

## Optional remote controls

Remote controls are off until you enable them in Solure and pair the computer with a signed-in Discord account. The remote service stores your Discord account ID and display name, paired computer name, device credential, limited session status, and command history. Installation credentials, remote access tokens, and recovery codes are stored as hashes in PostgreSQL. Authenticator secrets are encrypted in server storage, and desktop credentials are protected by your Windows account. Dashboard sessions use sealed, HttpOnly cookies. The service does not provide live desktop viewing, arbitrary keyboard or mouse control, or terminal commands.

Commands, results, and snapshots are authenticated and encrypted with a pairing key held by your Windows-protected desktop installation and paired browser. The service retains encrypted payloads and routing metadata, including action types and completion state. Staff access never substitutes for device ownership. If you explicitly authorize Discord bot controls from your paired browser, the desktop pins the bot signing identity and creates a separate encryption key. The bot verifies your Discord identity and can send allowlisted commands only to computers owned by that account. Protected actions request a one-use code in a private modal; replies and requested Roblox snapshots are private. Bot signing and result keys are encrypted in server storage. Losing browser storage requires pairing again. Roblox snapshots are captured only on request from Roblox's own window surface. There is no desktop-capture fallback. Snapshots are held in service memory for up to one minute, are accessible only to the paired account, and are not written to the service database. Remote command history is kept for up to one day; security audit records and revoked remote-control records are kept for up to 30 days. Installation records, account association history, and access restrictions remain until removed manually, including after remote access is revoked, so linked-device bans can be enforced. Pairing codes expire after ten minutes, and dashboard sessions after 12 hours. You can revoke a computer in the dashboard or disable remote controls locally. Optional authenticator protection lets you require a one-use code for selected remote actions; recovery codes are stored as hashes.

## Security and changes

We use encrypted connections for Solure's online services. No method of storage or transmission can guarantee complete security. If this policy changes materially, Solure will ask you to review and accept the updated policy before continuing.

## Contact

Privacy questions and requests: Sol's Sniper Discord at https://discord.gg/RPcPUp47YD.
