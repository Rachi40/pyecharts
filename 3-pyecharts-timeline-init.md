# fix(timeline): apply the init options to the chart

Into pyecharts/pyecharts, base develop, branch fix/timeline-init-options

`Timeline` ignores `bg_color`, `animation_opts` and `aria_opts` of its `init_opts`, because it replaces the options that `Base` has set from them:

```python
from pyecharts import options as opts
from pyecharts.charts import Timeline

timeline = Timeline(init_opts=opts.InitOpts(bg_color="#eee"))
print(timeline.options["baseOption"])  # no backgroundColor
```

They are now part of `baseOption`. The background color of a chart still takes precedence in its frame.

As in the other charts, the defaults of `AnimationOpts` are now written as well, for example 300 ms for updates.

The new test checks the three options, and I checked the result with ECharts 6.1.

Assisted by Claude Code
