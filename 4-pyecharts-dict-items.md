# fix(pie, funnel, gauge, map): accept dict items in data_pair

Into pyecharts/pyecharts, base develop, branch fix/dict-items

`Pie.add` and `Map.add` accept dicts in `data_pair` according to their type hints, but a dict is unpacked into its keys:

```python
from pyecharts.charts import Pie

pie = Pie().add("", [{"name": "A", "value": 1}])
print(pie.options["series"][0]["data"])  # [{'name': 'name', 'value': 'value'}]
```

So the chart shows "name" and no value. A dict with a third key like `itemStyle` raises "too many values to unpack". `Funnel` and `Gauge` have the same problem.

Dicts now stay as they are, like in the other charts. This also allows options for single items of a gauge, for example the position of each title when it has several pointers. Pairs, dicts and items like `PieItem` can be mixed in one list.

There is a new test for each of the four charts.

Assisted by Claude Code
