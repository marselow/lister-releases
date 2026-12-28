# Privacy Policy: Meowl Extension

_Last updated: 2026-12-27_

This page describes what data the **Meowl Extension** (Chrome browser
extension) handles and how it is used.

## What the extension does

Meowl Extension passes your marketplace login from Chrome to the
**Meowl Lister** desktop app installed on your own computer, so you do not
have to copy your session by hand. It works with `eldorado.gg` and, only if
you turn it on, with `u7buy.com`.

It sends nothing to the app until you paste the pairing code shown by it.

It can also copy an encrypted **login code** for Meowl Cloud Delivery, only when
you press **Copy login code**.

## Data handled

The extension handles **authentication information** only:

- **Eldorado:** the cookies of `eldorado.gg` in your browser, which include
  your login session.
- **U7BUY (optional):** a single cookie, `u7CookieConfig`, which holds your
  login session. The extension can read it only after you press **Add** in the
  extension and accept the permission request from Chrome.

The extension does not read web pages, browsing history, messages, payment
information, location, clicks or keystrokes.

## How the data is used

- The login is sent only to the Meowl Lister app on the same computer, through
  a local connection (`127.0.0.1`), and sent again when it changes.
- The app uses it to access your own account on that marketplace, as you.
- When the app renews your U7BUY login, the extension updates that same cookie
  in Chrome so that you stay signed in there.

- When you press **Copy login code**, the extension encrypts your Eldorado login
  cookies on your computer and puts the result on your clipboard. The extension
  does not send it anywhere: you choose where to paste it. Only the Meowl Cloud
  Delivery server can decrypt it, and it uses the login to read your orders and
  answer their buyers for you. You can remove it at any time in the Cloud
  Delivery panel on Discord.

The extension does not send data to our servers or to any other remote server.
The data is not sold, not shared with third parties, not used for advertising
and not used for anything unrelated to linking your stores to Meowl.

## Storage

The extension uses Chrome's local `storage` to keep the pairing code, the
connection status and which stores are turned on. Your login cookies are not
saved in the extension's storage.

## Remote code

The extension does not load or run code from remote sources. All of its code is
included in the published package.

## Permissions

| Permission | Why |
| --- | --- |
| `cookies` | Read your marketplace login, notice when it changes, and keep the U7BUY login up to date in Chrome. |
| Access to `eldorado.gg` | Required by Chrome to read the cookies of that site. |
| Access to `u7buy.com` (optional) | Same, for U7BUY. Requested only when you press **Add**. |
| `storage` | Keep the pairing code, the connection status and which stores are on. |
| `alarms` | Try to connect to the desktop app again when it was closed. |

## Your control

- Turn a store off in the desktop app and the extension stops reading it.
- Remove access to a site at any time in Chrome's extension settings.
- Uninstalling the extension deletes everything it stored.

## Children's data

The extension does not knowingly collect data from children.

## Changes to this policy

This policy may be updated when the extension changes. Updates are published at
this same address.

## Contact

Questions or requests: **quitetemarcelo12@gmail.com**
