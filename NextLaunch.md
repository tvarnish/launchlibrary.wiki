The `NextLaunch` function returns a single `Launch` namedtuple, containing information about the next launch scheduled. This function takes no arguments. To specify launch vehicles, dates, etc. use the `UpcomingLaunches` function (see [[UpcomingLaunches|UpcomingLaunches]] for more information).

To use this function, simply write

```python
nextLaunch = LaunchAPI.NextLaunch()
```

where `LaunchAPI` is an instance of the `launchlibrary.LaunchLibrary()` class.

For information about the structure and usage of the `Launch` namedtuple, please see the [[Launches|Launches]] wiki page.