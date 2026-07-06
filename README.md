# Ektara

Ektara is a browser-based Vedic astrology and numerology application that generates a birth chart (Kundli) using astronomical calculations instead of pre-generated data or AI. Given your birth details, it calculates planetary positions, ascendant, houses, numerology numbers, and generates a Jyotish-based interpretation.

Everything runs locally in your browser. No backend, database, or account is required.

## Features

* Calculates **Mulank (Birth Number)** and **Bhagyank (Destiny Number)** from your date of birth.
* Computes the positions of the Sun, Moon, Mercury, Venus, Mars, Jupiter, Saturn, Rahu, and Ketu.
* Calculates the **Ascendant (Lagna)** from your birth time and birthplace.
* Generates all 12 houses using the **Whole Sign House System**.
* Displays an interactive **North Indian style Kundli**.
* Provides readings for:

  * Personality
  * Love & Relationships
  * Career
  * Wealth & Success
  * Health
  * Traditional Vedic Remedies

## How it works

Ektara is a single HTML file containing all of the application's HTML, CSS, and JavaScript.

The application performs every calculation directly in the browser, including:

* Numerology calculations
* Planetary longitudes
* Sidereal zodiac conversion
* Ascendant calculation
* House generation
* Rule-based interpretations

No information is sent to a server.

The only optional network request is the **Find Coordinates** feature, which uses OpenStreetMap's Nominatim service to convert a place name into latitude and longitude. You can also enter coordinates manually and use the application completely offline.

## Running the project

Download or clone the repository and open `index.html` (or `astrology-app-no-api.html`) in any modern browser.

No installation, dependencies, build process, or server setup is required.

## Input

The application requires:

* Full Name
* Date of Birth
* Time of Birth
* Latitude
* Longitude
* Time Zone (UTC offset at birth)

After entering the details, click **Reveal My Chart**.

## Accuracy

Planetary positions are calculated using:

* Meeus low-precision solar and lunar algorithms
* Approximate JPL/Standish Keplerian elements for the planets
* Lahiri ayanamsa for sidereal conversion

The resulting planetary positions are generally accurate to well under one degree, which is sufficient for sign and house placement in most cases. The calculations are not intended to replace professional ephemeris software such as Swiss Ephemeris.

The application uses the **Whole Sign House System**, where each house corresponds to one complete zodiac sign beginning with the ascendant.

## Tech Stack

* HTML
* CSS
* Vanilla JavaScript

### Astronomy

* Meeus Solar & Lunar Algorithms
* JPL/Standish Approximate Keplerian Elements
* Mean Lunar Node (Rahu & Ketu)
* Lahiri Ayanamsa

### Optional Service

* OpenStreetMap Nominatim (for place-to-coordinate lookup)

## Disclaimer

This project is intended for educational and personal use. The generated readings are based on traditional Vedic astrology rules and should not be considered medical, legal, or financial advice.
