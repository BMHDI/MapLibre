# Calgary Parking Map

A prototype map showing Calgary parking lots and zones from the city's open data.

## Why

A small experiment in showing city open data on a free, open-source map, built while exploring ideas for parking search.

## Features

- OpenFreeMap tiles rendered with MapLibre GL
- Parking polygons from data.calgary.ca
- Centres on your location

## How it works

1. The map loads OpenFreeMap tiles centred on Calgary.
2. Parking data is fetched from data.calgary.ca and drawn as polygons.

<!-- ## Screenshots
Add images to docs/screenshots/ and remove this comment.
![Main screen](docs/screenshots/main.png)
-->

## Tech stack

React · MapLibre GL

## Getting started

```bash
git clone https://github.com/BMHDI/MapLibre.git
cd MapLibre
npm install
npm start
```

The start script uses Unix-style environment syntax; on Windows use Git Bash or WSL.
