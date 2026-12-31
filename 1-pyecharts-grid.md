# fix(grid): keep the coordinate systems of later charts

Into pyecharts/pyecharts, base develop, branch fix/grid-components

`Grid` only keeps the polar, calendar, parallel and single axis components of the first chart. If one of these charts is added after another chart, its coordinate system is missing and nothing is drawn. A `Radar` after another chart raises an error:

```python
from pyecharts import options as opts
from pyecharts.charts import Bar, Grid, Radar

bar = Bar().add_xaxis(["a"]).add_yaxis("s", [1])
radar = Radar().add_schema([opts.RadarIndicatorItem(name="a", max_=3)]).add("r", [[1]])
Grid().add(bar, opts.GridOpts()).add(radar, opts.GridOpts())
# AttributeError: 'NoneType' object has no attribute 'extend'
```

Two radars in one grid only work if `radar_index` is set by hand (#2075), and the second of two calendars or theme rivers is lost (#2432, #1945).

`Grid` now adds the `radar`, `polar`, `calendar`, `singleAxis` and `parallel` components of each chart, together with their axes, and sets the index of the series and axes that belong to them. An index that already refers to a component of the grid, like `radar_index=1` for the second radar, stays as it is.

Adding a chart with X and Y axes after a chart without them still fails with a `KeyError`. #2509 fixes that part.

I checked a grid of pie, polar, two radars, parallel and theme river charts with ECharts 6.1. The new tests cover all five components, alone and after a `Bar` or `Pie`.

Assisted by Claude Code
