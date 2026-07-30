# Privacy Policy — CRM Helper — Suivi → Calendrier

_Last updated: July 30, 2026_

CRM Helper — Suivi → Calendrier is a Chrome extension that creates or updates Google Calendar events from Talented Closers CRM follow-up tasks on lead pages you open.

Application home page: [bavasak.com/crm-helper-app.html](https://bavasak.com/crm-helper-app.html)

## Data collection

**The developer collects no data.** The extension has no backend server, no analytics, and no tracking. No personal data ever leaves your browser except as described below.

## What the extension accesses and why

| Data | Source | Use |
|------|--------|-----|
| Follow-up task (date/time, type) and lead info (name, phone, email, Meet link) | The Talented Closers CRM lead page you open, using your existing CRM session | Build the calendar event title, description, and optional Google Meet conference |
| Lead page URL and lead ID | The browser address bar and page content | Link the calendar event to the CRM lead and avoid duplicates |
| List of your Google calendars (names and IDs, read-only) | Google Calendar API | Lets you pick the destination calendar |
| Google OAuth token | Google (via Chrome's identity API) | Authenticates calls to the Google Calendar API; managed by Chrome, revocable at any time |
| Settings (default duration, destination calendar) and sync state (lead ID → Google event ID) | Stored locally via Chrome storage | Remember your preferences and update existing events instead of creating duplicates |

## Where data goes

Data read from the CRM lead page is transmitted **only** to the official Google Calendar API (`www.googleapis.com`) in order to write into **your own** Google Calendar. It is never sent to the developer or to any other third party.

## Google user data — Limited Use

The extension's use of information received from Google APIs adheres to the [Chrome Web Store User Data Policy](https://developer.chrome.com/docs/webstore/program-policies/user-data-faq), including the Limited Use requirements. Google Calendar data is used solely to create or update calendar events from CRM follow-up tasks visible to the user, is not transferred to anyone else, and is not used for advertising.

## Data retention and deletion

- Settings and sync state are stored locally in your browser. Removing the extension deletes them.
- Events created in your Google Calendar remain under your control; you can delete them at any time.
- You can revoke the extension's Google access at any time from the popup ("Déconnecter") or at [myaccount.google.com/permissions](https://myaccount.google.com/permissions).

## Contact

For any question about this policy, open an issue at
[github.com/BAVASAK/privacy-policies](https://github.com/BAVASAK/privacy-policies/issues) (subject: CRM Helper).

---

# Politique de confidentialité (français)

CRM Helper — Suivi → Calendrier est une extension Chrome qui crée ou met à jour des événements Google Calendar à partir des tâches de suivi sur les fiches lead Talented Closers que vous ouvrez.

L'extension ne collecte **aucune donnée** : pas de serveur du développeur, pas de statistiques, pas de pistage.

- Les informations lues sur la fiche lead CRM (date de suivi, nom, téléphone, e-mail, lien Meet) sont envoyées **uniquement** vers l'API officielle Google Calendar pour écrire dans **votre propre** agenda.
- La liste de vos agendas Google est lue uniquement pour vous laisser choisir la destination.
- Les réglages (durée par défaut, calendrier de destination) et l'état de synchronisation (identifiant lead → événement Google) sont stockés localement dans votre navigateur et supprimés avec l'extension.
- Vous pouvez révoquer l'accès Google à tout moment depuis le popup (« Déconnecter ») ou sur [myaccount.google.com/permissions](https://myaccount.google.com/permissions).

L'utilisation des données issues des API Google respecte les exigences « Limited Use » de la politique Chrome Web Store : ces données servent exclusivement à la création ou mise à jour d'événements calendrier visibles par l'utilisateur, ne sont transférées à personne et ne servent jamais à de la publicité.

Contact : [github.com/BAVASAK/privacy-policies/issues](https://github.com/BAVASAK/privacy-policies/issues) (objet : CRM Helper).
