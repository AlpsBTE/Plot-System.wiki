# Plot Types / View Modes

Players pick how a new plot is generated from Companion → Settings (plot type menu). Buttons players cannot use are hidden.

## Focus Mode

Floating island in an empty void world. No environment, no neighbouring plots. Simple and lightweight.

## Inspiration Mode (default for new players)

Pastes surrounding terrain around the plot so builders get orientation from nearby streets / buildings. Still a single-plot world (no other players' plots).

## City Inspiration Mode (CIM, Beta)

Shared city world: builders see neighbouring plots in the same city. Can be disabled for **new** plots with:

```yml
disable-city-inspiration-mode: true
```

CIM worlds use a built-in empty/skeleton generator (VoidGen is not required). Visiting finished plots uses the city world. Admins can rebuild CIM worlds with `/plotmaintenance cim` — see [Setup & Maintenance Commands](Setup-&-Maintenance-Commands).

## Difficulty unlock

With `enable-score-requirement: true`, harder difficulties unlock by builder score (`/pss difficulty setrequirement`). The companion UI emphasises available difficulties and open plot counts for the selected difficulty.
