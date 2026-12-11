# Live run

The numbers of a run of the chip world while it runs, as charts: https://jamesbolt22.github.io/evo-live/

`data.json` and `stamp.json` are pushed each time the run prints its line (every 5 time units); the page looks at `stamp.json` every 30 seconds and reloads the numbers when they change. Creatures are counted by who made whom and what they do. A creature holds a line that costs food (looking, letting go, reading, writing or sending); a copy with only free lines (moving, joining, eating, waiting) is food.
