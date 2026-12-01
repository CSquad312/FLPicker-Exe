<h1 align="center">FLPicker</h1>

<p align="center">Pick the right cruising altitude in seconds. Made for VATSIM controllers and pilots.</p>

---

## What it does

Type your home airport and a destination ICAO code, and FLPicker shows you:

- **East or West:** the magnetic course from your airport to the destination.
- **Flight levels:** every correct level for that direction, including the ones above FL410 up to FL600.
- **Close calls:** a warning when the course is within 3° of the east/west line.
- **What to call it:** the airport's short spoken name, like "Huntsville", with its full name underneath.

It remembers your home airport, so next time you only type the destination.

## Features

- Runs on Windows and Mac.
- Over 26,000 airports built in, so it works offline.
- Light and dark mode, with a switch in the corner.
- A compass dial that shows the course at a glance.
- Tells you when a new version is out.
- Nothing to install.

## Download

Go to the [latest release](../../releases/latest) and pick the file for your computer.

### Windows

1. Download **FLPicker.exe**.
2. Double-click it to run.

Windows may say "Windows protected your PC" the first time, because the app isn't signed. Click **More info**, then **Run anyway**.

Needs 64-bit Windows 10 or 11.

### Mac

1. Download **FLPicker-Mac.zip** and double-click it to unzip.
2. Drag **FLPicker.app** into your Applications folder.
3. Double-click it to run.

The first time, macOS may say it can't check the app, because it isn't signed. Open **System Settings**, go to **Privacy & Security**, scroll down and click **Open Anyway**.

Needs a Mac with Apple Silicon (M1 or newer).

## How the altitudes work

| Magnetic course | Direction | FL410 and below | Above FL410 |
|---|---|---|---|
| 0° to 179° | East | Odd (FL370, 390, 410) | FL450, 490, 530, 570 |
| 180° to 359° | West | Even (FL360, 380, 400) | FL430, 470, 510, 550, 590 |

## For flight simulation only

FLPicker is for flight sims and online networks like VATSIM. Don't use it for real-world flight planning.

## Credits

- Airport data from [OurAirports](https://ourairports.com/).
- Magnetic variation from NOAA's World Magnetic Model.

## License

Free to use. See [LICENSE.txt](LICENSE.txt).
