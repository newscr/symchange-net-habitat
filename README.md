# SymChange net habitat

A field form for the sites of mist nets: the position at the net centre, five photos with the direction of the lens, and four trees. It is a web page for phones that also works without a connection and uploads records and photos to private GitHub repositories.

> **Status: first version.** Built and tested in a desktop browser with a simulated camera, compass and position (December 2026). It has not been tested on real phones or in the field yet.

## What it does

- **Position at the net centre.** "Measure position" collects the readings of the phone for a minute and stores their median, with the accuracy and the spread of the readings, and the elevation.
- **Photos with their direction.** The camera opens inside the page. Compass and tilt of the phone guide the aim to north, east, south, west and straight up; when the aim holds, the page takes the photo by itself. With each photo it stores heading, tilt, time, a check sum and what the camera reports about itself.
- **Trees.** In each quarter around the net centre the nearest tree: distance, DBH, alive or dead, species.
- **Works without a connection.** Records and photos are stored on the phone and uploaded by themselves as soon as it is online.
- **Careful with data.** A record counts as uploaded only when GitHub has confirmed it. Uploaded rows are never changed or erased: a correction or a deletion is added as a further row. A photo taken again is a further file. Two records with the same UID are both kept and marked.
- **Photos do not stay on GitHub.** They go to a photo repository of their own. The administrator moves them to an archive and checks them against their check sums; the phone keeps each photo until the archive has it.
- **No data here.** This repository holds the page only. Records and photos go to separate, private repositories; each observer gets a personal access token for them.

## Using it

The page is published from this repository with GitHub Pages. Recording data needs a setup link from the administrator of the project.

For a project of your own, copy the files into a repository of your own and publish it with GitHub Pages. In Setup of the page, name a private repository for the tables, a private repository for the photos and a token that may write to both. All files must stay together in one folder and be served over https. The numbers of the field protocol (heights of the lens, tolerances of the aim, time of the position measurement, smallest DBH) stand in `lists.json`.

## What the phone asks for

The page needs the camera, the position, and the motion and orientation sensors (compass and tilt). The phone asks for each at its first use; without the sensors the photos can still be taken, aimed by eye, and are stored without direction.

Directions are magnetic: the page applies no declination. The compass of a phone can be off by several degrees, more so near metal; Setup has a test to compare it with a compass in the hand. The raw sensor angles are stored with every photo.

## Security

- The page keeps the access token on the device and sends it to GitHub only.
- Kind of device, operating system, browser and the make and model of the camera are stored only if the observer agrees; the page asks once. Positions in photo files (GPS in EXIF) are not read by the page.
- The browser runs only the script of the page, identified by its check sum, and lets it talk only to this address and to GitHub (Content-Security-Policy). No code, fonts or statistics are loaded from elsewhere; no cookies are set.
- Do not edit `index.html` by hand: a changed script does not run. Changes are made in the sources and built anew.

## Licence and disclaimer

Open source under the [MIT License](LICENSE): free to use, change and pass on.

**No warranty.** The software is provided as it is. There is no guarantee that it works, that it is free of errors, or that records and photos are stored and uploaded completely and correctly. Any use is entirely at your own risk. The authors accept no liability for lost or wrong data or for any other damage.

Data of others in this repository, under their own licences:

- Countries and provinces: ISO 3166, from the Debian iso-codes data through the Python package pycountry (LGPL 2.1).
- Geoid heights: EGM96 model of the US National Geospatial-Intelligence Agency.

## Contact

[newscr](https://github.com/newscr) on GitHub
