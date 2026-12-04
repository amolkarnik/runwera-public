---
title: Privacy Policy, Runwera
---

# Privacy Policy for Runwera

**Last Updated:** December 2026

Runwera is an independent flight tracker for iPhone and iPad, developed by Amol Karnik. The developer does not collect or receive your flights or any other data from the app. The app has no developer server, no account, no analytics and no tracking.

To look up routes and follow a flight in the air, the app will contact public flight data services directly from your device. This page describes what the app sends to each one, and what it keeps on your device.

## 1. Flight data services

When you look up a flight or the app refreshes it, the app will send requests from your device to these services:

| Service | What the app sends | Why |
|---|---|---|
| adsbdb (api.adsbdb.com) | The flight's callsign, for example BAW212 | To find the route for a flight number |
| adsb.lol (api.adsb.lol) | The flight's callsign | To find the route, and the aircraft's live position |
| hexdb.io | The aircraft's ICAO address, a six-character code for the aircraft | To find the route |
| airplanes.live (api.airplanes.live) | The callsign or aircraft address | To get the aircraft's live position |
| adsb.fi (opendata.adsb.fi) | The callsign or aircraft address | To get the aircraft's live position |

Around departure time, the app can also ask the position services which aircraft are near your departure airport, so it can find your flight before its callsign shows up. That request contains the airport's location. It does not contain your own location, and the app does not use your device's location.

These services are run by other people and have their own privacy policies. Like any website, they receive your device's IP address with each request. The requests do not contain your name, booking reference, seat or anything else about you.

## 2. AirLabs (optional)

If you add your own AirLabs API key in **Settings > AirLabs schedule and gate lookup**, the app will also send the flight number and your key to AirLabs (airlabs.co) to get scheduled times, delays, terminals, gates and baggage belts. AirLabs has its own privacy policy and terms. If you don't add a key, the app will not contact AirLabs.

The key is stored in your device's Keychain, on that device only. It is not synced through iCloud and is not included in iCloud or device backups that you restore to another device.

## 3. Boarding passes, photos, pasted text and Calendar

- **Camera and photos:** When you choose **Scan Pass or Photo**, the app will ask for camera access. It will read the boarding pass barcode or the text in the photo on your device, using Apple's VisionKit and Vision frameworks. The photo is not saved or sent anywhere.
- **What the app reads from a boarding pass:** the flight number, date and airports. The app does not read your name, booking reference or seat number from a boarding pass.
- **Pasted text:** The app will read your clipboard only when you tap **Paste Text**. It will look for the flight number, date, airports, times, terminals and gates in that text on your device.
- **Calendar:** When you choose **From Calendar**, the app will ask for access to your calendars. It will read your upcoming events on your device to find flights, and show you what it found before you add anything. It does not change your calendars or send event details anywhere.

## 4. Storage and iCloud sync

Your flights and settings are stored on your device. A flight can include its flight number, date, airports, scheduled times, terminals, gates, the label you give it and the aircraft details the app looked up.

If you are signed in to iCloud, your flights and settings will sync between your own devices through Apple's iCloud Key-Value storage. The developer has no access to your iCloud account.

The app keeps your past flights for 30 days after they land, then removes them.

## 5. Notifications and Live Activities

If you turn on the pre-departure reminder, the app will schedule the reminder on your device. The app does not use push notifications from a server.

Live Activities run on your device and show the flight number, airports, times, terminals, gates, baggage belt and the flight's progress on your Lock Screen and in the Dynamic Island. Anyone who can see your Lock Screen can see them. They do not show your name, booking reference or seat.

## 6. Maps

The flight map uses Apple's MapKit. Apple loads the map for the area you are looking at, under Apple's privacy policy.

## 7. Diagnostics

The app does not include third-party analytics, advertising or tracking SDKs. Crash reports and diagnostics that Apple collects follow your device settings and Apple's policies.

## 8. Third-party links

When you open a link to AirLabs, the support site or the developer's repository, you leave the app for an external service with its own privacy policy.

## 9. Changes to this policy

If a future version changes what the app sends or stores, this page will be updated before that version is released, and the date at the top will change.

## 10. Contact

- **Developer:** Amol Karnik
- **Email:** amol.m.karnik@gmail.com
- **Support:** https://amolkarnik.github.io/runwera-public/support
- **Website:** https://amolkarnik.github.io/runwera-public/
