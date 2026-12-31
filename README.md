# trailmur-data

Public data repository for Trailmur, a voice companion for a hiking day on Android.

The Trailmur app's code is private. Its map data is not: the Region file that ships inside the app is a derived database of OpenStreetMap data, so it is published here under the ODbL.

## What is here

- **Region data releases.** Each app release that changes the Region file attaches that file to a release of this repository, under the [Open Database License (ODbL) 1.0](https://opendatacommons.org/licenses/odbl/1-0/). Map data © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright).
- **The Region build script**, which turns a Geofabrik extract into the Region file. It moves here from the app repository as a separate step.
- **The privacy policy** in Ukrainian and English, [`privacy/index.html`](privacy/index.html), served by GitHub Pages at https://trailmur.app/privacy/ (the `CNAME` file sets the custom domain).

## Why

ODbL asks that a derived database used in public be offered under the same licence (sections 4.4 and 4.6). Publishing the build script and each generated file meets that while the app's code, which ODbL does not cover, stays private. The decision is recorded as ADR 0002 ("Region data ships in the app under ODbL; the code stays private") in the app repository.
