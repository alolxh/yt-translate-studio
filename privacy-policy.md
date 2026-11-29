---
title: Privacy Policy — YT Translate Studio
---

# Privacy Policy — YT Translate Studio

_Last updated: 30 November 2026_
_Contact: lexuanhieu@gmail.com_

YT Translate Studio is a browser extension for Google Chrome that helps YouTube
creators translate the titles, descriptions and subtitles (captions) of their
own videos into multiple languages, directly inside YouTube Studio.

This policy describes what data the extension accesses, why, and what happens
to it. It is written to match the actual behavior of the extension and its
companion components.

## 1. Google account data and OAuth scopes

When you sign in, Google asks you to grant the extension the following
permissions (OAuth scopes):

| Scope | Why the extension needs it |
|---|---|
| `https://www.googleapis.com/auth/youtube.force-ssl` | To read and update **your own** videos' titles, descriptions and subtitle tracks through the official YouTube Data API v3: listing your channels and videos, reading existing localizations and caption tracks, writing translated titles/descriptions, and inserting or deleting translated caption tracks that you request. |
| `https://www.googleapis.com/auth/userinfo.email` | To read the email address of the signed-in Google account. The email is used only as your identity for license/approval checks (see section 4) and to show you which account is signed in. |

Sign-in is handled entirely by Google through Chrome's identity API. The
extension never sees or stores your Google password.

**Access tokens.** The access token issued by Google is held by the browser
(Chrome identity API / the extension's local storage on your device) and is
used only to call Google APIs on your behalf, against your own channels. The
token is not sold, shared, or sent anywhere except as described in section 3.

## 2. Your YouTube content

The extension reads — and, only when you explicitly ask it to, writes — the
following data of videos you select: video titles, descriptions, subtitle
(caption) tracks, and basic channel/video metadata. All reads and writes go
through the official YouTube Data API v3 with your authorization. The
extension does not access videos of channels you do not own or manage, and
does not download or keep copies of your videos.

## 3. Optional local subtitle server (runs on your own computer)

Some subtitle features use an optional companion program (the "subtitle
server") that **you install and run on your own computer**. When the extension
needs that server to write subtitles to your channel, it attaches your current
Google access token to that single request so the server can perform the call
for you. **The subtitle server does not store your token** — it uses the
token for that request only and discards it. Communication between the
extension and this server happens only on your own machine (127.0.0.1 /
localhost). Subtitle files the server saves are stored in folders on your
computer, under your control.

## 4. License server (approval and plan management)

To manage approvals and subscription plans, the extension contacts a license
server operated by the developer (a Google Apps Script web app backed by a
Google Sheet). It sends and the server stores:

- your **email address** (or a license key you enter instead),
- a random **installation ID** generated on your device,
- the **extension version**,
- your **approval status and plan** (e.g. guest / approved, plan limits),
- if you submit a registration request: the plan length, number of machines
  and channels you request, and an optional note you write.

No video content, titles, descriptions or subtitles are ever sent to the
license server. License records are kept while your access is active so the
extension can check your status; see section 8 for deletion.

## 5. Translation providers (chosen by you)

The text you choose to translate (titles, descriptions, subtitle text) is sent
to the translation provider **you select or configure** — for example Google
Translate, MyMemory, DeepL, Google Cloud Translation, or a translation server
running on your own computer — solely to produce the translation you
requested. Translation API keys you enter are stored only in your browser's
extension storage on your device and are never sent to the developer.

## 6. What we do NOT do

- We do not sell or rent your personal data to third parties.
- We do not share your Google account data with anyone, except the services
  described above acting on your instruction.
- We do not use your data for advertising, profiling, or creditworthiness
  purposes.
- We do not collect data from people who do not use the extension.

## 7. Data protection and security measures

We protect the data described above — including the sensitive data accessed
through the `youtube.force-ssl` scope — with the following mechanisms:

- **Encryption in transit.** Every call the extension makes — to Google APIs
  (YouTube Data API v3, the Chrome identity service), to the translation
  provider you choose, and to the license server — travels over HTTPS/TLS.
  No Google user data is ever transmitted over an unencrypted connection.
- **Tokens stay on your device.** OAuth access and refresh tokens are stored
  only in Chrome's extension storage (`chrome.storage.local`) on your own
  computer, under your browser profile. They are never sent to, logged by,
  or stored on any server operated by the developer. The single exception is
  the optional local subtitle server described in section 3: the token is
  passed to that program over the loopback interface (127.0.0.1) of your own
  machine for one request at a time; the server does not persist or log it.
- **No developer-side storage of your YouTube content.** Titles, descriptions
  and caption tracks are processed inside your browser and exchanged directly
  between your browser and Google/YouTube and the translation provider you
  selected. The developer operates no database or cloud storage containing
  your videos, titles, descriptions or subtitles.
- **Local subtitle server hardening.** The optional subtitle server listens
  only on 127.0.0.1 (it is not reachable from the network), accepts requests
  only from this extension's browser origin, and stores subtitle files only
  in folders on your own computer.
- **License server access control.** The license record listed in section 4
  is the only user data held on the developer's side. It is stored in a
  Google Sheet accessible only from the developer's own Google account, is
  reached only over HTTPS, and is used solely for approval and plan checks.
- **API keys stay local.** Any translation-provider API key you enter is
  stored only in the extension's local storage on your device and is sent
  only to that provider when you run a translation.
- **Minimization and revocation.** The extension requests only the two scopes
  listed in section 1. You can revoke them at any time as described in
  section 8; uninstalling the extension deletes its local storage, including
  tokens and keys.
- **Security contact.** To report a security or data-protection concern, or
  to request deletion of your license record, contact lexuanhieu@gmail.com.

## 8. Revoking access and deleting your data

- **Revoke access at any time:** visit
  https://myaccount.google.com/permissions and remove YT Translate Studio.
  This immediately stops the extension from accessing your Google account.
- **Local data:** your settings, drafts, queues and API keys are stored in
  your browser and are removed when you uninstall the extension or clear its
  storage.
- **License records:** to request deletion of your license record (email,
  installation IDs, plan and registration data), contact us at
  lexuanhieu@gmail.com. We will delete the record and confirm by email.

## 9. YouTube API Services — Limited Use disclosure

YT Translate Studio uses YouTube API Services. By using the extension you
also agree to the YouTube Terms of Service (https://www.youtube.com/t/terms),
and your use of Google services is covered by the Google Privacy Policy
(https://policies.google.com/privacy).

The extension's use and transfer of information received from Google APIs
adheres to the Google API Services User Data Policy, including the Limited
Use requirements: data obtained through Google APIs is used only to provide
the user-facing features described in this policy, is not transferred to
others except as necessary to provide those features, is not used for
advertising, and is not read by humans except with your consent, for security
purposes, or as required by law.

## 10. Changes to this policy

We may update this policy. The current version will always be available at
this address, with a new "last updated" date.

---
