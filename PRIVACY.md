# Tempo privacy policy

*Last updated: 7 December 2026*

Tempo is an unofficial interface for the VOCO student portal (Chrome extension and Android app). It is not made by or affiliated with VOCO.

## Your VOCO portal data

Your timetable, grades, homework, absences and the rest of your portal data are read from the VOCO portal **inside your own browser or app**, using your existing VOCO login, and are shown to you there. Tempo never sends this data to Tempo's server or to anyone else. Tempo does not see or store your VOCO password: you sign in on VOCO's own page.

## Stored on your device

Settings (language, theme, start page), favourites, your own tasks, which homework you ticked off, and, if you have a Tempo account, the login token and the signed Pro statement. This stays in your browser's or app's local storage. Removing the extension or app deletes it.

## Tempo account (optional, needed only for Pro)

If you create a Tempo account, Tempo's server stores:

| Data | Why | How long |
|---|---|---|
| Email address | Log in, match your payment, contact you about your account | Until the account is deleted |
| Password, **hashed** with a salt (never the password itself) | Log in | Until the account is deleted |
| Pro status and paid-until date | Unlock Pro | Until the account is deleted |
| Time of your last sign-in or app start | Admin overview, finding unused accounts | Until the account is deleted |
| Login sessions (a hash of a random token) | Keep you signed in | Up to 1 year, or until you log out |
| Password-reset code (hashed) | Reset a forgotten password | 15 minutes |

## Payments

Payments are handled by **Polar** (polar.sh), which acts as the merchant of record. Polar receives your email address and payment details and handles tax. Tempo never sees your card number. Polar's privacy policy applies to that data.

## Feedback

If you send feedback or a password-reset request from the app, the server stores the text you wrote, the type, the time, an optional contact email you typed, and a **hash of a random install id** (used only to limit how many messages one install can send per hour). The operator reads it in an admin page and may receive a copy by email through a Google Apps Script. Feedback is deleted automatically after 90 days.

## Infrastructure

The server runs on **Cloudflare** (Workers and D1 database). Cloudflare processes requests, including IP addresses, as an infrastructure provider. If password-reset emails are switched on, **Resend** sends them and receives the recipient address.

## What Tempo does not do

No advertising, no tracking or analytics, no selling or sharing of data, no use of your data for anything other than what is listed above.

## Your rights

You can see, correct or delete your data. To delete your Tempo account yourself, use **Delete account** in the Pro sheet (it also cancels a running subscription). Or write to the contact address above and your data will be deleted. You may also complain to the Estonian Data Protection Inspectorate (Andmekaitse Inspektsioon, aki.ee).

## Changes

If this policy changes, the date above changes. Material changes will be announced in the extension's release notes.
