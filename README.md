# Comparing Energy Use and Mechanical Work in Human Walking

This is an independent project my teacher suggested I try over my fall 2025 semester. Question: How does the energy in bipedal motion (using heartbeats as a stand-in for oxygen consumption) compare to the mechanical work predicted by physics?

I recorded the data on December 16, 2025 (timestamps in experiment.db are in UTC, so they show December 17). This GitHub repository was created in December 2026. The data/sql files in this repo are the original ones used in December 2025.

## Experiment

Recorded two walking trials (about 320 m each) with GPS watch and heart rate monitor sampling at 1 Hz. Raw data in `experiment.db` as tables `test1` and `test2`: timestamps, coordinates, altitude, heart rate, and distance per sample columns.

I computed both distance columns from the GPS coordinates using the haversine formula in an Excel spreadsheet before loading them into experiment.db. Despite its name, the "Cumulative distance from previous sample" column holds the straight-line distance from each walk's first GPS point, not a running total. The query uses its largest value as the walk's distance.

## Physics Equations

Walking is modeled as an inverted pendulum: Pivot leg during step is a rod where torque is applied over the foot with the body's mass swinging over it. My measurements: 
- Leg length: 0.94 m
- Step angle: 55 deg (11π/36)
- Mass: 162.2 lb (conversion to kg /2.2)

Other calculations:
- sin(theta) from 3-term Taylor series, written out by hand in SQL (accurate to about 0.0001)
- Moment of inertia of leg-body system
- Angular acceleration from total distance and time
- Mechanical Work = distance x (rotational force + gravity force)
- Mechanical work converted to kJ by /1000 for ease

## Terminal Usage

```bash
sqlite3 experiment.db < o2vwork.sql          # whole walk
```

Results for `test1`: About 605 heartbeats and 204 kJ over 283 seconds. Results for test2: About 476 heartbeats and 201 kJ over 305 seconds. As recorded, trial 1 shows about 27% more heartbeats but only 2% more modeled work than trial 2. The 2% is affected by the bad GPS point described below.

## Known limitations (found by auditing my own work)

I am aware of these but will not fix them to preserve this repo as a record of previous work. The focus was on modelling a human walk using Physics and practicing SQL.

- GPS data is unclean: the first sample of trial 1 jumps 66 m in one second while the watch got a GPS fix, the cumulative distance column is not strictly increasing, and some cells contain " - " (I observed that getting a GPS Fix is not instantaneous on Fitbit Charge 5, that i was using). Because of the bad first GPS point, trial 1's distance and work are overestimated.
- Heart rate only appears in about half the rows since the sensor reports every couple seconds
- Mass, leg length, and step angle are hardcoded into the SQL. These measurements were taken before the test, without drinking water, eating food, wearing newer clothes, or pocketing items after.
- The pendulum model is a rough approximation. It treats the whole walk like climbing a steep slope, so its work values are much higher than the energy a real walk takes.
- Two short walks are not enough to test the model. A fair test needs longer walks, more data, and better GPS and heart rate sensors


## Contributions and AI use

I recorded the walking data in experiment.db and wrote the SQL query (o2vwork.sql) myself, without AI assistance. I used Claude Opus (Anthropic) to improve my readme draft.

## License

GPL-3.0
