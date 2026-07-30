# Privacy Policy — VPDive → Google Calendar Sync

_Last updated: June 10, 2026_

VPDive → Google Calendar Sync is a Chrome extension that synchronizes a dive club's VPDive calendar into the user's own Google Calendar.

Application home page: [bavasak.com/vpdive/](https://bavasak.com/vpdive/)

## Data collection

**The developer collects no data.** The extension has no backend server, no analytics, and no tracking. No personal data ever leaves your browser except as described below.

## What the extension accesses and why

| Data | Source | Use |
|------|--------|-----|
| Calendar events (title, date/time, location, description, link) | The VPDive calendar page you open, using your existing VPDive session | Created/updated in the Google Calendar you choose |
| List of your Google calendars (names and IDs, read-only) | Google Calendar API | Lets you pick the destination calendar |
| Google OAuth token | Google (via Chrome's identity API) | Authenticates calls to the Google Calendar API; managed by Chrome, revocable at any time |
| Settings (destination calendar, title prefix, sync window, VPDive source) and sync state | Stored locally via Chrome storage | Remember your preferences and avoid duplicates |

## Where data goes

Event data read from the VPDive page is transmitted **only** to the official Google Calendar API (`www.googleapis.com`) in order to write into **your own** Google Calendar. It is never sent to the developer or to any other third party.

## Google user data — Limited Use

The extension's use of information received from Google APIs adheres to the [Chrome Web Store User Data Policy](https://developer.chrome.com/docs/webstore/program-policies/user-data-faq), including the Limited Use requirements. Google Calendar data is used solely to provide the user-facing calendar synchronization feature, is not transferred to anyone else, and is not used for advertising.

## Data retention and deletion

- Settings and sync state are stored locally in your browser. Removing the extension deletes them.
- Events created in your Google Calendar remain under your control; you can delete them at any time.
- You can revoke the extension's Google access at any time from the popup ("Déconnecter") or at [myaccount.google.com/permissions](https://myaccount.google.com/permissions).

## Contact

For any question about this policy, open an issue at
[github.com/BAVASAK/SyncVpDiveGoogle](https://github.com/BAVASAK/SyncVpDiveGoogle/issues).

---

# Politique de confidentialité (français)

L'extension ne collecte **aucune donnée** : pas de serveur du développeur, pas de statistiques, pas de pistage.

- Les événements lus sur la page VPDive que vous ouvrez sont envoyés **uniquement** vers l'API officielle Google Calendar pour écrire dans **votre propre** agenda.
- La liste de vos agendas Google est lue uniquement pour vous laisser choisir la destination.
- Les réglages (agenda de destination, préfixe, fenêtre de synchronisation, source VPDive) et l'état de synchronisation sont stockés localement dans votre navigateur et supprimés avec l'extension.
- Vous pouvez révoquer l'accès Google à tout moment depuis le popup (« Déconnecter ») ou sur [myaccount.google.com/permissions](https://myaccount.google.com/permissions).

L'utilisation des données issues des API Google respecte les exigences « Limited Use » de la politique Chrome Web Store : ces données servent exclusivement à la synchronisation de calendrier visible par l'utilisateur, ne sont transférées à personne et ne servent jamais à de la publicité.

Contact : [github.com/BAVASAK/SyncVpDiveGoogle/issues](https://github.com/BAVASAK/SyncVpDiveGoogle/issues)
