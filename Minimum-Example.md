
The minimal settings for running InstantDL with default parameters are:

```python
from instantdl import GetPipeLine

configs = { "use_algorithm": "Classification",
            "path": "examples/Classification"}

pipeline = GetPipeLine(configs)

pipeline.run()
```

As you can see, it is very straightforward to use the pipeline and there is no need for more programming.