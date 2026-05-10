---
title: Privacy Policy
layout: default
permalink: /privacy.html
---

# Lumen — Privacy Policy

**Last updated: 9 May 2026**

Lumen is a beautiful, ad-free currency converter. We built it
the way we'd want a utility app on our own phones: no accounts,
no tracking, no ads, no surveillance.

This policy explains exactly what data Lumen does and does not
handle. It's short on purpose.

---

## TL;DR

* **No accounts.** You never sign up or sign in.
* **No tracking SDKs.** No analytics, no ad networks, no
  fingerprinting libraries.
* **No personal data leaves your phone.** Your home currency,
  favorites, theme preference, and any conversion you've done
  are stored only on this device.
* **The only outbound network requests are to fetch exchange
  rates** from public APIs (Frankfurter and a jsDelivr-hosted
  currency database). Those requests do not include any
  identifier we can tie back to you.

---

## What Lumen stores on your device

The following are kept locally, in app-private storage:

* Your **home currency** and the last currency pair you
  converted.
* Your **watchlist** (currencies you starred).
* Your **theme**, **accent color**, and **backdrop** preferences.
* A small history of recently-picked currencies, used to surface
  recents at the top of the picker.

This data never leaves your device unless you (or your phone)
choose to back it up — see "Cloud backup" below.

## What Lumen sends over the network

Lumen makes outbound HTTP requests to two public APIs to fetch
exchange rates:

* **api.frankfurter.dev** — historical European Central Bank
  reference rates, used by the History / chart screen.
* **cdn.jsdelivr.net** (the
  `@fawazahmed0/currency-api` dataset) — current rates for
  the wider currency catalogue.

These requests carry no account identifier, no device ID, no
location, and no personal data. They contain only the currency
codes you've selected (for example, `USD` and `INR`) and a
generic `User-Agent` string identifying the app.

## Location

Lumen can use your device's location for two things, both
optional and both processed entirely on your device:

* Picking a city backdrop that matches roughly where you are.
* Suggesting a home currency for the country you're in.

The reverse-geocoding step that turns coordinates into a city
or country name happens on-device using Android's built-in
geocoder. **Your coordinates are never transmitted off your
phone.** If you decline the location permission, Lumen falls
back to a default city backdrop and asks you to pick a home
currency yourself.

## Permissions Lumen requests

* **Location** (optional) — see above.
* **Internet** — to fetch exchange rates.

Lumen does not request access to contacts, photos, microphone,
camera, calendar, or any other sensitive permission.

## Cloud backup

Android's system-level Auto Backup may include Lumen's saved
preferences (home currency, watchlist, theme) in your Google
account backup. This backup is encrypted and is between you,
your device, and Google — Lumen has no visibility into it. You
can disable this for Lumen specifically in your Android Settings
under **System → Backup**.

## Children's privacy

Lumen is a general-audience utility app and is not directed at
children under 13. We do not knowingly collect any data from
anyone, including children.

## Changes to this policy

If we update this policy, the **Last updated** date at the top
will change and the new version will replace this one at the
same URL. Substantive changes (e.g. introducing a new outbound
data flow) will also be called out in the app's release notes.

## Contact

Questions about this policy or about Lumen's data handling:
**animeshmeher@gmail.com**

---

*Lumen is built and maintained by Animesh Meher.*
