# Privacy Policy — Calendar to Google Sheet

_Last updated: September 8, 2026_

Calendar to Google Sheet is a Chrome extension that copies selected fields from a Google Calendar event you open into a Google Sheet you choose.

## Data collection

**The developer collects no data.** The extension has no backend server, no analytics, and no tracking. No personal data is sent to the publisher.

## What the extension accesses and why

| Data | Source | Use |
|------|--------|-----|
| Name, first name, email, phone, Gemini notes link, video link, meeting date | The Google Calendar event you open (page content and/or Calendar API) | Write the mapped columns in your Google Sheet |
| Sheet URL, tab, column mapping, value sources | Your configuration in the extension | Remember how to write on the next sync |
| Google OAuth tokens | Google (via Chrome identity or an account you pick for a Sheet) | Call Calendar (read) and Sheets (write) APIs as you |

## Where data goes

Event fields are transmitted **only** to official Google APIs (`www.googleapis.com`, `oauth2.googleapis.com`) to read the event and write **your** spreadsheet. They are never sent to the developer or to any other third party.

## Google user data — Limited Use

The extension's use of information received from Google APIs adheres to the [Chrome Web Store User Data Policy](https://developer.chrome.com/docs/webstore/program-policies/user-data-faq), including the Limited Use requirements. Calendar and Sheets data is used solely to sync the event the user asked to write, is not transferred to anyone else, and is not used for advertising.

## Data retention and deletion

- Sync configuration is stored locally in Chrome and is deleted when you uninstall the extension.
- Rows written in your Google Sheet remain under your control.
- You can revoke Google access from the popup or at [myaccount.google.com/permissions](https://myaccount.google.com/permissions).

## Contact

Open an issue at [github.com/BAVASAK/privacy-policies](https://github.com/BAVASAK/privacy-policies/issues) (subject: Calendar to Google Sheet).

---

# Politique de confidentialité (français)

Calendar to Google Sheet est une extension Chrome qui copie des champs d’un événement Google Calendar que vous ouvrez vers une Google Sheet que vous choisissez.

L’éditeur **ne collecte aucune donnée** : pas de serveur, pas de statistiques, pas de pistage.

- Nom, prénom, e-mail, téléphone, liens (notes Gemini, visio) et date de RDV sont envoyés **uniquement** vers les API Google officielles pour écrire dans **votre** Sheet.
- L’URL de la Sheet, le mapping des colonnes et les provenances sont stockés localement dans Chrome et supprimés avec l’extension.
- Vous pouvez révoquer l’accès Google depuis le popup ou sur [myaccount.google.com/permissions](https://myaccount.google.com/permissions).

L’utilisation des données Google respecte les exigences « Limited Use » de la Chrome Web Store User Data Policy.

Contact : [github.com/BAVASAK/privacy-policies/issues](https://github.com/BAVASAK/privacy-policies/issues) (objet : Calendar to Google Sheet).
