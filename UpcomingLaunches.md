## Definition
The `UpcomingLaunches` function is more general than `NextLaunch`, and returns a list of `Launch` namedtuples that match the search criteria (supplied as arguments).

This function is defined as such, with the following default arguments

```python
LaunchAPI.UpcomingLaunches(launchCount=None, id=None, including=None, after=None, before=None)
```

where `LaunchAPI` is an instance of the `launchlibrary.LaunchLibrary()` class.

For information about the structure and usage of the `Launch` namedtuple, please see the [[Launches|Launches]] wiki page.

## Usage Examples
### Next 5 Launches
To return a list of the next 5 launches (by date), the `launchCount` argument is set, and the function called as such:

```python
import launchlibrary

LaunchAPI = launchlibrary.LaunchLibrary()

next5Launches = LaunchAPI.UpcomingLaunches(launchCount=5)

for next in next5Launches:
    print("Launch Name:", next.name)
    print("Launch NET:", next.window.net)
    ....
```

### Filter by Name
To find all launches including "Falcon", the `including` argument is set, and the function called as such:

```python
allFalconLaunches = LaunchAPI.UpcomingLaunches(including="Falcon")

for falconLaunch in allFalconLaunches:
    print("Launch Name:", falconLaunch.name)
    print("Launch NET:", falconLaunch.window.net)
    ....
```

### Launches within Date Range
...

### Launches by ID
...

## Arguments
...