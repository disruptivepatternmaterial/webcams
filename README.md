# Mountain Webcams & Conditions

The public page at <https://disruptivepatternmaterial.github.io/webcams/>: trail camera pictures, station readings and the forecast for the Twin Sisters and Middle Fork Nooksack area. GitHub Pages serves this repository's `main` branch as it is; there is no build step.

## What's here

| Path | What it is | Who changes it |
|---|---|---|
| `index.html` | The whole page: layout, styles and script | People, by pull request here. The copy in `webcam-processing` is old and isn't published. |
| `site-content.json`, `camera-slots.json` | The page's words, and which camera goes in which position | People, by pull request here |
| `cameras/<camera>/` | The latest pictures and `metadata.json` for each camera | The camera jobs |
| `list.json` | The pictures on the page | The camera jobs |
| `banner_conditions.json` | Station readings | The conditions job |
| `twins_forecast.json` | The forecast | The forecast job |
| `data/` | The same JSON files in the newer layout | The same jobs |

The camera and conditions jobs live in [webcam-processing](https://github.com/disruptivepatternmaterial/webcam-processing), and the forecast job in [forest-weather-machines](https://github.com/disruptivepatternmaterial/forest-weather-machines). They commit here many times a day, so don't edit their files by hand.

## Try a change

```bash
python3 -m http.server 8000
```

Open <http://localhost:8000>. Check it at phone width too. Merging to `main` publishes it within a few minutes.
