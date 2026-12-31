# fix(timeline): keep axisPointer, brush, geo3D and globe of the charts

Into pyecharts/pyecharts, base develop, branch fix/timeline-chart-options

`Timeline` copies the options of each chart by name, and four of them are missing: `axisPointer`, `brush`, `geo3D` and `globe`. So `axispointer_opts` and `brush_opts` have no effect in a timeline, and charts that use `add_schema` of `Map3D` or `add_globe` lose this component:

```python
from pyecharts import options as opts
from pyecharts.charts import Bar, Timeline

bar = (
    Bar()
    .add_xaxis(["a", "b"])
    .add_yaxis("s", [1, 2])
    .set_global_opts(brush_opts=opts.BrushOpts())
)
print("brush" in bar.dump_options())  # True
print("brush" in Timeline().add(bar, "2026").dump_options())  # False
```

They are now part of each frame. In ECharts 6.1, the brush buttons and the linked axis pointer work in both frames of a timeline with this change. I couldn't render `geo3D` and `globe` because they need WebGL, so for these I only checked the options.

Assisted by Claude Code
