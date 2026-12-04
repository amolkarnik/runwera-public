---
title: Support, Runwera
---

# Support and questions

If you need help with Runwera, or you want to report a problem or ask for a feature, you can [open an issue on GitHub](https://github.com/amolkarnik/runwera-public/issues).

If you're reporting a problem, please include:

- your device and its iOS version (for example, iPhone 17 Pro on iOS 27);
- the app version, which you can find in Settings;
- the flight number and date, if the problem is with one flight;
- the steps that lead to the problem;
- what you expected to happen, and what happened.

## Questions

### Do I need an account, a subscription or an API key?

No. You don't need an account, a sign-in, a subscription or an API key. You can add a flight and start a Live Activity right after you install the app. An AirLabs key is optional (see below).

### How do I add a flight?

1. Tap **+** to open **Add Flight**.
2. Choose how to add it:
   - **Paste Text**: copy your confirmation email or itinerary first, then tap it.
   - **Scan Pass or Photo**: scan the barcode on your boarding pass, or choose a photo of it.
   - **From Calendar**: pick from the flights the app finds in your upcoming calendar events.
   - Or type the flight number. The app will look up the route, and you can also pick the airports yourself.
3. Check the details, add the departure and arrival times if they are missing, and save.

A boarding pass barcode has the date but no times. If the app can't find the times, you can enter them yourself.

### How do I start a Live Activity?

Up to 8 hours before departure, tap the Live Activity button on the flight's card, or open the flight and tap **Start Live Activity**. You can also use the **Start Flight Live Activity** action in Shortcuts.

If you add a flight days ahead, the pre-departure reminder will tell you when to start it. You can change the reminder time in **Settings**.

### Why did my Live Activity end before the flight landed?

iOS ends a Live Activity after at most 8 hours. For a longer flight, open the app to start a new one.

### Why don't I see the plane's live position?

The live position comes from public ADS-B networks run by volunteers. The plane shows up once a nearby receiver picks up its signal, usually shortly before or after takeoff. Over the ocean there are few receivers, so the app will estimate the position along the route until the plane is picked up again. The same happens in Airplane Mode.

### What does the AirLabs key add?

With your own AirLabs key, the app will fill in scheduled times, delays, terminals, gates and baggage belts automatically. AirLabs has a free plan with 1,000 requests a month, and Settings shows an estimate of how many requests your flights will use.

To add a key, open **Settings > AirLabs schedule and gate lookup**, follow the steps to create a free account at airlabs.co, paste your key, and tap **Verify & Save Key**. The key stays in your device's Keychain on that device. If you move to a new device, you will need to add the key again.

### How does sync between my iPhone and iPad work?

If both devices are signed in to the same Apple Account with iCloud turned on, your flights and settings will sync between them in the background. Your AirLabs key does not sync.

### Can I try the app without a real flight?

Yes. On an empty flight list, tap **Load sample flights**, or switch **Data mode** to **Sample Flights** in **Settings**. You can then step a sample flight through boarding, departure, the flight and landing.

### Where do my old flights go?

After a flight lands, it stays at the top for an hour, then your next flight takes its place. You can find it under **Past flights** for 30 days, after which the app will remove it.

### Does the app read my name or booking reference?

No. The app reads the flight number, date and airports from a boarding pass, and it skips your name, booking reference and seat number. You can read the details in the [privacy policy](privacy.html).

## Other questions

If your question isn't answered here, you can [open an issue on GitHub](https://github.com/amolkarnik/runwera-public/issues).
