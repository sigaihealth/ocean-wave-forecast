# Three-day wave forecast, Northeast Pacific

`wave-forecast.json` holds SIG.AI's newest forecast of wave height and period at 13 buoys off Washington and Oregon and in the open Northeast Pacific. A program updates it up to four times a day. Each commit is one forecast, exactly as it was issued.

**This is a research forecast, not for navigation or safety.** For decisions at sea or on the beach, use the [National Weather Service's marine forecasts](https://www.weather.gov/marine/).

- **See it drawn:** [ocean.sig.ai/wave-forecast.html](https://ocean.sig.ai/wave-forecast.html), with how it is made and how it has scored.
- **Read it from a program:** `https://ocean.sig.ai/live/wave-forecast.json`. Check `start` before you use it: if updates stop, the last forecast stays there.

## What is in the file

Times are UTC. Heights are significant wave heights in metres, and periods are energy periods in seconds.

| Field | Meaning |
|---|---|
| `cycle`, `start`, `made` | NOAA's forecast cycle, when our forecast starts, and when it was made |
| `fit`, `error_by` | the version of the correction, and what the stated errors depend on |
| `step_hours` | hours between the values of each series; the first value is at `start` |
| `buoys[].id` | NDBC station number, or `cdip` and the CDIP station number |
| `buoys[].latest` | the buoy's last reading before the forecast, or `null` if none arrived in time |
| `buoys[].measured` | heights measured in the day before: hours from `start` and metres |
| `buoys[].hs`, `hs_error`, `te`, `te_error` | our height and period, each with its typical error |
| `buoys[].noaa_hs`, `noaa_te` | NOAA's forecast at the same place and times |
| `buoys[].beyond` | hours ahead when the seas are too high for past cases to judge the error by |
| `record` | typical height errors of the forecasts scored so far, by hours ahead |

## Sources and terms

Forecasts: NOAA/NCEP GFS-Wave. Measurements: NOAA's National Data Buoy Center and the Coastal Data Information Program at Scripps Institution of Oceanography; their own terms apply to their data.

Our forecast is free for academic use with citation and credit, under the [SIG.AI Ocean Academic License](https://github.com/sigaihealth/marinemodels/blob/main/LICENSE). For commercial use, write to [ocean@sig.ai](mailto:ocean@sig.ai).
