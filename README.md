# VanNav

A mobile-first, van-focused journey-planning prototype. The interface includes a map, place search, basic road-route preview, a vehicle profile, restriction preferences, and local hazard notes.

## Publish it for free on GitHub Pages

1. Open this repository's **Settings → Pages**.
2. Under **Build and deployment**, choose **Deploy from a branch**.
3. Select branch **main** and folder **/(root)**, then save.
4. Wait for GitHub Pages to publish. The URL should be `https://adam91williams-coder.github.io/Vannav-/`.
5. Open the published URL in Safari. Use **Share → Add to Home Screen** to add it to your iPhone home screen.

## Current prototype features

- Responsive VanNav interface with Plan, My van, Roads and Reports sections.
- OpenStreetMap map tiles via Leaflet.
- Place search using the public Nominatim service.
- Route preview using the public OSRM demo routing endpoint.
- Editable van dimensions and locally saved road preferences.
- Location-based hazard notes saved only in this browser/device.

## Important limitations

**Do not use this prototype as a live navigation system or to decide whether a road is safe for your van.** Route previews use ordinary car routing and do not account for van height, width, length, gross weight, axle limits, bridge clearance margins, goods-vehicle restrictions, road closures, live traffic or legal vehicle-specific speed limits. Vehicle and road preferences are stored but are not applied to the routing result.

Reports are not shared with other users and are not verified. The prototype does not provide validated speed-camera warnings, turn-by-turn voice guidance, continuous hands-free listening or reliable background navigation. A successful route preview is not a safety check.

## Free public services

This prototype uses third-party public services (OpenStreetMap tiles, Nominatim geocoding and the OSRM demo router). These services have usage policies, rate limits and availability constraints; they are not a guaranteed production navigation backend. Check current service policies before wider use.

## Project status

Early prototype only. Next priorities are testing the mobile experience, selecting a genuinely van-aware routing source, validating restriction data and designing a safe route-review flow before real-world use.
