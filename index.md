---
title: Runwera
---

# Runwera

Runwera puts your flight on your iPhone Lock Screen and in the Dynamic Island. You don't need an account, a subscription, an API key or a server. You can add a flight and start tracking it right after you install the app.

- [Privacy policy](privacy.html)
- [Support and questions](support.html)
- [Report an issue on GitHub](https://github.com/amolkarnik/runwera-public/issues)

## Add a flight

- You can paste the text of a confirmation email, scan a boarding pass barcode with the camera, or choose a photo of one.
- You can import upcoming flights from Apple Calendar.
- You can type a flight number, and the app will look up the route. You can also pick the airports yourself. The airport and airline lists are built into the app, so picking airports works offline.
- A boarding pass barcode has the date but no departure time. If the app can't find the times, you can enter them yourself.

## Track it on the Lock Screen

- Up to 8 hours before departure, you can start a Live Activity for your flight. It will show the flight, gates, times and progress on your Lock Screen and in the Dynamic Island.
- If you add a flight days ahead, the app will remind you before departure so you can start the Live Activity then.
- You can refresh the Live Activity from the Lock Screen.
- A Live Activity lasts at most 8 hours. For a longer flight, open the app to start a new one.

## Follow the flight in the air

- While the flight is in the air, you can see its position, altitude, speed, heading and estimated arrival on a map. The app will get this from public ADS-B networks (adsb.lol by default, with adsb.fi as the fallback). You need no account, key or setup. The map shows a credit line such as "Positions: adsb.lol (ODbL)", and tapping it opens the flight data credits.
- Over the ocean or in Airplane Mode, the app will estimate the position along the route. The Live Activity will still change from boarding to in the air to landed on its own.

## Optional AirLabs key

If you want scheduled times, delays, terminals, gates and baggage belts filled in automatically, you can add your own free AirLabs API key in Settings. AirLabs also gives backup live positions when the public networks aren't loading. The app will suggest AirLabs only in that case, or as a small hint when gate and delay data is missing, and you can turn the suggestion off in Settings. The key stays in your device's Keychain. Without a key, the app works the same way, and you enter those details yourself or import them.

## Your data

- You don't need an account, and there is no tracking or third-party analytics. The developer does not receive your flights.
- Your flights and settings are saved on your device. If you use iCloud, they will sync between your iPhone and iPad.
- The app does not read your name, booking reference or seat number from a boarding pass or confirmation.

You need iOS 27 or later.

## Flight data credits

- [adsb.lol](https://www.adsb.lol): routes and live positions. adsb.lol data is made available under the [Open Database License (ODbL) 1.0](https://opendatacommons.org/licenses/odbl/1-0/).
- [adsb.fi](https://adsb.fi): live positions when adsb.lol has none.
- [adsbdb](https://www.adsbdb.com): routes for flight numbers. Route data by David Taylor and Jim Mason.
- [AirLabs](https://airlabs.co): schedules, gates, baggage belts and backup positions, only if you add your own key.

Live positions come from volunteers' ADS-B receivers. Coverage has gaps, and positions can be late or missing. Don't use them for navigation or safety.

*Runwera is an independent app. Airline names and codes belong to their owners and are used only to identify flights.*
