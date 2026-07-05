A Vedic astrology & numerology app that reads your birth chart from the actual sky — no AI, no API, no server.

Enter your full name, date of birth, time of birth, and birthplace coordinates, and Ektara computes your Mulank and Bhagyank numerology numbers, casts your Kundli (birth chart) using real planetary positions, and generates a full reading covering personality, love, career, success, health, and remedies.


What it does


Mulank (Birth Number) and Bhagyank (Destiny Number) — calculated with exact numerology arithmetic from your date of birth.
Planetary positions — the Sun, Moon, Mercury, Venus, Mars, Jupiter, Saturn, Rahu, and Ketu are placed using real orbital mechanics: Meeus low-precision solar/lunar formulas and JPL Keplerian elements for the planets, converted to the sidereal zodiac with the Lahiri ayanamsa.
Ascendant & Houses — your rising sign is calculated from local sidereal time, latitude, and longitude, and all 12 houses are laid out using the classical whole-sign house system.
Kundli chart — an interactive North Indian style diamond chart showing every planet in its house.
Readings — personality, love & relationships, career, success & wealth, health, and remedies, generated from your actual placements using classical Jyotish rules (each planet's significations combined with the house/sign it occupies).


How it works — no AI, no backend

Ektara is a single, self-contained HTML file. Every calculation — numerology, planetary longitudes, ascendant, houses, and the written reading — runs entirely in your browser using deterministic astronomical formulas and rule-based templates. There is no call to any AI model and no server involved in generating your chart.

The only optional network request is a free lookup (OpenStreetMap/Nominatim) to convert a place name into latitude/longitude if you use the "Find Coordinates" helper — and even that is optional, since you can type your coordinates in directly.

Using the app


Open astrology-app-no-api.html in any modern browser (Chrome, Edge, Firefox, Safari). No installation, no server, no internet connection required except for the optional coordinate lookup.
Fill in:

Full Name
Date of Birth
Time of Birth
Latitude & Longitude of your birthplace (use "Find Coordinates," or search "[your city] latitude longitude" and enter them manually)
Time Zone at Birth (UTC offset in effect at that place and date)



Click Reveal My Chart.


Accuracy notes


Planetary longitudes are accurate to well under 1° — precise enough for correct sign and house placement in virtually all cases, but not observatory-grade (won't match professional ephemeris software like Swiss Ephemeris to the arcsecond).
The Lahiri ayanamsa is approximated with a standard linear formula rather than a full precession model.
House system used is whole sign (each house = one full zodiac sign from the ascendant), the traditional system in Vedic Rashi charts.
Readings are for reflection and entertainment. Ektara is not a substitute for a professional Jyotish consultation, and nothing in the app constitutes medical, legal, or financial advice.


Tech


Single static index.html — HTML, CSS, and vanilla JavaScript, no build step, no dependencies.
Astronomy: Meeus solar/lunar formulas, JPL/Standish approximate Keplerian elements for Mercury–Saturn, mean lunar node for Rahu/Ketu.
Optional geocoding: OpenStreetMap Nominatim (free, no API key).
