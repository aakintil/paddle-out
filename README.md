# Paddle Out 🏄🏾

Should you paddle out at Takwa Bay today?

**[aakintil.github.io/paddle-out](https://aakintil.github.io/paddle-out/)**

![Paddle Out](assets/social/og-image.png)

I built this for my local break in Lagos, because I was tired of checking three apps before every boat ride to Takwa Bay. It gives one clear answer for today, looks up to ten days ahead, and changes its art with the surf.

## The verdicts

| Verdict | What it means |
| --- | --- |
| **Go surf** | Clean, organised swell |
| **Go early** | Good in the morning, fades fast |
| **Maybe** | Small but rideable |
| **Iffy** | Choppy, not clean |
| **Too big** | Over 1.6m, sit this one out |
| **Too small** | Under 0.35m, nothing to ride |
| **Stay home** | Flat or stormy |

## How the score works

Each daylight hour gets a score out of 100. Longer swell periods and bigger waves raise it, and wind lowers it. The day's score is the average around high tide, from 90 minutes before to 30 minutes after. 55 or more is usually a go.

Wave height can overrule the score: a big, clean swell scores well but is still too big for this bay.

The scoring is tuned to Takwa Bay and is my own judgement. Days 8 to 10 are marked "early look" because forecasts that far out are less reliable. The crowd level is a guess based on the day of the week.

## Where the data comes from

- **Swell, wind, rain and temperature:** [Open-Meteo](https://open-meteo.com)
- **Tides:** [WorldTides](https://www.worldtides.info)

A GitHub Action is scheduled every 4 hours. It fetches the latest data, scores each day and saves the result to `data/forecast.json`, which the page reads.

## Run it locally

There's nothing to install or build. From the project folder:

```bash
python3 -m http.server 8123
```

Then open http://localhost:8123.

To refresh the forecast yourself, you'll need Node 22 and a WorldTides API key:

```bash
WORLDTIDES_API_KEY=your-key node scripts/fetch-forecast.mjs
```

## What's where

- `index.html`: the whole app
- `scripts/fetch-forecast.mjs`: fetches the data and scores each day
- `data/forecast.json`: the latest forecast, updated automatically
- `assets/conditions/`: the illustrations
- `design/`: design explorations, from first ideas to the current look

## Before you go

This is a forecast, not a safety check. Look at the water yourself before you paddle out.
